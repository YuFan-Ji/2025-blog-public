## 前言

[上一篇](/blog/tinywebserver-locker) 完成了线程同步四件套——Semaphore、Mutex、LockGuard、Condition。模块 1 是地基，模块 2 在上面盖了两层楼：**阻塞队列**是第一层，**日志系统**是第二层。

一共写了 3 个新文件 + 1 个测试文件：

| 文件 | 作用 |
|------|------|
| `include/block_queue.h` | 阻塞队列模板类 |
| `include/logger.h` | 日志系统头文件（单例 + 宏） |
| `src/logger.cpp` | 日志系统实现 |
| `tests/test_logger.cpp` | 27 个测试用例 |

---

## 一、BlockQueue — 阻塞队列

### 它是什么

一个线程安全的**循环队列**，生产者往里放，消费者从里取。队列空了消费者就睡觉等，队列满了生产者就直接拒绝。

底层用的是模块 1 的 `Mutex` + `Condition`，队列本身是一个循环数组（`T* data_`），头和尾到了数组边界就绕回 0（模运算）。

### 为什么需要它

日志系统异步模式的核心依赖。写日志的线程是"生产者"，后台异步刷盘的线程是"消费者"，中间用这个队列解耦。写日志的线程不需要等磁盘 I/O，格式化完往队列一扔就回去干活。

### 成员一览

```
BlockQueue<T>
├── T*     data_        循环数组
├── int    capacity_    最大容量
├── int    size_        当前元素数
├── int    front_       头指针（下次 pop 的位置）
├── int    back_        尾指针（上次 push 的位置）
├── Mutex  mutex_       互斥锁
├── Condition cond_     条件变量（消费者用它睡觉/被唤醒）
│
├── push(item)  → bool  入队，满了返回 false
├── pop(item)  → bool   出队，空了阻塞等
├── pop(item, ms) → bool  出队，最多等 ms 毫秒，超时返回 false
├── empty() / full() / size()
```

### push 的实现

```cpp
bool push(const T& item) {
    LockGuard guard(mutex_);          // 加锁
    if (size_ >= capacity_) {
        return false;                 // 满了，拒绝
    }
    back_ = (back_ + 1) % capacity_;  // 尾指针循环前移
    data_[back_] = item;              // 写入
    ++size_;
    cond_.notify_one();               // 叫醒一个消费者
    return true;
}  // guard 析构，自动解锁
```

逻辑链：加锁 → 检查容量 → 写入 → 通知消费者 → 解锁。简单直接。

### pop 的实现（阻塞版）

```cpp
bool pop(T& item) {
    LockGuard guard(mutex_);
    while (size_ == 0) {             // while 不是 if！
        cond_.wait(mutex_.native_handle());  // 原子：解锁→睡觉→醒来→加锁
    }
    front_ = (front_ + 1) % capacity_;
    item = data_[front_];
    --size_;
    return true;
}
```

### 为什么 `while` 不能是 `if`

这是面试高频题。`cond_.wait()` 醒来后有两种情况：

1. **被生产者的 `notify_one()` 正常唤醒** → 队列有数据
2. **虚假唤醒**（pthread 实现 bug、系统信号等）→ 队列仍然是空的

用 `if` 的话，情况 2 时会越过检查直接读空队列，程序崩溃。用 `while` 则每次醒来都重新检查条件，安全。

### pop 超时版

跟阻塞版唯一的区别：用 `timed_wait()` 代替 `wait()`，传入一个**绝对时间**的截止时间。超时了返回 `false`，让调用方自己决定怎么办，而不是死等。

需要注意：`pthread_cond_timedwait` 需要的是**绝对时间**，不是相对时间。需要先 `gettimeofday` 拿到当前时间，再加上超时。我最开始搞错了，传了相对时间导致立即超时。

---

## 二、Logger — 日志系统

### 它是什么

一个**单例**的日志写入器，支持：

- **四种级别**：`DEBUG` / `INFO` / `WARN` / `ERROR`
- **两种模式**：同步（直接写文件）和异步（先推队列，后台线程慢慢写）
- **两种切分**：按天（跨天自动换新文件）和按行数（写满 N 行换新文件）

### 单例怎么写

```cpp
static Logger* instance() {
    static Logger logger;    // C++11 保证：多线程同时第一次调用，
    return &logger;          // 只有一个线程执行构造，其余排队等
}
```

这叫 **magic static**，三行代码解决线程安全单例，不需要锁，不需要 `pthread_once`。C++11 标准 §6.7 明确保证了局部静态变量初始化的线程安全性。

### 成员一览

```
Logger
├── char[128] dir_         日志目录（如 "./logs/"）
├── char[128] name_        日志文件名（如 "ServerLog"）
├── int  split_lines_      多少行切一次文件（默认 500 万行）
├── int  buf_size_         缓冲区大小（默认 8192）
├── long long line_count_  当前文件已写行数
├── int  today_            今天是几号（用于跨天检测）
├── FILE* fp_              当前打开的文件句柄
├── char* buf_             格式化缓冲区
├── BlockQueue<string>* queue_  异步消息队列（指针，可能为空）
├── bool  async_           是否异步模式
├── int   close_           是否关闭日志
├── Mutex mutex_           互斥锁（保护 fp_ / line_count_ / 切分逻辑）
├── pthread_t tid_         异步工作线程 ID
│
├── init(file, close, bufsize, split, queuesize) → bool
├── write(level, format, ...)
├── flush()
└── ~Logger()
```

---

## 三、logger.cpp 逐段详解

### 3.1 init — 初始化

```cpp
bool Logger::init(const char* file_name, int close_log,
                  int buf_size, int split_lines, int max_queue_size)
```

参数说明：

| 参数 | 含义 | 典型值 |
|------|------|--------|
| `file_name` | 日志文件路径，可带目录 | `"./logs/ServerLog"` |
| `close_log` | `1` = 关闭所有日志输出 | `0` |
| `buf_size` | 格式化缓冲区大小 | `8192` |
| `split_lines` | 多少行切一个新文件 | `5000000` |
| `max_queue_size` | `>=1` 开启异步，值 = 队列容量 | `0`（同步） |

#### 第一步：清理旧资源

```cpp
if (fp_)  { std::fclose(fp_); fp_ = nullptr; }
delete[] buf_; buf_ = nullptr;
delete queue_; queue_ = nullptr;
```

**为什么要清理？** 因为 Logger 是单例，测试里会多次调用 `init()`。第二次调用时旧的 `fp_` 还指着上一次的文件、`buf_` 还占着上一次的内存。不清理就是内存泄漏 + 文件句柄泄漏。

> 注意：`delete queue_` 不会 join 异步工作线程，多次 `init()` 会创建多个孤儿线程。这是已知局限，生产环境应该改进。

#### 第二步：保存配置 + 分配缓冲区

```cpp
close_       = close_log;
buf_size_    = buf_size;
split_lines_ = split_lines;

buf_ = new char[buf_size_];
std::memset(buf_, 0, buf_size_);
```

`memset` 归零是为了安全——后续 `vsnprintf` 拼接字符串时，如果缓冲区有残留垃圾数据，可能影响输出。

#### 第三步：决定同步还是异步

```cpp
if (max_queue_size >= 1) {
    async_ = true;
    queue_ = new BlockQueue<std::string>(max_queue_size);
    pthread_create(&tid_, nullptr, async_worker, this);
}
```

关键点：`BlockQueue<std::string>` 意味着队列里存的是**完整的一行日志字符串**（值拷贝），而不是指针或引用。

**为什么必须拷贝？** `write()` 的 `buf_` 是复用缓冲区，下次写就会覆盖。如果存指针，异步线程读到的就是被覆盖后的垃圾数据。

#### 第四步：生成文件名

```cpp
const char* p = std::strrchr(file_name, '/');
```

`strrchr` 从右往左找第一个 `/`。返回值：

- `"./logs/ServerLog"` → `p` 指向 `"/ServerLog"`
- `"ServerLog"` → `p == nullptr`（没有斜杠）

**情况 A：没有斜杠（纯文件名）**

```cpp
if (p == nullptr) {
    std::snprintf(full, 255, "%d_%02d_%02d_%s",
                  now->tm_year + 1900, now->tm_mon + 1, now->tm_mday, file_name);
}
```

结果：`"2026_07_09_ServerLog"` — 日期前缀直接拼在文件名前面。

**情况 B：有斜杠（带路径）**

```cpp
else {
    std::strncpy(name_, p + 1, 127);              // name_ = "ServerLog"
    std::strncpy(dir_,  file_name, p - file_name + 1);  // dir_  = "./logs/"
    std::snprintf(full, 255, "%s%d_%02d_%02d_%s",
                  dir_, now->tm_year + 1900, now->tm_mon + 1, now->tm_mday, name_);
}
```

结果：`"./logs/2026_07_09_ServerLog"` — 日期插在目录和文件名之间。

`p - file_name` 是指针减法，结果是从 `file_name` 开头到 `/` 位置的字符数（包含 `/` 本身，所以 `+1`）。

#### 第五步：打开文件

```cpp
today_ = now->tm_mday;
fp_ = std::fopen(full, "a");
return fp_ != nullptr;
```

- `today_` 存当前日期（1-31），每次 `write()` 时比较，变了就说明跨天了，触发切分
- `"a"` = append 模式：文件存在就追加，不存在就创建
- 返回 `fp_ != nullptr` 让调用方知道文件是否打开成功

---

### 3.2 析构 — ~Logger

```cpp
Logger::~Logger() {
    if (fp_) std::fclose(fp_);
    delete[] buf_;
    delete queue_;
}
```

标准资源清理。`fclose` 会自动 `fflush`，所以不需要显式刷新。

但异步线程没有在这里 join——进程退出时后台线程会被操作系统暴力终止，队列里没来得及写入的日志会丢失。原始项目也是这样处理的，学习理解即可。

---

### 3.3 异步线程

```cpp
void* Logger::async_worker(void* arg) {
    static_cast<Logger*>(arg)->async_loop();
    return nullptr;
}
```

`pthread_create` 要求线程函数签名是 `void* (*)(void*)`，而我们要调的是 Logger 的成员函数。C 风格的做法就是用 `static` 函数做跳板：参数里传 `this`，函数体内强转回 `Logger*`，然后调用真正的成员函数。

```cpp
void Logger::async_loop() {
    std::string line;
    while (queue_->pop(line)) {    // 阻塞等待
        mutex_.lock();
        std::fputs(line.c_str(), fp_);
        mutex_.unlock();
    }
}
```

无限循环：从队列里 pop 一行日志（队列空就阻塞睡觉），拿到后加锁、写文件、解锁。

**加锁的原因**：防止边界情况——`write()` 在写文件时刚好触发了日志切分（关旧文件开新文件），此时异步线程还在写旧文件。锁保证两者互斥。

---

### 3.4 write — 核心写日志（最复杂的方法）

#### 入口检查 + 获取时间

```cpp
void Logger::write(LogLevel level, const char* format, ...) {
    if (close_) return;  // 全局关闭日志开关

    struct timeval tv = {0, 0};
    gettimeofday(&tv, nullptr);
    time_t t = tv.tv_sec;
    struct tm* now = localtime(&t);
```

`gettimeofday` 提供微秒精度。`tv_sec` 是秒，`tv_usec` 是微秒（0-999999）。

#### 级别标签

```cpp
const char* tag = "[info]";
switch (level) {
    case LogLevel::DEBUG: tag = "[debug]"; break;
    case LogLevel::WARN:  tag = "[warn] "; break;   // 多一个空格
    case LogLevel::ERROR: tag = "[error]"; break;
    default: break;
}
```

`[warn] ` 后面**多一个空格**是为了对齐：

```
2026-07-09 14:30:05.123456 [debug] message
2026-07-09 14:30:05.123457 [info]  message
2026-07-09 14:30:05.123458 [warn]  message    ← 对齐了
2026-07-09 14:30:05.123459 [error] message
```

#### 加锁 + 行计数

```cpp
    mutex_.lock();
    ++line_count_;
```

为什么行计数要在锁里？`line_count_` 不是原子变量，多线程同时 `++` 产生数据竞争。就算 `write()` 不异步，当线程池里多个线程同时写日志时，也需要锁保护。

#### 日志切分

```cpp
    if (today_ != now->tm_mday || line_count_ % split_lines_ == 0) {
        std::fflush(fp_);
        std::fclose(fp_);
```

两个触发条件，满足任意一个就切分：

- `today_ != now->tm_mday`：日期变了（跨天）
- `line_count_ % split_lines_ == 0`：达到了 `split_lines` 的整数倍

先 `fflush` 确保旧文件数据不丢失，再 `fclose`。

**情况 A：跨天切分**

```cpp
        if (today_ != now->tm_mday) {
            today_ = now->tm_mday;
            line_count_ = 0;
            std::snprintf(new_file, 255, "%s%d_%02d_%02d_%s",
                          dir_, now->tm_year + 1900, now->tm_mon + 1, now->tm_mday, name_);
        }
```

重置 `today_` 和 `line_count_`，生成新日期文件名。效果：`"./logs/2026_07_10_ServerLog"`。

**情况 B：行数切分**

```cpp
        else {
            std::snprintf(new_file, 255, "%s%d_%02d_%02d_%s.%lld",
                          dir_, now->tm_year + 1900, now->tm_mon + 1, now->tm_mday,
                          name_, line_count_ / split_lines_);
        }
```

文件名末尾加序号。效果：`"./logs/2026_07_09_ServerLog.1"`、`"./logs/2026_07_09_ServerLog.2"` ...

```cpp
        fp_ = std::fopen(new_file, "a");
    }
```

这里有风险：如果 `fopen` 失败，`fp_` 变成 `nullptr`，后续 `fputs(buf_, fp_)` 会段错误。生产环境应该检查 `fp_`。

#### 格式化时间戳

```cpp
    int n = std::snprintf(buf_, 48, "%d-%02d-%02d %02d:%02d:%02d.%06ld %s ",
                          now->tm_year + 1900, now->tm_mon + 1, now->tm_mday,
                          now->tm_hour, now->tm_min, now->tm_sec, tv.tv_usec, tag);
```

产生的字符串：

```
2026-07-09 14:30:05.123456 [info] ▢
```

| 部分 | 格式 | 示例 |
|------|------|------|
| 日期 | `%d-%02d-%02d` | `2026-07-09` |
| 时间 | `%02d:%02d:%02d` | `14:30:05` |
| 微秒 | `.%06ld` | `.123456` |
| 级别 | `%s` + 空格 | `[info] ▢` |

返回值 `n` = 实际写入的字符数（不含 `\0`）。

#### 格式化用户消息

```cpp
    va_list args;
    va_start(args, format);
    int m = std::vsnprintf(buf_ + n, buf_size_ - n - 1, format, args);
    va_end(args);
```

C 语言可变参数的经典玩法：

- `va_start(args, format)` — 用最后一个具名参数 `format` 定位到可变参数的起始地址
- `va_end(args)` — 清理（某些平台上 `va_list` 是复杂结构，必须配对调用）

`vsnprintf` 的三个参数：

- `buf_ + n` — 写到 `buf_` 的第 `n` 个位置（紧接时间戳）
- `buf_size_ - n - 1` — 最多写这么多（`-1` 留给 `\0`）
- `format, args` — printf 风格的格式串 + 参数列表

#### 拼上行尾

```cpp
    buf_[n + m]     = '\n';
    buf_[n + m + 1] = '\0';
    int total = n + m + 1;
```

最终 `buf_` 的内容：

```
     n 个字符         m 个字符
┌──────────────┬──────────────┬────┬────┐
│ 2026-07-09.. │ user alice.. │ \n │ \0 │
└──────────────┴──────────────┴────┴────┘
                                   ↑    ↑
                               总长 total = n+m+1
```

#### 输出：异步推送 vs 同步写文件

```cpp
    if (async_ && !queue_->full()) {
        queue_->push(std::string(buf_, total));
    } else {
        std::fputs(buf_, fp_);
    }

    mutex_.unlock();
}
```

`std::string(buf_, total)` 是**深度拷贝**——用 `buf_` 的前 `total` 个字符构造一个新的 string。绝不能直接存 `buf_` 指针，因为下一次 `write()` 会覆盖 `buf_` 的内容。

三种走 `fputs` 分支的情况：

1. 同步模式（`async_ == false`）
2. 异步模式但队列满了 → 降级为同步写，**防止丢失日志**

这是一种优雅降级设计：宁可牺牲一点性能，也不丢弃日志。

---

### 3.5 flush — 强制刷盘

```cpp
void Logger::flush() {
    LockGuard guard(mutex_);
    std::fflush(fp_);
}
```

C 标准库的 `fputs` 写入的是**用户态缓冲区**，不是直接写到磁盘。`fflush` 强制把用户态缓冲区的数据推送到内核，保证崩溃或异常退出时日志不丢失。

需要拿锁是因为 `fp_` 可能在 `write()` 的切分逻辑中被关闭并替换为新文件——不加锁可能刚好 `fclose` 后 `fflush` 一个悬空指针。

---

### 3.6 便捷宏

```cpp
#define LOG_DEBUG(fmt, ...) Logger::instance()->write(LogLevel::DEBUG, fmt, ##__VA_ARGS__)
#define LOG_INFO(fmt, ...)  Logger::instance()->write(LogLevel::INFO,  fmt, ##__VA_ARGS__)
#define LOG_WARN(fmt, ...)  Logger::instance()->write(LogLevel::WARN,  fmt, ##__VA_ARGS__)
#define LOG_ERROR(fmt, ...) Logger::instance()->write(LogLevel::ERROR, fmt, ##__VA_ARGS__)
```

**为什么用宏而不是函数？** 因为需要保留扩展能力——比如未来加上 `__FILE__` 和 `__LINE__` 来定位调用位置。

`##__VA_ARGS__` 是 GCC 的扩展，处理 `LOG_INFO("hello")` 这种没有额外参数的情况，让 `fmt` 后面的空 `...` 不产生语法错误（不会多出一个逗号）。

---

## 四、异步模式数据流

```
业务线程 (write):
    format → queue_->push(string) → 完事，继续干活
                                       ↓
工作线程 (async_loop):                 (内存操作, 极快)
    while(queue_->pop(line)):
        fputs(line, fp_)               (磁盘操作, 慢但不在关键路径)
```

业务线程不需要等磁盘 I/O，日志格式化完往队列一扔就回去干活了。后台一个专门的线程负责把队列里的东西慢慢刷盘。这就是**生产者-消费者**模型在最经典的日志场景中的应用。

---

## 五、完整数据流

```
用户代码:
  LOG_INFO("user %s login", name)
      │
      ▼
  Logger::write(INFO, "user %s login", name)
      │
      ├─ gettimeofday() ─── 取时间 (微秒)
      ├─ switch(level) ──── 选标签 "[info]"
      │
      ├─ lock()
      │   ├─ ++line_count_
      │   ├─ 切分检查 (跨天? 行数够?)
      │   ├─ snprintf 拼时间戳到 buf_
      │   ├─ vsnprintf 拼消息到 buf_
      │   ├─ buf_ 末尾加 \n\0
      │   │
      │   ├─ 异步? ─YES & 队列未满─► queue_->push(拷贝)
      │   └─ 同步 或 队列满 ─────────► fputs(buf_, fp_)
      └─ unlock()

异步工作线程 (独立):
  async_loop():
      while (queue_->pop(line)):    ← 阻塞等数据
          lock() → fputs(line, fp_) → unlock()
```

---

## 六、测试覆盖

| 测试 | 覆盖内容 | 断言数 |
|------|----------|--------|
| `test_queue_push_pop` | 入队出队基本流程、空/满状态 | 8 |
| `test_queue_producer_consumer` | 生产者线程 1→1000 入队，消费者线程求和验证 | 1 |
| `test_queue_timeout` | 空队列超时 pop 返回 false，值不变 | 2 |
| `test_logger_sync_write` | 四种级别写入、文件存在、内容包含对应标签 | 7 |
| `test_logger_flush` | flush 不崩溃 | 1 |
| `test_logger_format` | 时间戳格式验证（`-`、空格、`:`） | 5 |

**27 项断言全部通过**。

---

## 遇到的问题

### 1. 测试中找不到日志文件

Logger 的 `init` 会自动给文件名加日期前缀（`2026_07_09__sync.log`），测试不知道最终文件名叫什么。

**解决方案**：写了一个 `find_actual_log()` 函数，扫描目录找到匹配后缀的文件，用正则或字符串匹配。

### 2. MinGW `fopen` 不支持中文路径

在 MSYS2 MinGW64 环境下，`fopen` 传入含中文的路径会失败。

**解决方案**：测试全部使用纯英文相对路径，如 `"./tests/_sync.log"`，避免路径中出现中文字符。

### 3. 日期前缀包含下划线导致文件名干扰

文件名示例 `2026_07_09__sync.log`，其中 `_sync.log` 的下划线和日期分隔符的下划线混在一起，看起来有点奇怪。

**解决方案**：如果传入的文件名本身以下划线开头，最终文件名会变成双下划线。实际使用时建议不以下划线开头命名。

### 4. `timed_wait` 需要绝对时间

`pthread_cond_timedwait` 的第二个参数是**绝对时间**，不是相对时间。最开始传了相对时间（当前时间 + 超时），结果表现得像立即超时。

**解决方案**：
```cpp
gettimeofday(&now, nullptr);          // 先拿当前时间
deadline.tv_sec  = now.tv_sec + timeout_ms / 1000;
deadline.tv_nsec = now.tv_usec * 1000 + (timeout_ms % 1000) * 1000000;
```

### 5. `mutable Mutex` — 为什么锁要用 mutable

看 `BlockQueue` 的成员：
```cpp
mutable Mutex mutex_;
```

`empty()`、`full()`、`size()` 这些 `const` 方法里也需要加锁（因为读取共享状态必须保证原子性），但锁操作本身修改了 mutex 的内部状态。`mutable` 关键字告诉编译器"即使在 `const` 方法里也可以修改这个成员"。

---

## 总结

模块 2 在模块 1 的锁和条件变量基础上，完成了一件重要的事情——**层次化复用**：

```
          Logger (日志系统)
              │
      ┌───────┴───────┐
      │               │
  BlockQueue      Mutex + Condition
      │               │
  Mutex + Condition  pthread
```

阻塞队列是通用数据结构，日志系统是下游应用。这种分层复用正是"从零构建"的魅力——每一行代码都知道为什么这样写，而不是调个开源库完事。

> 下一篇：[从零构建 Web 服务器（三）：线程池 — 半同步/半异步模式](/blog/tinywebserver-threadpool)

---

> 上一篇：[从零构建 Web 服务器（一）：线程同步四件套](/blog/tinywebserver-locker)
> 项目地址：[qinguoyi/TinyWebServer](https://github.com/qinguoyi/TinyWebServer)
> 编译环境：g++ 16.1.0 (MSYS2 MinGW64) + C++11
