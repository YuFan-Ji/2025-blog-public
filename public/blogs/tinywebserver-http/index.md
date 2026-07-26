## 前言

前 4 个模块搭好了线程同步、日志、线程池、定时器——都是基础设施。模块 5 开始进入 Web 服务器最核心的业务层：**解析 HTTP 请求**。

浏览器发来的请求长这样：

```http
GET /index.html HTTP/1.1
Host: localhost:8080
Connection: keep-alive

```

服务器收到的是一个**字节流**——上面这段只是 1 个请求，还可能被 TCP 拆成多个包到达。解析器要做的就是把字节流还原成结构化的 `HttpRequest`。

新增 2 个文件：`include/http_parser.h` + `src/http_parser.cpp`，1 个测试文件 `tests/test_http_parser.cpp`，**35 项断言全部通过**。

---

## 一、核心数据结构

```
HttpRequest:                            HttpParser:
┌──────────────────────┐                ┌──────────────────────────┐
│ method  = GET        │                │ buffer_    = 累积原始数据 │
│ url     = "/index"   │                │ cursor_    = 已解析位置   │
│ version = "HTTP/1.1" │                │ state_     = 当前阶段     │
│ headers = [{...}]    │                │ content_length_ = body长  │
│ body    = ""         │                │ request_   = 解析结果     │
└──────────────────────┘                └──────────────────────────┘
```

API 三件套：

| 方法 | 行为 |
|------|------|
| `parse(data, len)` | 喂入数据，返回 `INCOMPLETE` / `SUCCESS` / `BAD_REQUEST` |
| `request()` | 获取解析好的 `HttpRequest` |
| `reset()` | 重置状态（同一连接复用） |

核心设计决策：**解析结果集中在 `HttpRequest` 结构体里**，不只是散落在解析器的成员变量中。原始代码把所有字段散落在 `http_conn` 类里，和 socket/epoll/mmap 混在一起，无法独立测试。我把它提取了出来，去掉了所有网络依赖，纯解析逻辑。

---

## 二、状态机流转

```
     ┌──────────────┐
     │ REQUEST_LINE │  parse_request_line()
     │   解析请求行  │  提取 METHOD / URL / VERSION
     └──────┬───────┘
            │ 行解析成功
            ▼
     ┌──────────────┐
     │   HEADERS    │  parse_headers()
     │   解析头部    │  逐行提取 Key: Value
     └──────┬───────┘
            │ 遇到空行
            ▼
        Content-Length > 0?
        YES ──────► ┌──────────────┐
                    │   CONTENT    │  parse_content()
                    │   读取 body   │  按长度读取 body
                    └──────┬───────┘
                           │
        NO ────────────────┘
            │
            ▼
     ┌──────────────┐
     │     DONE     │  解析完成
     └──────────────┘
```

用 `enum class` 表示状态，类型安全：

```cpp
enum class ParseState {
    REQUEST_LINE = 0,
    HEADERS      = 1,
    CONTENT      = 2,
    DONE         = 3
};

enum class ParseResult {
    INCOMPLETE   = 0,   // 数据不够，继续读
    SUCCESS      = 1,   // 解析成功
    BAD_REQUEST  = 2    // 格式错误
};
```

---

## 三、parse_line — 行解析

HTTP 协议用 `\r\n` 分隔行。但 TCP 是字节流，行可能被拆成两个包到达，所以行解析是分片处理的第一道关：

```cpp
bool HttpParser::parse_line(std::string& line) {
    line.clear();
    if (cursor_ >= buffer_.size()) return false;

    size_t pos = cursor_;
    while (pos < buffer_.size()) {
        char ch = buffer_[pos];

        if (ch == '\r') {
            if (pos + 1 >= buffer_.size()) {
                return false;   // \r 在缓冲区尾部，需要更多数据
            }
            if (buffer_[pos + 1] == '\n') {
                line.assign(buffer_, cursor_, pos - cursor_);
                cursor_ = pos + 2;   // 跳过 \r\n
                return true;
            }
            // \r 后面不是 \n — 当行结束处理
            line.assign(buffer_, cursor_, pos - cursor_);
            cursor_ = pos + 1;
            return true;
        }

        if (ch == '\n') {
            line.assign(buffer_, cursor_, pos - cursor_);
            cursor_ = pos + 1;
            return true;
        }
        ++pos;
    }
    return false;  // 扫描完没找到行尾符
}
```

两个关键点：

1. **`\r` 在缓冲区末尾** → 返回 `false`，等下一次 `parse()` 追加数据后再试
2. **从 `cursor_` 开始扫描，不是每次从头扫** → 类似双指针，已解析过的数据不会重复处理

---

## 四、parse — 主入口

```cpp
ParseResult HttpParser::parse(const char* data, size_t len) {
    buffer_.append(data, len);  // 追加到累积缓冲区

    while (true) {
        if (state_ == ParseState::CONTENT) {
            return parse_content();
        }
        if (state_ == ParseState::DONE) {
            return ParseResult::SUCCESS;
        }

        std::string line;
        if (!parse_line(line)) {
            return ParseResult::INCOMPLETE;  // 行还没收完整
        }

        ParseResult ret = ParseResult::SUCCESS;
        switch (state_) {
        case ParseState::REQUEST_LINE:
            ret = parse_request_line(line);
            break;
        case ParseState::HEADERS:
            ret = parse_headers(line);
            break;
        default: break;
        }

        if (ret != ParseResult::SUCCESS) {
            return ret;
        }
    }
}
```

**`buffer_.append(data, len)` 是分片处理的关键**。新数据总是追加到缓冲区尾部，`cursor_` 跟踪已经解析到哪个位置。这样不管请求被拆成多少个 TCP 包，逻辑都是统一的。

---

## 五、parse_request_line — 解析请求行

请求行格式：`METHOD URL HTTP/1.1`

```cpp
ParseResult HttpParser::parse_request_line(const std::string& line) {
    // "GET /index.html HTTP/1.1"
    //   ↑     ↑           ↑
    //  pos1  pos2

    size_t pos1 = line.find(' ');
    if (pos1 == std::string::npos) return ParseResult::BAD_REQUEST;

    size_t pos2 = line.find(' ', pos1 + 1);
    if (pos2 == std::string::npos) return ParseResult::BAD_REQUEST;

    std::string method_str = line.substr(0, pos1);
    std::string url_str     = line.substr(pos1 + 1, pos2 - pos1 - 1);
    std::string version_str = line.substr(pos2 + 1);
```

### 方法解析

```cpp
    if (method_str == "GET") {
        request_.method = HttpMethod::GET;
    } else if (method_str == "POST") {
        request_.method = HttpMethod::POST;
    } else {
        request_.method = HttpMethod::UNKNOWN;
        return ParseResult::BAD_REQUEST;  // 只支持 GET 和 POST
    }
```

### URL 处理 — 两个特殊逻辑

```cpp
    // 去除 http:// 前缀（代理请求）
    if (url_str.size() > 7 && url_str.compare(0, 7, "http://") == 0) {
        url_str = url_str.substr(7);
        size_t slash = url_str.find('/');
        if (slash != std::string::npos) {
            url_str = url_str.substr(slash);
        } else {
            url_str = "/";
        }
    }

    // 根路径 → 默认页面（原始项目行为）
    if (url_str == "/") {
        url_str = "/judge.html";
    }

    if (url_str.empty() || url_str[0] != '/') {
        return ParseResult::BAD_REQUEST;
    }
```

`http://` 前缀处理是为了兼容代理请求（某些客户端发的是完整 URL）。

`/ → /judge.html` 是原始项目的行为——根路径默认跳到登录判断页面。测试里专门有一条验证这个行为。

### 版本检查

```cpp
    if (version_str != "HTTP/1.1" && version_str != "HTTP/1.0") {
        return ParseResult::BAD_REQUEST;
    }

    state_ = ParseState::HEADERS;
    return ParseResult::SUCCESS;
}
```

只支持 HTTP/1.0 和 1.1。HTTP/0.9 或 HTTP/2 直接 BAD_REQUEST。

---

## 六、parse_headers — 解析头部

```cpp
ParseResult HttpParser::parse_headers(const std::string& line) {
    // 空行 → 头部结束
    if (line.empty()) {
        if (content_length_ > 0) {
            state_ = ParseState::CONTENT;
            return ParseResult::SUCCESS;
        }
        state_ = ParseState::DONE;
        return ParseResult::SUCCESS;
    }
```

**空行（`\r\n\r\n` 中间的 `\r\n` 被 parse_line 提取后变为空字符串）是头部和 body 的分界线**。收到空行后：
- 有 `Content-Length` → 进入 CONTENT 阶段
- 没有 → 直接完成

```cpp
    // "Host: localhost"
    //    ↑
    //  colon
    size_t colon = line.find(':');
    if (colon == std::string::npos) {
        return ParseResult::SUCCESS;  // 跳过无冒号行
    }

    std::string name  = line.substr(0, colon);
    std::string value = line.substr(colon + 1);

    // 去除 value 前导空白
    size_t vstart = value.find_first_not_of(" \t");
    if (vstart != std::string::npos) {
        value = value.substr(vstart);
    } else {
        value.clear();
    }

    // 记录 Content-Length
    if (name == "Content-Length") {
        content_length_ = static_cast<size_t>(std::atol(value.c_str()));
    }

    HttpHeader h;
    h.name  = name;
    h.value = value;
    request_.headers.push_back(h);

    return ParseResult::SUCCESS;
}
```

全部头部都存在 `vector<HttpHeader>` 里，通过 `get_header(name)` 查询。不区分已知头部和自定义头部，保持通用性。

---

## 七、parse_content — 读取 body

```cpp
ParseResult HttpParser::parse_content() {
    size_t total_needed = cursor_ + content_length_;
    if (buffer_.size() < total_needed) {
        return ParseResult::INCOMPLETE;  // body 还没收全
    }

    request_.body.assign(buffer_, cursor_, content_length_);
    cursor_ = total_needed;
    state_  = ParseState::DONE;
    return ParseResult::SUCCESS;
}
```

关键：body 数据可能分片到达。如果当前数据不够 `content_length_` 字节，返回 `INCOMPLETE`，让调用方继续读网络数据再喂入。

---

## 八、分片处理演示

这是 HTTP 1.1 持久连接的基本要求——TCP 是字节流，一个请求可能被 TCP 栈拆成多个包：

```
第 1 次: parse("GET / HT", 7)
           → parse_line 找不到 \r\n → INCOMPLETE

第 2 次: parse("TP/1.1\r\n\r\n", 12)
           → buffer_ = "GET / HTTP/1.1\r\n\r\n"
           → parse_line 成功 → REQUEST_LINE 成功 → HEADERS 遇到空行 → DONE
           → SUCCESS
```

数据累积在 `buffer_` 里，`cursor_` 跟踪进度。**不管怎么拆包，逻辑统一。**

POST body 同样支持分片：

```
第 1 次: parse(headers, len1)
           → 头部完成，content_length_ = 10
           → 但 body 只有 5 字节 → INCOMPLETE

第 2 次: parse(剩下的 5 字节, 5)
           → body 凑齐 10 字节 → SUCCESS
```

---

## 九、HttpRequest 辅助方法

```cpp
struct HttpRequest {
    HttpMethod          method  = HttpMethod::GET;
    std::string         url;
    std::string         version;
    std::vector<HttpHeader> headers;
    std::string         body;

    std::string get_header(const std::string& name) const {
        for (const auto& h : headers) {
            if (h.name == name) return h.value;
        }
        return "";
    }

    bool keep_alive() const {
        std::string conn = get_header("Connection");
        return conn == "keep-alive";
    }

    void reset() {
        method = HttpMethod::GET;
        url.clear();
        version.clear();
        headers.clear();
        body.clear();
    }
};
```

`keep_alive()` 判断连接是否复用。HTTP/1.1 默认保持连接，除非 `Connection: close`。这是后面模块 9 实现长连接的基础。

---

## 十、C++ 风格改进

| 改进点 | 原始代码 | 从零版 |
|--------|---------|--------|
| 缓冲区 | `char[2048]` 固定大小 | `std::string buffer_` 动态扩容 |
| 字符串操作 | `char*` 就地改 `\0`、`atol`/`strpbrk`/`strspn` | `std::string::find`、`std::stoi`，只读解析 |
| 结果存储 | 散落在 `http_conn` 成员变量 | 集中在 `HttpRequest` 结构体 |
| 状态机 | 裸 `int` 常量 | `enum class` 类型安全 |
| 依赖 | 强依赖 socket/epoll/mmap/MySQL | **零依赖**，纯解析逻辑 |

最重要的一点：**把解析逻辑从 `http_conn` 里抽出来成为独立的 `HttpParser` 类**。原始代码的 `process_read()` 里，解析、socket 操作、mmap、CGI 全搅在一起。拆开后，解析器可以脱离网络环境独立测试——这对开发和调试极其重要。

---

## 十一、测试覆盖

`test_http_parser.cpp` — **35 项断言全部通过**：

| 测试 | 覆盖内容 |
|------|----------|
| `test_simple_get` | 完整 GET：方法/URL/版本/多个头部/keep_alive/body 为空 |
| `test_post_with_body` | POST + Content-Length + body 提取 |
| `test_root_url` | `/` → `/judge.html`（原始行为） |
| `test_http_prefix` | `http://host/path` → `/path` |
| `test_bad_version` | HTTP/0.9 → BAD_REQUEST |
| `test_bad_method` | DELETE → BAD_REQUEST |
| `test_incomplete_then_complete` | 请求行分成两片到达，拼接后正确解析 |
| `test_incomplete_body` | 头部和 body 分开到达，body 凑齐后正确解析 |
| `test_connection_close` | `Connection: close` → `keep_alive() == false` |
| `test_reset` | 同一个解析器处理两个请求（复用） |
| `test_no_host` | 无 Host 头也正常解析，get_header 返回空 |

---

## 十二、与后续模块的关系

HttpParser 将在模块 9 总装时嵌入 `HttpConnection` 类：

```
Socket read → buffer → HttpParser::parse() → HttpRequest
                                              ↓
                            do_request() 根据 method/url 路由
```

后面的模块 6（数据库连接池）用于处理 POST 登录/注册请求查询 MySQL，模块 7（epoll）负责 I/O 多路复用，模块 8（Reactor/Proactor）决定事件处理模式。

---

> 上一篇：[从零构建 Web 服务器（四）：定时器](/blog/tinywebserver-timer)
> 下一篇：[从零构建 Web 服务器（六）：数据库连接池](/blog/tinywebserver-sql)
> 项目地址：[qinguoyi/TinyWebServer](https://github.com/qinguoyi/TinyWebServer)
> 编译环境：g++ 16.1.0 (MSYS2 MinGW64) + C++11
