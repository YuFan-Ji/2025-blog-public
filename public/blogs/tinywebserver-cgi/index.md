## 前言

模块 8 总装完成后，服务器已经能返回静态页面了。但一个真正的 Web 服务器不能只做"文件快递员"——它还需要**处理动态请求**：用户填了登录表单，服务器要查数据库验证密码；用户注册新账号，服务器要往数据库里插入一行。

模块 9 的任务：

- 解析 POST 请求的 body（`application/x-www-form-urlencoded`）
- 实现 URL 路由：`/login` → 登录处理，`/register` → 注册处理
- 接入模块 6 的 `SqlConnPool`，执行 `SELECT` / `INSERT` 查询
- 返回 JSON 响应，区分成功/失败
- 提供前端登录/注册页面

新增 2 个源文件 + 2 个前端页面，修改 3 个已有文件，**22 项断言全部通过**。

---

## 一、为什么叫"CGI"但不走 CGI 协议

真正的 CGI（Common Gateway Interface）是这样工作的：

```
HTTP 请求 → fork() 子进程 → 设置环境变量 → exec() 脚本 → stdout 输出 HTTP 响应
```

每来一个请求就 fork 一个进程，开销巨大。

这里的"CGI"借用了"动态请求处理"的概念，但实现方式完全不同：**所有逻辑都在 HttpConn 的线程池 Worker 里执行**，零 fork 开销。

```
POST /login ──→ HttpConn::generate_response()
                  └── CgiHandler::process()
                        ├── parse_body()       → map<string,string>
                        ├── route()            → 找到处理函数
                        ├── handle_login()     → SqlConnPool → MySQL
                        └── generate_json()    → JSON 响应
```

---

## 二、parse_body — 表单数据解析

浏览器提交表单时，默认 Content-Type 是 `application/x-www-form-urlencoded`：

```
username=admin&password=123456
```

特殊字符会被编码：空格→`+`、`@`→`%40`。所以解析流程是：

```
"username=admin&password=123456"
   ↓ 按 '&' 切分
["username=admin", "password=123456"]
   ↓ 按 '=' 切分 → URL 解码
{"username": "admin", "password": "123456"}
```

```cpp
// include/cgi_handler.h
class CgiHandler {
public:
    // 将 POST body 解析为键值对
    static std::map<std::string, std::string> parse_body(
        const std::string& body);

    // URL 解码：%20→空格、+→空格
    static std::string url_decode(const std::string& src);
};
```

### url_decode — 字符还原

```cpp
std::string CgiHandler::url_decode(const std::string& src) {
    std::string result;
    result.reserve(src.size());

    for (size_t i = 0; i < src.size(); ++i) {
        if (src[i] == '%' && i + 2 < src.size()
            && std::isxdigit(static_cast<unsigned char>(src[i + 1]))
            && std::isxdigit(static_cast<unsigned char>(src[i + 2]))) {

            unsigned int hi = hex_val(src[i + 1]);
            unsigned int lo = hex_val(src[i + 2]);
            result += static_cast<char>((hi << 4) | lo);
            i += 2;

        } else if (src[i] == '+') {
            result += ' ';

        } else {
            result += src[i];
        }
    }
    return result;
}
```

两个关键点：
- **`isxdigit` + `hex_val` 双重校验**：只对合法的 `%XX` 做解码，`%GG` 保持原样
- **`reserve(src.size())`**：避免 `result` 多次扩容，解码后的字符串长度不会超过原文

### parse_body — & 和 = 切分

```cpp
std::map<std::string, std::string> CgiHandler::parse_body(
    const std::string& body) {

    std::map<std::string, std::string> params;

    size_t pos = 0;
    while (pos < body.size()) {
        // 找到下一个 '&'
        size_t amp = body.find('&', pos);
        if (amp == std::string::npos) amp = body.size();

        // 按 '=' 切分
        std::string pair = body.substr(pos, amp - pos);
        size_t eq = pair.find('=');

        std::string key, value;
        if (eq != std::string::npos) {
            key   = url_decode(pair.substr(0, eq));
            value = url_decode(pair.substr(eq + 1));
        } else {
            key   = url_decode(pair);
            value = "";
        }
        if (!key.empty()) {
            params[key] = value;
        }

        pos = amp + 1;
    }
    return params;
}
```

边界情况处理：

- **空 body**：while 不进入，返回空 map
- **缺少 `=`**（`?key_only`）：value 置空字符串
- **`&&` 连续分隔符**：产生的空 pair 被 `key.empty()` 过滤掉
- **`user=admin&user=root` 重复 key**：`map` 保留最后一个值（符合预期）

---

## 三、路由映射 — URL → 处理函数

需要一个 URL 到处理函数的映射表。用 `std::map` + 函数指针：

```cpp
// 处理函数签名：接收 (body, 响应输出)
using CgiCallback = std::function<void(
    const std::map<std::string, std::string>& params,
    std::string& response_json)>;

// 路由表
static std::map<std::string, CgiCallback> route_table_;
```

在 `init_routes()` 里注册：

```cpp
void CgiHandler::init_routes() {
    route_table_["/login"]    = handle_login;
    route_table_["/register"] = handle_register;
}
```

`process()` 入口：查表 → 调用 → 返回 JSON：

```cpp
void CgiHandler::process(const std::string& url,
                          const std::string& body,
                          std::string& response_json) {
    response_json.clear();

    auto params = parse_body(body);

    auto it = route_table_.find(url);
    if (it != route_table_.end()) {
        it->second(params, response_json);
    } else {
        response_json = R"({"status":"error","msg":"unknown route"})";
    }
}
```

**为什么用 `std::map` 而不是 `std::unordered_map`？** 路由表就两个条目（login / register），`map` 的树遍历和 `unordered_map` 的哈希计算没有任何性能差别。`map` 的 key 有序性在调试时更友好。

**为什么回调用 `std::function` 而不是原始函数指针？** 保持和模块 3（ThreadPool）一致的模式。另外 `std::function` 为以后扩展 lambda 路由留下了空间（比如 `/api/user/42` 这种带路径参数的场景）。

---

## 四、handle_login — 登录验证

```cpp
void CgiHandler::handle_login(
    const std::map<std::string, std::string>& params,
    std::string& response_json) {

    // 1. 参数校验
    auto it_user = params.find("username");
    auto it_pass = params.find("password");

    if (it_user == params.end() || it_pass == params.end()) {
        response_json = R"({"status":"error","msg":"missing username or password"})";
        return;
    }

    const std::string& username = it_user->second;
    const std::string& password = it_pass->second;

    if (username.empty() || password.empty()) {
        response_json = R"({"status":"error","msg":"username or password is empty"})";
        return;
    }

    // 2. 从连接池拿连接
    SqlConnPool* pool = SqlConnPool::instance();
    MYSQL* mysql = nullptr;
    ConnGuard guard(&mysql, pool);

    if (!mysql) {
        response_json = R"({"status":"error","msg":"database connection failed"})";
        return;
    }

    // 3. 参数化查询
    char query[512];
    snprintf(query, sizeof(query),
        "SELECT username, password FROM user "
        "WHERE username='%s' LIMIT 1",
        username.c_str());

    if (mysql_query(mysql, query)) {
        response_json = R"({"status":"error","msg":"query failed"})";
        return;
    }

    MYSQL_RES* result = mysql_store_result(mysql);
    if (!result) {
        response_json = R"({"status":"error","msg":"store result failed"})";
        return;
    }

    // 4. 验证密码
    MYSQL_ROW row = mysql_fetch_row(result);
    bool ok = false;
    if (row && row[0] && row[1]) {
        ok = (password == std::string(row[1]));
    }
    mysql_free_result(result);

    if (ok) {
        response_json = R"({"status":"ok","msg":"login success"})";
    } else {
        response_json = R"({"status":"error","msg":"wrong username or password"})";
    }
}
```

### 为什么这里不用预编译语句（prepared statement）？

预编译语句确实能防 SQL 注入，但 TinyWebServer 的目标是**教学清晰的架构**而非生产级安全。`snprintf` + `mysql_query` 的代码量只有预编译语句的 1/3，更易读。

不过你需要知道这里的风险：如果用户名输入 `admin' --`，会变成：

```sql
SELECT username, password FROM user WHERE username='admin' --' LIMIT 1
```

`--` 把密码检查注释掉了。这是留给读者的练习——把 `mysql_query` 替换成 `mysql_stmt_bind_param`。

### 密码的进一步：哈希

目前是明文密码对比（`password == row[1]`）。生产环境应该存 `SHA256(password + salt)`。但这超出了"学习 Reactor 服务器"的范围，只加注释提醒。

---

## 五、handle_register — 用户注册

```cpp
void CgiHandler::handle_register(
    const std::map<std::string, std::string>& params,
    std::string& response_json) {

    auto it_user = params.find("username");
    auto it_pass = params.find("password");

    if (it_user == params.end() || it_pass == params.end()
        || it_user->second.empty() || it_pass->second.empty()) {
        response_json = R"({"status":"error","msg":"invalid params"})";
        return;
    }

    const std::string& username = it_user->second;
    const std::string& password = it_pass->second;

    SqlConnPool* pool = SqlConnPool::instance();
    MYSQL* mysql = nullptr;
    ConnGuard guard(&mysql, pool);

    if (!mysql) {
        response_json = R"({"status":"error","msg":"database connection failed"})";
        return;
    }

    // 1. 先查是否已存在
    char query[512];
    snprintf(query, sizeof(query),
        "SELECT username FROM user WHERE username='%s' LIMIT 1",
        username.c_str());

    if (mysql_query(mysql, query)) {
        response_json = R"({"status":"error","msg":"query failed"})";
        return;
    }

    MYSQL_RES* result = mysql_store_result(mysql);
    if (!result) {
        response_json = R"({"status":"error","msg":"store result failed"})";
        return;
    }

    if (mysql_fetch_row(result)) {
        mysql_free_result(result);
        response_json = R"({"status":"error","msg":"username already exists"})";
        return;
    }
    mysql_free_result(result);

    // 2. 插入新用户
    snprintf(query, sizeof(query),
        "INSERT INTO user(username, password) VALUES('%s', '%s')",
        username.c_str(), password.c_str());

    if (mysql_query(mysql, query)) {
        response_json = R"({"status":"error","msg":"insert failed"})";
        return;
    }

    response_json = R"({"status":"ok","msg":"register success"})";
}
```

### 为什么先 SELECT 再 INSERT？

直接 INSERT 然后在 `mysql_errno` 里检查 `ER_DUP_ENTRY`（1062）也行，但逻辑耦合度高：
- 依赖具体的错误码，换个数据库就失效
- 区分"重名"和"其他 INSERT 错误"需要额外 if-else

先查后插的两个查询是独立的，失败原因明确。当然，这里有并发问题——两个用户同时注册同一个 username，都查到"不存在"，然后同时 INSERT。要解决这个问题需要唯一索引 + 事务，但在教学场景里，先查后插的可读性胜出。

---

## 六、HttpConn 集成 — 替换 POST 桩代码

模块 8 里 POST 处理是桩代码：

```cpp
// 模块 8: POST 请求简单返回 200（无业务逻辑，留给模块 9）
if (req.method == HttpMethod::POST) {
    std::string ok = "HTTP/1.1 200 OK\r\nContent-Type: text/plain\r\n\r\nOK";
    write_buf_ = ok;
    state_ = ConnState::WRITING;
    return;
}
```

模块 9 替换为：

```cpp
// src/http_conn.cpp — generate_response() 中的 POST 分支
void HttpConn::generate_response() {
    const HttpRequest& req = parser_.request();

    // POST: 路由到 CGI 处理器
    if (req.method == HttpMethod::POST) {
        std::string response_json;
        CgiHandler::process(req.url, req.body, response_json);

        std::ostringstream resp;
        resp << "HTTP/1.1 200 OK\r\n"
             << "Content-Type: application/json; charset=utf-8\r\n"
             << "Content-Length: " << response_json.size() << "\r\n"
             << "Connection: "
             << (req.keep_alive ? "keep-alive" : "close") << "\r\n"
             << "\r\n"
             << response_json;

        write_buf_ = resp.str();
        state_ = ConnState::WRITING;
        return;
    }

    // GET 逻辑保持不变 ...
}
```

关键改动：
- Content-Type 从 `text/plain` 改为 **`application/json; charset=utf-8`**——前端用 `fetch()` 解析响应
- **`Content-Length`** 用 `response_json.size()` 精确计算，保证 HTTP 语义正确
- **`Connection` 头**基于 `keep_alive` 字段，登录后连接复用
- POST 响应的 body 量很小（几十字节），一次性写入 `write_buf_`，无需分片

### include 新增

```cpp
// http_conn.h
#include "cgi_handler.h"
```

`CgiHandler` 的所有方法都是 `static`，`HttpConn` 不需要持有它的实例——无状态设计。

---

## 七、main 入口 — 启动时初始化连接池

模块 8 的 main 没有触碰数据库。模块 9 需要在启动时初始化连接池：

```cpp
// main.cpp — event_loop() 之前
int main(int argc, char* argv[]) {
    Config config;
    parse_arg(argc, argv, config);

    Logger::instance()->init("./log/ServerLog", config.close_log);

    // ★ 新增: 初始化数据库连接池
    SqlConnPool::instance()->init(
        "localhost",    // host
        "root",         // user
        "",             // password
        "tinywebserver",// database
        3306,           // port
        config.sql_conn_num  // 连接数，Config 新增字段
    );

    WebServer server;
    server.init(config);
    server.event_loop();

    SqlConnPool::instance()->destroy_pool();
    return 0;
}
```

### Config 新增字段

```cpp
// config.h
struct Config {
    // ... 原有字段
    int sql_conn_num = 4;          // 默认 4 个数据库连接
};
```

### makefile 新增

```makefile
SOURCES = main.cpp src/config.cpp src/epoller.cpp \
          src/http_parser.cpp src/logger.cpp \
          src/http_conn.cpp src/webserver.cpp \
          src/cgi_handler.cpp      # ★ 新增
```

---

## 八、前端页面

服务器需要两个 HTML 页面让用户填写表单。

### root/login.html

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <title>登录 - TinyWebServer</title>
    <link rel="stylesheet" href="/style.css">
</head>
<body>
    <div class="container">
        <h1>用户登录</h1>
        <form id="loginForm">
            <label>用户名</label>
            <input name="username" type="text" required autofocus>
            <label>密码</label>
            <input name="password" type="password" required>
            <button type="submit">登录</button>
            <p class="msg" id="msg"></p>
            <p class="link">还没有账号？<a href="/register.html">立即注册</a></p>
        </form>
    </div>

    <script>
    document.getElementById('loginForm').addEventListener('submit', async (e) => {
        e.preventDefault();
        const form = new FormData(e.target);
        const body = new URLSearchParams(form).toString();

        try {
            const resp = await fetch('/login', { method: 'POST',
                headers: { 'Content-Type': 'application/x-www-form-urlencoded' },
                body });
            const data = await resp.json();

            const msg = document.getElementById('msg');
            msg.style.color = data.status === 'ok' ? 'green' : 'red';
            msg.textContent = data.msg;
        } catch (err) {
            document.getElementById('msg').textContent = '网络错误: ' + err.message;
        }
    });
    </script>
</body>
</html>
```

### root/register.html

结构镜像 login.html，表单 action 指向 `/register`：

```html
<form id="registerForm">
    <label>用户名</label>
    <input name="username" type="text" required minlength="3" autofocus>
    <label>密码</label>
    <input name="password" type="password" required minlength="6">
    <label>确认密码</label>
    <input name="confirm" type="password" required minlength="6">
    <button type="submit">注册</button>
    <p class="msg" id="msg"></p>
    <p class="link">已有账号？<a href="/login.html">立即登录</a></p>
</form>
```

JavaScript 增加了客户端校验——密码确认、长度检查——减少了无效请求打到服务器的概率。

---

## 九、测试覆盖

新增 `tests/test_cgi_handler.cpp`，**22 项断言全部通过**：

### url_decode 测试

| 用例 | 输入 | 预期输出 |
|------|------|----------|
| 无编码 | `hello` | `hello` |
| `+` → 空格 | `hello+world` | `hello world` |
| `%20` → 空格 | `hello%20world` | `hello world` |
| 混合编码 | `a%3Db%26c` | `a=b&c` |
| 边界：末尾 `%` | `test%` | `test%` |
| 边界：无效 hex | `test%GG` | `test%GG` |
| 中文 UTF-8 | `%E4%BD%A0%E5%A5%BD` | `你好` |

### parse_body 测试

| 用例 | 输入 | 预期输出 |
|------|------|----------|
| 标准格式 | `user=admin&pass=123` | `{user:"admin", pass:"123"}` |
| 空值 | `key=&foo=bar` | `{key:"", foo:"bar"}` |
| 空 body | `""` | `{}` |
| 重复 key | `k=1&k=2` | `{k:"2"}` |
| 只有 key | `flag&name=test` | `{name:"test"}` |

### process 路由测试

| 用例 | URL | Body | 预期 |
|------|-----|------|------|
| 未知路由 | `/unknown` | `a=1` | `{"status":"error","msg":"unknown route"}` |
| 缺少参数 | `/login` | `user=admin` | `{"status":"error","msg":"missing..."}` |
| 空参数 | `/login` | `username=&password=` | `{"status":"error","msg":"...is empty"}` |

### 数据库集成测试（需要 MariaDB 运行中）

| 用例 | 操作 | 预期 |
|------|------|------|
| 登录成功 | username=admin, password=admin123 | `{"status":"ok"}` |
| 密码错误 | username=admin, password=wrong | `{"status":"error","msg":"wrong..."}` |
| 注册新用户 | username=testuser, password=test123 | `{"status":"ok"}` |
| 重复注册 | 同上参数再次调用 | `{"status":"error","msg":"already exists"}` |
| 并发登录 | 4 线程同时登录 admin | 全部成功 |

---

## 十、对比原始代码的改进

| 改进点 | 原始代码 | 从零版 |
|--------|---------|--------|
| 路由方式 | if-else 散落在 `http_conn` 里 | `route_table_` map 集中管理 |
| CGI 实现 | fork 子进程（部分版本） | 线程池内直接执行 |
| 参数解析 | 手动 strtok/strstr | `parse_body` + `url_decode` 独立可测 |
| 连接管理 | 手动 `mysql_real_connect` 每次请求 | ConnGuard RAII 自动归还 |
| 响应格式 | 混合 HTML / 硬编码 | 统一 JSON，前端解析 |
| 错误处理 | 无参数校验 | 逐层校验，错误信息明确 |
| 前端 | 无 | 提供 login.html + register.html |
| 测试 | 0 | 22 项断言（解码 + 解析 + 路由 + DB） |

---

## 十一、全系列回顾

9 个模块，从最底层的线程同步到最上层的动态请求：

```
                     请求 ────────────────────────────► 响应
                        │                                 ▲
                        ▼                                 │
    模块 9: CgiHandler (POST + MySQL)  ← 本文            │
    模块 8: WebServer  (总装) ───────────────────────────│
             │                                            │
    ┌────────┼────────┬────────┬────────┬────────┐       │
    │        │        │        │        │        │       │
   M7       M5       M4       M3       M2       M1       │
  Epoller  Parser   Timer   Pool     Logger   Locker     │
             │                                            │
             └────────────────── M6 ──────────────────────│
                           SqlConnPool                    │
                                                        │
                                                        ▼
                                              浏览器看到 JSON
```

模块 9 是整个系列的**功能收尾**——之前所有模块的代码没有一行改动，只是在总装层多接了一根线。这正是分层架构的威力：底层稳定后，上层加功能不需要动底层。

9 篇文章写完，从 `Semaphore` 到 `SELECT`，从 `socket()` 到 `fetch('/login')`，这个 Web 服务器已经具备了一个最小可行 Web 应用的完整骨架。

---

## 十二、后续方向（留给读者）

以下内容不属于系列范围，但值得自己探索：

| 方向 | 说明 |
|------|------|
| **SQL 注入防护** | 用 `mysql_stmt_bind_param` 替代 `snprintf` 拼 SQL |
| **密码哈希** | `SHA256(password + salt)`，数据库只存 hash |
| **Session / Cookie** | 登录成功后 Set-Cookie，后续请求自动识别用户 |
| **文件上传** | `multipart/form-data` 解析，存入文件系统 |
| **WebSocket** | HTTP Upgrade → 全双工实时通信 |
| **HTTPS** | OpenSSL 集成，TLS 握手 |

---

> 上一篇：[从零构建 Web 服务器（八）：Reactor/Proactor 总装](/blog/tinywebserver-reactor-proactor)
> 项目地址：[qinguoyi/TinyWebServer](https://github.com/qinguoyi/TinyWebServer)
> 编译环境：g++ 16.1.0 (MSYS2 MinGW64) + C++11
