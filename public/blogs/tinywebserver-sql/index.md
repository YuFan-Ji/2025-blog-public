## 前言

[模块 5](/blog/tinywebserver-http) 已经能解析 HTTP 请求了。当收到 `POST /login` 时，服务器需要查询数据库验证用户名密码——这时候不能每次都新建连接（三次握手 + 认证开销太大），需要**连接池**。

新增 `include/sql_conn_pool.h`，**31 项断言全部通过**。同时给模块 1 的 `Semaphore` 新增了 `reset()` 方法。

---

## 一、连接池要解决什么

MySQL 连接的生命周期：

```
创建: mysql_init() → mysql_real_connect() → TCP 三次握手 → MySQL 认证
     ↑                                                      耗时 100-500ms
销毁: mysql_close()
```

如果每个 HTTP 请求都新建/销毁一个 MySQL 连接：
- 1000 QPS × 250ms 连接开销 = 250 秒/秒的额外延迟
- 大量 TCP 连接处于 TIME_WAIT 状态，耗尽本地端口

**连接池的方案**：启动时预创建 N 个连接，请求用完归还，不销毁。避免了频繁建立/销毁的开销。

---

## 二、数据结构

```cpp
SqlConnPool (单例)
├── string host_ / user_ / password_ / db_
├── int    port_     = 3306
├── int    max_conn_ = 8
├── list<MYSQL*> conn_list_    连接容器（头取尾插，O(1)）
├── int    free_count_         空闲连接数
├── int    busy_count_         忙连接数
├── Mutex mutex_               保护链表操作
├── Semaphore sem_             信号量（计数 = 空闲连接数）
│
├── init(...)                  预创建 max_conn 个连接
├── get_connection() → MYSQL*  申请连接（无空闲时阻塞）
├── release_connection(conn)   归还连接
├── destroy_pool()             关闭所有连接
├── free_count() / busy_count()
```

**为什么用 `std::list<MYSQL*>`？** 获取连接从头部取（`pop_front`），归还连接插入尾部（`push_back`），两者都是 O(1)。用 `vector` 的话中间删除是 O(n)。

---

## 三、init — 预创建连接

```cpp
void init(const std::string& host, const std::string& user,
          const std::string& password, const std::string& db,
          unsigned int port, int max_conn) {
    destroy_pool();    // 清理旧连接（支持重复调用）

    host_     = host;
    user_     = user;
    password_ = password;
    db_       = db;
    port_     = port;
    max_conn_ = max_conn;

    for (int i = 0; i < max_conn_; ++i) {
        MYSQL* conn = mysql_init(nullptr);
        if (!conn) throw std::runtime_error("mysql_init failed");

        MYSQL* ret = mysql_real_connect(
            conn, host_.c_str(), user_.c_str(),
            password_.c_str(), db_.c_str(),
            port_, nullptr, 0);

        if (!ret) {
            std::string err = mysql_error(conn);
            mysql_close(conn);
            throw std::runtime_error("mysql_real_connect failed: " + err);
        }

        conn_list_.push_back(conn);
        ++free_count_;
    }

    sem_.reset(free_count_);   // 信号量计数 = 空闲连接数
}
```

**`destroy_pool()` 在最前面** — 支持重复 `init()`。测试里只需一次 `instance()`，但多个测试用例可能分别调 `init`。重复初始化先销毁旧的再建新的。

**为什么 init 里用 `sem_.reset()` 而不是构造新 Semaphore？** Semaphore 持有内核资源（`sem_t`），拷贝/移动均已 `= delete`，不能重新赋值。所以给 Semaphore 加了 `reset()` 方法：

```cpp
void reset(int count) {
    sem_destroy(&sem_);
    if (sem_init(&sem_, 0, count) != 0) {
        throw std::runtime_error("sem_init failed in reset()");
    }
}
```

先销毁旧的，再以新计数值重建。这是一个之前没想到的需求——模块 1 时 Semaphore 没有 reset，因为当时信号量的生命周期就是一次构造一次析构。现在连接池需要重复 init，reset 就是必要的接口升级。

---

## 四、get_connection — 申请连接

```cpp
MYSQL* get_connection() {
    if (conn_list_.empty()) return nullptr;

    sem_.wait();     // 计数器 -1，无空闲时阻塞等待

    LockGuard guard(mutex_);
    MYSQL* conn = conn_list_.front();
    conn_list_.pop_front();
    --free_count_;
    ++busy_count_;
    return conn;
}
```

`sem_.wait()` 在 **加锁之前**。为什么？

```
如果先加锁再 sem_.wait():

  lock()
  sem_.wait()         ← 没有空闲连接，阻塞！
                         但锁还被当前线程持有
                         其他线程想 release_connection 归还连接
                         → lock() 阻塞 → 死锁！

正确的顺序:

  sem_.wait()         ← 没有空闲连接，阻塞
                         但不持有锁！
                         其他线程可以 release_connection 归还
                         → sem_.post() 唤醒我 → 我醒来才 lock()
```

这是和 `BlockQueue::pop()` 不同的设计选择。`BlockQueue` 里 wait 放在锁内是因为 `pthread_cond_wait` 内部会自动原子解锁。而 `Semaphore::wait()` 不会自动管理 mutex，所以必须放在锁外。

---

## 五、release_connection — 归还连接

```cpp
bool release_connection(MYSQL* conn) {
    if (!conn) return false;

    {
        LockGuard guard(mutex_);
        conn_list_.push_back(conn);
        ++free_count_;
        --busy_count_;
    }  // guard 析构 → 先解锁
    sem_.post();     // 再唤醒等待者
    return true;
}
```

又是经典的 **先解锁再发信号**。避免 hurry up and wait——被 `sem_.post()` 唤醒的等待者在 `get_connection()` 里立即就能拿到锁。

---

## 六、ConnGuard — RAII 连接守卫

手动管理容易出错：忘了归还、提前 return、抛异常——连接就永远丢失了。

```cpp
class ConnGuard {
public:
    ConnGuard(MYSQL** sql, SqlConnPool* pool)
        : pool_(pool)
    {
        *sql = pool_->get_connection();
        conn_ = *sql;
    }

    ~ConnGuard() {
        if (conn_ && pool_) {
            pool_->release_connection(conn_);
        }
    }

    ConnGuard(const ConnGuard&) = delete;
    ConnGuard& operator=(const ConnGuard&) = delete;

private:
    MYSQL*        conn_ = nullptr;
    SqlConnPool*  pool_ = nullptr;
};
```

用法：

```cpp
MYSQL* mysql = nullptr;
{
    ConnGuard guard(&mysql, SqlConnPool::instance());
    mysql_query(mysql, "SELECT * FROM user");
    // ...
}  // guard 析构 → 自动 release_connection
```

不管作用域内是正常执行完、提前 return、还是抛异常，`~ConnGuard()` 都会执行，连接一定被归还。

和模块 1 的 `LockGuard` 是同一个 RAII 思想：**构造时获取资源，析构时释放资源**。资源可以是锁、文件、连接——模式统一。

---

## 七、destroy_pool — 销毁所有连接

```cpp
void destroy_pool() {
    LockGuard guard(mutex_);
    for (auto* conn : conn_list_) {
        mysql_close(conn);
    }
    conn_list_.clear();
    free_count_ = 0;
    busy_count_ = 0;
}
```

遍历关闭每个连接，清空链表，重置计数。但不 reset 信号量——因为 `Semaphore` 内部维护的 counter 和这里 `free_count_` 是独立的两个概念。`init()` 会在创建新连接后调 `sem_.reset(free_count_)` 同步信号量。

---

## 八、为什么不用 `Condition` 而用 `Semaphore`

这是两次设计选择的一致性：

| 组件 | 同步原语 | 原因 |
|------|---------|------|
| ThreadPool | Semaphore | 天然的任务计数器 |
| SqlConnPool | Semaphore | 天然的**资源**计数器 |
| BlockQueue | Condition | 复杂的唤醒条件（while 非空） |

`Semaphore` 的语义和连接池精确匹配：

```
sem_.wait()  = "我要一个连接"      → 计数器 -1
sem_.post()  = "我归还一个连接"    → 计数器 +1
```

如果换成 `Condition`，需要自己维护空闲计数器 + while 循环检查。多此一举。

---

## 九、对比原始代码的改进

| 改进点 | 原始代码 | 从零版 |
|--------|---------|--------|
| 连接容器 | 裸指针手动管理 | `std::list<MYSQL*>` RAII |
| 锁管理 | 手动 `lock/unlock` | `LockGuard` 异常安全 |
| 连接归还 | 手动调用（容易忘） | 新增 `ConnGuard` RAII 自动 |
| 信号量重置 | 不支持重复 init | 新增 `Semaphore::reset()` |
| 类设计 | 普通类 | 单例模式 |
| 错误处理 | `exit(1)` 暴力退出 | `std::runtime_error` 异常 |

---

## 十、测试覆盖

需要 MariaDB 11.4.12 运行在本地，库 `tinywebserver` 有表 `user`（id=1, username=admin, password=admin123）。

**31 项断言全部通过**：

| 测试 | 覆盖内容 |
|------|----------|
| `test_pool_init` | init 4 个连接，验证 free/busy/max 计数 |
| `test_get_release` | 获取一个连接，执行 SELECT，验证行数据（id=1, username=admin），归还 |
| `test_raii_guard` | ConnGuard 自动获取/归还，作用域结束后 busy=0 |
| `test_exhaust_pool` | 全部 4 个连接取出，free=0，再全部归还，free=4 |
| `test_concurrent_access` | 4 线程并发获取连接并查询，全部成功 |
| `test_singleton` | 两次 instance() 返回同一指针 |

编译需要 MariaDB 头文件和库：

```bash
g++ -std=c++11 -pthread -Wall -Iinclude -I/mingw64/include/mariadb \
    tests/test_sql_pool.cpp -L/mingw64/lib -lmariadb \
    -o tests/test_sql_pool.exe && ./tests/test_sql_pool.exe
```

---

## 十一、模块串联

```
模块 6: SqlConnPool + ConnGuard
         │
         ├── Semaphore (信号量资源计数)
         ├── Mutex + LockGuard (临界区保护)
         └── std::list<MYSQL*> (RAII 容器管理)

模块 5: HttpParser           ← HTTP 状态机解析

模块 4: SortTimerList        ← 升序链表定时器

模块 3: ThreadPool           ← 泛型线程池

模块 2: Logger + BlockQueue  ← 日志系统

模块 1: Locker               ← 锁 / 信号量 / 条件变量
```

6 个模块全部完成，基础组件和核心业务逻辑齐备。接下来只剩下：
- **模块 7**：I/O 多路复用（epoll）
- **模块 8**：Reactor & Proactor 模式
- **模块 9**：WebServer 总装

---

> 上一篇：[从零构建 Web 服务器（五）：HTTP 解析器](/blog/tinywebserver-http)
> 下一篇：[从零构建 Web 服务器（七）：I/O 多路复用](/blog/tinywebserver-epoller)
> 项目地址：[qinguoyi/TinyWebServer](https://github.com/qinguoyi/TinyWebServer)
> 编译环境：g++ 16.1.0 (MSYS2 MinGW64) + C++11
