## 前言

前 7 个模块完成了锁、日志、线程池、定时器、HTTP 解析、数据库连接池、I/O 多路复用——全部是独立的组件。模块 8 的任务是把它们**拼接成一个可运行的 Web 服务器**。

这句话背后的工作量：

- 新增 3 个头文件 + 3 个源文件 + 4 个静态文件
- 修改 3 个已有文件（timer、http_parser、makefile）
- 实现 Proactor/Reactor 双模式事件循环
- 实现 HttpConn 全生命周期 + 安全防护
- ONESHOT + 定时器的线程安全协作

最终：**一个能在浏览器里打开的、带样式页面和 404 页面的 HTTP 服务器**。

---

## 一、整体架构

```
请求到达 → Epoller 监听 → HttpConn 读写 → HttpParser 解析 → ThreadPool 处理 → 响应返回
                                    ↑
                            SortTimerList 超时管理
```

### 新增/修改的 14 个文件

| 层 | 文件 | 职责 |
|------|------|------|
| 配置 | `config.h/cpp` | CLI 参数解析（`-p/-t/-a/-r/-T`） |
| 连接 | `http_conn.h/cpp` | HTTP 生命周期：recv→parse→generate→send，MIME 映射，错误页，目录穿越防护 |
| 核心 | `webserver.h/cpp` | 事件循环，Proactor/Reactor 双模式，ONESHOT+timer 协作，优雅关闭 |
| 入口 | `main.cpp` | Config → WebServer → event_loop |
| 静态 | `root/*` | index.html, 404.html, style.css, test.txt |
| 修改 | `timer.h` | 新增 `nearest_expire()` 用于 epoll_wait 超时计算 |
| 修改 | `http_parser.cpp` | `"/"` 映射到 `"/index.html"` |
| 修改 | `makefile` | 加入所有源文件，平台检测 |

---

## 二、Config — 命令行参数解析

```
./server -p 9006 -t 8 -a 0 -r ./root -T 15
```

| 标志 | 字段 | 默认值 | 含义 |
|------|------|--------|------|
| `-p` | port | 9006 | 监听端口 |
| `-t` | thread_num | 8 | 线程池大小 |
| `-a` | actor_model | 0 | 0=Proactor, 1=Reactor |
| `-r` | doc_root | "./root" | 静态文件目录 |
| `-T` | timeout_sec | 15 | 连接超时秒数 |

跨平台实现：

```cpp
#ifdef _WIN32
    // Windows 没有 getopt，手动逐一遍历 argv
    for (int i = 1; i < argc; ++i) {
        if (std::strcmp(argv[i], "-p") == 0 && i + 1 < argc)
            config.port = std::atoi(argv[++i]);
        // ... -t, -a, -r, -T 同理
    }
#else
    // Linux 用标准 getopt
    const char* optstr = "p:t:a:r:T:";
    while ((opt = getopt(argc, argv, optstr)) != -1) {
        switch (opt) { /* ... */ }
    }
#endif
```

所有字段都有合理默认值，不传参数也能直接运行。

---

## 三、HttpConn — HTTP 连接处理器

这是整个服务器的"业务层"，封装了一个 HTTP 连接的完整生命周期。

### 数据结构

```
HttpConn
├── int sockfd_                    ← socket fd
├── sockaddr_in addr_              ← 客户端地址（日志用）
├── HttpParser parser_             ← 模块 5 的解析器
├── vector<char> read_buf_         ← 读缓冲区（动态扩容，最大 64KB）
├── string write_buf_              ← 写缓冲区（响应头 + body）
├── size_t write_offset_           ← 分片发送的游标
├── ConnState state_               ← CLOSED / READING / WRITING
├── TimerNode* timer_node_         ← 非拥有指针，指向定时器节点
│
├── static string doc_root_        ← 所有连接共享的文档根目录
└── static constexpr MAX_FILE_SIZE = 10MB
```

### 生命周期

```
init(sockfd, addr)   ← 新连接建立，状态→READING
   ↓
read_once()          ← recv → read_buf_（最多 8KB/次，累积到 64KB 上限）
   ↓
feed_parser()        ← 将 read_buf_ 喂给 HttpParser
   ↓
generate_response()  ← URL→文件映射→构建 HTTP 响应
   ↓
write()              ← 分片 send，write_offset_ 跟踪进度
   ↓
[keep-alive? YES → reset() → READING]
[keep-alive? NO  → close_conn() → CLOSED]
```

### read_once — 读数据

```cpp
ssize_t HttpConn::read_once() {
    if (read_buf_.size() >= MAX_READ_BUF) {          // 防内存耗尽
        state_ = ConnState::CLOSED;
        return -1;
    }
    char buf[8192];
    ssize_t n = recv(sockfd_, buf, sizeof(buf), 0);
    if (n > 0) {
        read_buf_.insert(read_buf_.end(), buf, buf + n);  // 追加到缓冲区
    }
    return n;
}
```

用 `std::vector<char>` 而不是固定数组——请求头大小不可预测（可能有大量 Cookie），动态扩容比`char[2048]`固定缓冲区更安全。

### write — 分片发送

```cpp
bool HttpConn::write() {
    while (write_offset_ < write_buf_.size()) {
        ssize_t n = send(sockfd_, write_buf_.c_str() + write_offset_,
                         write_buf_.size() - write_offset_, 0);
        if (n > 0) {
            write_offset_ += n;
        } else if (errno == EAGAIN || errno == EWOULDBLOCK) {
            return false;  // 内核发送缓冲区满，等下次 EPOLLOUT
        }
        // ...
    }
    write_buf_.clear();
    write_offset_ = 0;
    return true;  // 全部发送完成
}
```

大文件（比如几 MB 的图片）一次 send 发不完。`write_offset_` 跟踪已发送位置，下次 EPOLLOUT 触发时继续发送。

### generate_response — URL 到文件

```cpp
void HttpConn::generate_response() {
    // 1. POST 请求简单返回 200（无业务逻辑，留给模块 9）
    if (req.method == HttpMethod::POST) { ... }

    // 2. 只支持 GET
    if (req.method != HttpMethod::GET) {
        generate_error_response(501);  // Not Implemented
    }

    // 3. 安全防护：拒绝 ".." 目录穿越
    if (req.url.find("..") != std::string::npos) {
        generate_error_response(403);
    }

    // 4. 拼接路径：doc_root_ + url → stat 检查 → 读文件 → 构建响应
    std::string file_path = doc_root_ + req.url;
    struct stat st;
    if (stat(file_path.c_str(), &st) < 0) {
        // 优先用自定义 404.html，没有则内联生成
        generate_error_response(404);
    }
    if (!S_ISREG(st.st_mode)) { generate_error_response(403); }
    if (st.st_size > MAX_FILE_SIZE) { generate_error_response(500); }
    // ...
}
```

### 安全防护

| 攻击 | 防护 |
|------|------|
| 目录穿越 (`GET /../../../etc/passwd`) | 检测 URL 中 `..`，返回 403 |
| 非普通文件访问 (`GET /dev/zero`) | `S_ISREG` 检查 |
| 超大文件耗尽内存 | `MAX_FILE_SIZE = 10MB` 上限 |
| 缓冲区无限增长 | `read_buf_` 上限 64KB |

### MIME 类型映射

```cpp
const char* HttpConn::get_mime_type(const std::string& path) {
    size_t dot = path.rfind('.');
    if (ext == ".html")  return "text/html";
    if (ext == ".css")   return "text/css";
    if (ext == ".js")    return "application/javascript";
    if (ext == ".png")   return "image/png";
    // ... 共 16 种，默认 application/octet-stream
}
```

### 错误响应

```
400 Bad Request    → 你的浏览器发了服务器无法理解的请求
403 Forbidden      → 你没有权限访问这个资源
404 Not Found      → 请求的 URL 不存在
500 Internal Error → 服务器内部错误
501 Not Implemented → 不支持这个方法
```

优先用 `root/404.html` 模板，缺失时内联生成 HTML。所有错误页都是 `text/html`，即使请求的是图片也返回 HTML。

---

## 四、WebServer — 事件循环与双模式

这是模块 8 的核心——把所有组件组装成事件驱动的服务器。

### 数据结构

```
WebServer
├── Config 配置
│   ├── port_ / thread_num_ / actor_model_ / doc_root_ / timeout_sec_
│
├── Epoller epoller_              ← 模块 7：I/O 多路复用
├── ThreadPool* pool_             ← 模块 3：线程池
├── SortTimerList timer_list_     ← 模块 4：升序定时器
├── HttpConn* connections_        ← [MAX_FD=65536] 数组，按 fd 索引 O(1)
├── Mutex timer_mutex_            ← 保护 timer_list_（Reactor 模式多线程访问）
│
├── init(config)                  ← 创建资源 + 监听 socket
├── event_loop()                  ← 主事件循环
└── 信号处理                       ← SIGINT/SIGTERM 优雅关闭
```

### init — 资源初始化

```cpp
void WebServer::init(const Config& config) {
    HttpConn::doc_root_ = doc_root_;          // 所有连接共享
    pool_ = new ThreadPool(thread_num_);       // 创建线程池
    connections_ = new HttpConn[MAX_FD];       // fd → 连接数组
    listenfd_ = create_listen_socket(port_);   // socket + bind + listen
    set_nonblocking(listenfd_);                // 非阻塞
}
```

**`connections_` 为什么用数组而不是 `std::map`？** socket fd 是系统分配的整数，最大可能到 65535。直接用数组 `HttpConn[65536]`，通过 fd 做下标 O(1) 查找，不需要任何哈希或树结构。代价是内存预分配 65536 个 HttpConn 对象——但每个空 HttpConn 只有一百多字节，总共约 8MB，完全可接受。

### event_loop — 主循环

```
setup_signal()                    处理 SIGINT/SIGTERM
epoller_.add(listenfd_, EPOLLIN)  注册监听 socket (LT 模式，不用 ONESHOT)

while (running_):
    timeout = calculate_timeout()  ← 基于最近定时器过期时间
    n = epoller_.wait(events, 1024, timeout)

    for each event:
        if fd == listenfd_:
            accept_connection()    ← 新连接
        elif EPOLLHUP | EPOLLERR:
            close_connection()     ← 连接断开
        elif EPOLLIN:
            [Proactor] handle_read_proactor()
            [Reactor]  handle_read_reactor()
        elif EPOLLOUT:
            [Proactor] handle_write_proactor()
            [Reactor]  handle_write_reactor()

    timer_list_.tick()             ← 触发过期定时器（mutex 保护）

// 循环退出 → 关闭所有连接 → 清理 → 退出
```

### Proactor vs Reactor

```
┌──────────────────────────────────────────────────────────┐
│ Proactor (actor_model=0):                                │
│                                                          │
│   主线程:  epoll_wait → read_once()                 │
│            → 提交任务到线程池                            │
│                                                          │
│   Worker:   feed_parser() → generate_response()          │
│            → epoller_.mod(fd, EPOLLOUT)             │
│                                                          │
│   主线程:  epoll_wait → write()                     │
│            → keep-alive? reset : close                   │
│                                                          │
│   主线程做所有 I/O，Worker 只做 CPU 密集的解析和生成     │
├──────────────────────────────────────────────────────────┤
│ Reactor (actor_model=1):                                 │
│                                                          │
│   主线程:  epoll_wait → 提交到线程池                │
│                                                          │
│   Worker:  read_once() → feed_parser()                   │
│           → generate_response() → write()               │
│           → keep-alive? reset : close                    │
│                                                          │
│   Worker 做全流程（读 + 解析 + 生成 + 写）              │
│   主线程只负责事件分发                                    │
└──────────────────────────────────────────────────────────┘
```

代码上的区别：

```cpp
// Proactor: 主线程先读取，Worker 只处理
void WebServer::handle_read_proactor(int fd) {
    conn->read_once();             // 主线程 I/O
    adjust_timer(fd);
    pool_->append([this, fd]() {   // 提交处理任务
        process_connection(fd);    // Worker: parse + generate
    });
}

// Reactor: 直接提交全流程到 Worker
void WebServer::handle_read_reactor(int fd) {
    pool_->append([this, fd]() {   // 提交全流程任务
        handle_connection_reactor(fd);  // Worker: read + parse + generate + write
    });
}
```

### accept_connection — 接受新连接

```cpp
void WebServer::accept_connection() {
    while (true) {
        int fd = accept(listenfd_, ...);
        if (fd < 0) {
            if (errno == EAGAIN) break;  // 没有更多新连接了
            break;
        }
        connections_[fd].init(fd, client_addr);
        set_nonblocking(fd);
        epoller_.add(fd, EPOLLIN, true);    // ★ ONESHOT!
        add_timer(fd);                       // 添加超时定时器
    }
}
```

关键点：**listen fd 用 LT（保证不漏掉新连接），client fd 用 ONESHOT（保证同一时刻只有一个线程处理）**。循环 accept 直到 EAGAIN 是为了处理多个连接同时到达的情况。

### 定时器与 ONESHOT 的协作

```
add_timer(fd):
  创建 TimerNode(now+15s, callback:
    epoller_.del(fd)                 ← 从 epoll 移除
    connections_[fd].close_conn()    ← 关闭 socket
  )

adjust_timer(fd):
  任何活动（读取成功、发送成功）→ 重置 expire = now+15s

calculate_timeout():
  取最近到期的定时器 → 转毫秒 → clamp[1s, 60s] → 传给 epoll_wait
  这样 epoll_wait 不用永远阻塞，到期时正好唤醒去 tick()

tick():
  在主循环每次迭代后，逐个触发所有过期定时器
```

关键设计：`epoll_wait(timeout=nearest_expire)` 而不是 `timeout=-1`（永久阻塞）。定时器让 epoll 在最早的连接超时时刻精确唤醒，调用 `tick()` 清理过期连接。不需要 SIGALRM 信号，也不需要单独的心跳线程。

### 优雅关闭

```
SIGINT/SIGTERM → g_running = 0
  → event_loop 退出 while
  → 遍历 connections_[0..65535]，关闭所有活跃连接
  → 关闭 listenfd_
  → delete pool_（join 所有 Worker 线程）
  → delete[] connections_
  → 退出
```

PIPE 信号特殊处理：`SIGPIPE` 被忽略——当客户端突然断开，`send()` 返回 EPIPE 而不是让进程崩溃。

---

## 五、main.cpp — 入口

```cpp
int main(int argc, char* argv[]) {
    Config config;
    parse_arg(argc, argv, config);

    printf("  TinyWebServer v2.0\n");
    printf("  Port: %d, Threads: %d, Actor: %s\n", ...);

    Logger::instance()->init("./log/ServerLog", ...);

    WebServer server;
    server.init(config);
    server.event_loop();
    return 0;
}
```

`Config → WebServer → event_loop`。三行核心逻辑，所有复杂度都封装在各模块里。

### makefile

```makefile
SOURCES = main.cpp src/config.cpp src/epoller.cpp \
          src/http_parser.cpp src/logger.cpp \
          src/http_conn.cpp src/webserver.cpp

PLATFORM := $(shell uname -s)
ifeq ($(PLATFORM),Windows)
    LIBS = -lpthread -lws2_32
else
    LIBS = -lpthread
endif
```

平台检测用 `uname -s`，Windows 额外链接 `ws2_32`。

---

## 六、静态资源

```
root/
├── index.html    ← 主页，介绍服务器特性
├── 404.html      ← 自定义 404 页面
├── style.css     ← Segoe UI 字体、720px 居中、蓝色配色
└── test.txt      ← 纯文本测试文件
```

`root/index.html` 是一个完整的功能展示页：列出 epoll/select、线程池、Proactor/Reactor、HTTP 解析器、定时器等特性，链接到 `/test.txt` 验证纯文本 MIME。

---

## 七、已有模块的修改

### timer.h — 新增 nearest_expire()

```cpp
time_t nearest_expire() const {
    return head_ ? head_->expire : 0;
}
```

链表升序排列，头部就是最早到期的。`calculate_timeout()` 用它来计算 epoll_wait 的超时参数。

### http_parser.cpp — "/" 映射

```cpp
if (url_str == "/") {
    url_str = "/index.html";
}
```

浏览器访问 `http://localhost:9006/` 时，解析器自动将路径映射到默认页面。之前模块 5 的测试里是映射到 `/judge.html`（原始项目行为），现在改为 `/index.html`（标准行为）。

---

## 八、对比原始代码的改进

| 改进点 | 原始代码 | 从零版 |
|--------|---------|--------|
| 参数解析 | 散落在 main 里 | `Config` 结构体 + `parse_arg()` 独立 |
| 连接管理 | `http_conn` 混入 socket/epoll/mmap | `HttpConn` 纯 HTTP 逻辑，与 epoll 由 WebServer 协调 |
| 事件模式 | Reactor 为主 | Proactor/Reactor 双模式，命令行切换 |
| 定时器驱动 | `alarm()` + SIGALRM | `epoll_wait` 超时 + `nearest_expire()` |
| 缓冲区 | `char[2048]` 固定 | `vector<char>` 动态扩容，最大 64KB |
| 发送 | 一次性 send | `write_offset_` 分片续传 |
| 安全 | 无 | 目录穿越检测、文件类型检查、大小上限 |
| 关闭 | 直接 exit | 优雅关闭：遍历清理每个连接 |
| 跨平台 | Linux only | Linux epoll + Windows select |
| 信号 | 仅 SIGALRM | SIGINT/SIGTERM/SIGPIPE 完整处理 |

---

## 九、模块串联

```
模块 8: WebServer + HttpConn + Config  ← 总装层
         │
         ├── WebServer: event_loop, Proactor/Reactor, ONESHOT+timer
         ├── HttpConn:  recv→parse→generate→send, 安全防护
         └── Config:    命令行参数解析
             │
    ┌────────┼────────┬────────┬────────┬────────┐
    │        │        │        │        │        │
   M7       M5       M4       M3       M2       M1
  Epoller  Parser   Timer   Pool     Logger   Locker
```

模块 8 完成后，你可以在浏览器里访问 `http://localhost:9006` 看到一个真正的网页——CSS 样式、404 页面、keep-alive 复用连接，全部正常工作。

接下来只剩 **模块 9**：CGI 动态请求 + MySQL 集成——让服务器不仅能返回静态文件，还能处理登录注册、查询数据库。

---

> 上一篇：[从零构建 Web 服务器（七）：I/O 多路复用](/blog/tinywebserver-epoller)
> 项目地址：[qinguoyi/TinyWebServer](https://github.com/qinguoyi/TinyWebServer)
> 编译环境：g++ 16.1.0 (MSYS2 MinGW64) + C++11
