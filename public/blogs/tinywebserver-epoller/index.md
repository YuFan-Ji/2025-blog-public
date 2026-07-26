## 前言

[模块 5](/blog/tinywebserver-http) 解析了 HTTP 请求，[模块 6](/blog/tinywebserver-sql) 用连接池管理 MySQL——但数据从网络走到 HTTP 解析器、走到数据库，中间还缺一个关键组件：**怎么知道哪个 socket 有数据到达？**

最笨的办法：`while(1) { accept() → read() → ... }` ——一次只能处理一个连接，其他连接排队等。稍微好点：每来一个连接开一个线程。但 1000 个并发连接 = 1000 个线程 = 大量上下文切换开销。

正确方案是 **I/O 多路复用**：一个线程同时监听几百个 socket，哪个有数据就处理哪个。

新增 `include/epoller.h` + `src/epoller.cpp`，**36 项断言全部通过**，Linux（epoll）和 Windows（select）双平台可用。

---

## 一、要解决的问题

服务器需要同时处理成千上万个客户端连接。如果每个连接开一个线程（BIO 阻塞模型），线程切换开销和内存占用太大。I/O 多路复用让一个线程同时监听多个 fd，只处理那些有数据到达的，极大提升效率。

---

## 二、核心设计：平台抽象

真正的 epoll 是 Linux 特有的，但开发可以在 Windows 上进行。所以 Epoller 类对外暴露统一接口，内部用 `#ifdef _WIN32` 分派：

```
┌─────────────────────────────────────┐
│           用户代码 (test/业务)        │
│   ep.add() / ep.mod() / ep.del()    │
│   ep.wait(events, max, timeout)     │
└──────────────┬──────────────────────┘
               │
┌──────────────┴──────────────────────┐
│           Epoller 类                 │
│                                     │
│  #ifndef _WIN32                     │
│    epoll_create1 → epfd_            │
│    epoll_ctl(ADD/MOD/DEL)           │
│    epoll_wait                       │
│    std::set<int> fds_  (簿记)       │
│  #else                              │
│    std::map<int, FdInfo> fd_info_   │
│    select() FD_SET → FD_ISSET       │
│  #endif                             │
└─────────────────────────────────────┘
```

---

## 三、为什么需要 std::set\<int\> fds_ 簿记

epoll 内核接口有缺陷——只能增删改查事件，没有"这个 fd 是否已注册"的查询。我们提供了 `has(fd)` 和 `size()` 方法，需要一个数据结构来记住所有已注册的 fd。

选择 `std::set` 而不是 `std::vector`：插入/删除/查找都是 O(log n)，且 fd 是唯一的，天然适合 set 的去重语义。

---

## 四、三种触发模式的选择

这是 epoll 最核心的概念——决定了一个事件在多线程下怎么被分发：

| 模式 | 含义 | 何时用 |
|------|------|--------|
| LT (默认) | 只要可读就不断通知 | 简单场景、监听 fd |
| ET | 状态变化时通知一次，必须循环读到 EAGAIN | 高性能、减少系统调用 |
| ONESHOT | 触发一次后内核自动摘除，直到 mod() 重装 | 多线程核心：同一 fd 同一时刻只被一个线程处理 |

重点是 **ONESHOT**——在实际服务器中，一个 fd 上的数据来了，我们把它丢给线程池的一个 worker。如果不加 ONESHOT，同一个 fd 可能被分给多个线程，导致数据竞争。加上 ONESHOT 后，内核保证这个 fd 在 worker 处理完并 `mod()` 重装之前不会再触发。

epoll 为什么快？因为它把"注册"和"等待"分离了——`epoll_ctl` 在内核里维护红黑树，哪个 fd 就绪了就挂到就绪链表，`epoll_wait` 直接从就绪链表中取。不像 select/poll 每次都要传入完整的 fd 集合让内核遍历。

| 系统调用 | 复杂度 | 工作方式 |
|----------|--------|----------|
| select | O(n) 每次遍历所有 fd | 每次传入整个 fd_set，内核逐位检查 |
| poll | O(n) | 每次传入整个数组，内核逐个检查 |
| epoll | O(1) 只返回就绪的 | 内核用红黑树 + 就绪链表维护，事件驱动 |

---

## 五、add / mod / del 实现

### Linux 版 — 真正的 epoll

```cpp
void Epoller::add(int fd, uint32_t events, bool oneshot) {
    struct epoll_event ev;
    std::memset(&ev, 0, sizeof(ev));   // ★ 必须清零，否则未定义行为
    ev.data.fd = fd;
    ev.events  = events;
    if (oneshot) {
        ev.events |= EPOLLONESHOT;
    }
    epoll_ctl(epfd_, EPOLL_CTL_ADD, fd, &ev);
    fds_.insert(fd);
}

void Epoller::mod(int fd, uint32_t events, bool oneshot) {
    struct epoll_event ev;
    std::memset(&ev, 0, sizeof(ev));
    ev.data.fd = fd;
    ev.events  = events;
    if (oneshot) {
        ev.events |= EPOLLONESHOT;
    }
    epoll_ctl(epfd_, EPOLL_CTL_MOD, fd, &ev);
}

void Epoller::del(int fd) {
    epoll_ctl(epfd_, EPOLL_CTL_DEL, fd, nullptr);
    fds_.erase(fd);
}
```

`EPOLL_CTL_MOD` 最常见的使用场景：**重新激活 ONESHOT fd**。线程处理完请求后，调用 `mod(fd, EPOLLIN, true)` 把它重新挂到 epoll 上。

### wait — 转换原生 epoll_event

```cpp
int Epoller::wait(EpollEvent* events, int max_events, int timeout_ms) {
    struct epoll_event raw_events[max_events];
    int n = epoll_wait(epfd_, raw_events, max_events, timeout_ms);

    for (int i = 0; i < n; ++i) {
        events[i].fd     = raw_events[i].data.fd;
        events[i].events = raw_events[i].events;
    }
    return n;
}
```

做了一层转换：`struct epoll_event`（内核结构体）→ `EpollEvent`（我们自己的简单结构体）。这样上层代码不需要知道 `struct epoll_event` 的细节，Windows 下的实现也可以统一到同一个接口。

---

## 六、Windows select 模拟的局限性

Windows 上用 select 模拟 epoll，有几个本质缺陷：

每次 `wait()` 都要：

```
FD_ZERO(3个fd_set) → 遍历fd_info_ → FD_SET(fd) → select() → 遍历FD_ISSET
时间复杂度 O(n)
```

而真正的 `epoll_wait` 是 O(1)——内核事件就绪队列直接返回。所以 Windows 实现仅供学习，不可用于生产。

select 也无法实现真正的 ET——select 天然就是 LT：只要缓冲区有数据，每次 select 都返回可读。我们只能用标志位模拟 ONESHOT：

```cpp
int Epoller::wait(EpollEvent* events, int max_events, int timeout_ms) {
    fd_set read_fds, write_fds, except_fds;
    FD_ZERO(&read_fds); FD_ZERO(&write_fds); FD_ZERO(&except_fds);

    int max_fd = 0;
    for (auto& kv : fd_info_) {
        int fd = kv.first;
        const FdInfo& info = kv.second;
        if (!info.active) continue;   // ← ONESHOT 模拟: inactive 的跳过

        if (info.events & EPOLLIN)  FD_SET(fd, &read_fds);
        if (info.events & EPOLLOUT) FD_SET(fd, &write_fds);
        FD_SET(fd, &except_fds);
        if (fd > max_fd) max_fd = fd;
    }

    int ret = select(max_fd + 1, &read_fds, &write_fds, &except_fds, tv);

    // 遍历 fd_info_，检查 FD_ISSET，填充 events[]
    for (auto& kv : fd_info_) {
        // ...
        if (revents != 0) {
            events[count].fd     = fd;
            events[count].events = revents;
            ++count;
            if (info.oneshot) info.active = false;  // 触发后摘除
        }
    }
    return count;
}
```

---

## 七、头文件中的宏保护策略

```cpp
// epoller.h
#ifndef EPOLLIN           // ← 关键！#ifndef 保护
    #define EPOLLIN  0x001
#endif
```

**问题**：Linux `<sys/epoll.h>` 中 `EPOLLIN` 是 enum 成员，不是宏。如果头文件中无条件 `#define EPOLLIN`，编译时就会报 `expected identifier before numeric constant`。

**解决两招**：

1. **头文件用 `#ifndef` 保护** — 系统头定义了就用自己的 enum 值，不覆盖
2. **`.cpp` 中系统头在前** — `#include <sys/epoll.h>` 先于 `#include "epoller.h"`，保证 enum 先被定义，`#ifndef` 判断后跳过 `#define`

```cpp
// epoller.cpp — 系统头必须先引入!
#ifdef _WIN32
    #include <winsock2.h>
    #include <ws2tcpip.h>
#else
    #include <sys/epoll.h>    // ★ 先定义 EPOLLIN enum
    #include <sys/socket.h>
    #include <netinet/in.h>
    #include <fcntl.h>
    #include <unistd.h>
#endif

#include "epoller.h"          // 然后引入头文件，EPOLLIN 已被定义，跳过 #define
```

---

## 八、辅助函数

### set_nonblocking

```cpp
int set_nonblocking(int fd) {
#ifdef _WIN32
    u_long mode = 1;
    return ioctlsocket(fd, FIONBIO, &mode);
#else
    int old_flags = fcntl(fd, F_GETFL);
    return fcntl(fd, F_SETFL, old_flags | O_NONBLOCK);
#endif
}
```

非阻塞是 ET 模式的前提——ET 下 `epoll_wait` 只通知一次，你必须循环 `read()` 直到返回 EAGAIN。如果 socket 是阻塞的，最后那次 read 会永远卡住。

### create_listen_socket

```cpp
int create_listen_socket(int port, int backlog) {
    int sock = socket(AF_INET, SOCK_STREAM, 0);
    int reuse = 1;
    setsockopt(sock, SOL_SOCKET, SO_REUSEADDR, ...);  // 重启后立即绑定端口
    bind(sock, ...);
    listen(sock, backlog);
    return sock;
}
```

标准流程：创建 → 设置地址重用 → 绑定端口 → 开始监听。`SO_REUSEADDR` 避免服务器重启时"Address already in use"的等待。

---

## 九、关键设计决策

| 决策 | 原因 |
|------|------|
| ET 不在 select 模拟中实现 | ET 需要内核在"状态变化时"通知，用户态 select 无法判断 |
| `#ifndef` 而非 `#ifdef` 保护常量 | Linux `<sys/epoll.h>` 用 enum 定义 EPOLLIN，`#define` 会冲突 |
| 不可拷贝构造 | 持有内核 epoll fd，拷贝后两个对象都尝试 close 同一 fd |
| select 每次重建 fd_set | select 的 fd_set 是被修改的（传入传出），必须每次重建 |
| EpollEvent 独立结构体 | 隔离内核结构体，Windows/Linux 同一接口 |

---

## 十、对比原始代码的改进

| 改进点 | 原始代码 | 从零版 |
|--------|---------|--------|
| 架构 | 散落式 epoll 调用，直接操作 epoll_event | Epoller 类封装，统一接口 |
| 查询 | 无 | 新增 has() / size() 簿记 |
| ONESHOT | 手动按位或标志位 | bool 参数自动附加 |
| 平台 | Linux only | Linux epoll + Windows select |
| 错误处理 | 返回值直接传给上层 | 构造失败抛异常 |
| 辅助函数 | 散落在各处 | set_nonblocking / create_listen_socket 集中管理 |

---

## 十一、测试覆盖

`test_epoller.cpp` — **36 项断言全部通过**：

| 测试 | 覆盖内容 |
|------|----------|
| `test_add_mod_del` | 基本增删改查：add fd、mod 事件、del 移除、has/size 簿记 |
| `test_wait_timeout` | 空 epoller 超时、有 fd 无数据超时 |
| `test_wait_readable` | 数据写入 → wait 检测到 EPOLLIN → recv 读取正确内容 |
| `test_wait_writable` | 新 socket 立即可写 → wait 返回 EPOLLOUT |
| `test_oneshot` | ONESHOT 首次触发成功 → 触发后自动摘除 → mod 重装后恢复 |
| `test_multiple_fds` | 2 个 server fd 同时监听，只收到有数据的那个 |
| `test_del_stops_events` | del 后 wait 不再返回该 fd |
| `test_nonblocking` | set_nonblocking 返回成功，无数据时 recv 返回 -1 |
| `test_listen_socket` | create_listen_socket → 外部可连接 → accept 成功 |
| `test_mixed_events` | EPOLLIN \| EPOLLOUT 混合监听，包含 OUT 事件 |

测试里用到 `create_socket_pair()` 辅助函数——在环回地址上创建一对已连接的 TCP socket（client/server）。这样不需要外部网络，纯本地 TCP 通信就能验证 I/O 多路复用的行为。

---

## 十二、模块串联

```
模块 7: Epoller (I/O 多路复用)
         │
         ├── Linux: epoll_create1 → epoll_ctl → epoll_wait
         ├── Windows: select 模拟
         └── 辅助: set_nonblocking + create_listen_socket

模块 6: SqlConnPool + ConnGuard      ← 数据库连接池
模块 5: HttpParser                   ← HTTP 状态机解析
模块 4: SortTimerList                ← 升序链表定时器
模块 3: ThreadPool                   ← 泛型线程池
模块 2: Logger + BlockQueue          ← 日志系统
模块 1: Locker                       ← 锁 / 信号量 / 条件变量
```

Epoller 是连接网络层和业务层的桥梁——模块 8（Reactor）会把它和线程池组合成事件处理模式，模块 9（WebServer）总装时把 HTTP 解析、数据库、定时器全部串起来。

7 个模块完成，**180 个测试断言**全部双平台通过。接下来只剩：
- **模块 8**：Reactor & Proactor 模式
- **模块 9**：WebServer 总装

---

> 上一篇：[从零构建 Web 服务器（六）：数据库连接池](/blog/tinywebserver-sql)
> 下一篇：[从零构建 Web 服务器（八）：Reactor/Proactor 总装](/blog/tinywebserver-reactor-proactor)
> 项目地址：[qinguoyi/TinyWebServer](https://github.com/qinguoyi/TinyWebServer)
> 编译环境：g++ 16.1.0 (MSYS2 MinGW64) + C++11
