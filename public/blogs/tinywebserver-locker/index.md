## 前言

一直想深入理解 Web 服务器底层是怎么工作的——不是框架层面的"路由"和"中间件"，而是更底层的 socket、epoll、线程池、HTTP 协议解析。刚好 GitHub 上 [qinguoyi/TinyWebServer](https://github.com/qinguoyi/TinyWebServer) 是一个非常经典的 Linux C++ 教学项目，就用它来边学边写。

我的计划是：**不完全照着抄，而是理解每一行代码为什么这么写，用 C++11 现代风格重构，每个模块都写单元测试验证**。

整项目分为 9 个模块：

| 模块 | 技术点 | 状态 |
|------|--------|------|
| 1. 线程同步封装 | Semaphore / Mutex / LockGuard / Condition | ✅ 完成 |
| 2. 日志系统 | 单例模式 / 阻塞队列 / 异步写 | ✅ 完成 |
| 3. 线程池 | 生产者-消费者模型 | ⬜ 待实现 |
| 4. 定时器 | 升序链表 / SIGALRM | ⬜ 待实现 |
| 5. HTTP 解析 | 状态机 / GET & POST | ⬜ 待实现 |
| 6. 数据库连接池 | MySQL / RAII | ⬜ 待实现 |
| 7. I/O 多路复用 | epoll / LT & ET | ⬜ 待实现 |
| 8. Reactor & Proactor | 事件处理模式 | ⬜ 待实现 |
| 9. WebServer 总装 | 配置解析 / 事件循环 | ⬜ 待实现 |

这篇文章聊第一个模块——**线程同步封装**。

---

## 为什么线程同步是第一个模块

Web 服务器需要同时处理成千上万个连接。多线程是最直接的方案，但多线程操作共享数据时会出问题。所以，写服务器之前，先把"锁"搞对。

这就好比建房子先打好地基。信号量、互斥锁、条件变量 —— 这些是后续线程池、日志系统、连接池的基石。

---

## 一、Semaphore（信号量）

### 现实类比：停车场

```
Semaphore(3)  →  停车场有 3 个车位

wait()  →  一辆车进去，车位 -1。车位 = 0 时后面排队
post()  →  一辆车出来，车位 +1，放一辆排队的进去
```

### 内核数据结构

```
sem_t  sem_:
┌──────────────────┐
│ counter = 3      │  ← 剩余资源数
│ wait_queue = []  │  ← 等待线程链表
└──────────────────┘
```

### 逐方法拆解

**构造** — `sem_init(&sem_, 0, count)`，第二个参数 `0` 表示线程间共享，第三个参数是计数器初始值。

```cpp
Semaphore()             // 计数器=0，wait() 必阻塞
explicit Semaphore(3)   // 计数器=3，前 3 次 wait() 不阻塞
```

**wait() — P 操作**（Proberen，荷兰语"测试"）：

```cpp
bool wait() { return sem_wait(&sem_) == 0; }
```

内核行为：
```
if (counter > 0) {
    counter--;              // 有资源，拿走
    return 0;
} else {
    挂起当前线程 → wait_queue;  // 没资源，睡觉等
}
```

**post() — V 操作**（Verhogen，荷兰语"增加"）：

```cpp
bool post() { return sem_post(&sem_) == 0; }
```

内核行为：
```
counter++;
if (wait_queue 非空) 唤醒队首线程;
```

**不可拷贝** — 四个 `= delete`。如果允许拷贝，两个对象持有同一个 `sem_t`，析构时 double-destroy → 未定义行为。

```cpp
Semaphore(const Semaphore&) = delete;
Semaphore& operator=(const Semaphore&) = delete;
Semaphore(Semaphore&&) = delete;
Semaphore& operator=(Semaphore&&) = delete;
```

---

## 二、Mutex（互斥锁）

### 为什么需要它：竞态条件

```cpp
// 没有锁
int counter = 0;

线程A: read(0) → inc → write(1)
线程B: read(0) → inc → write(1)   // A 和 B 同时读到 0，都写回 1
                                   // 预期 2，实际 1
```

```
时间线:
    T1        T2        T3
A: read(0)  inc(1)   write(1)
B: read(0)           inc(1)    write(1)  ← 把 A 的结果覆盖了
```

### 实现

```cpp
Mutex()  { pthread_mutex_init(&mutex_, nullptr); }
lock()   { pthread_mutex_lock(&mutex_);   }
unlock() { pthread_mutex_unlock(&mutex_); }
~Mutex() { pthread_mutex_destroy(&mutex_); }

native_handle()  // 返回 pthread_mutex_t*，给 Condition 用
```

`lock()` 的内核行为：
```
if (锁未被持有) {
    标记为"被当前线程持有" → 立即返回;
} else {
    当前线程挂起 → 等待队列;
}
```

---

## 三、LockGuard（RAII 锁守卫）

### 解决的问题

```cpp
// 手动管理 —— 提前 return 或抛异常 = 死锁
void bad() {
    mutex.lock();
    if (error) return;       // 忘了 unlock！
    do_stuff();
    mutex.unlock();
}

// LockGuard —— 出作用域自动 unlock，异常安全
void good() {
    LockGuard g(mutex);
    if (error) return;       // g 析构 → 自动 unlock
    do_stuff();
}                            // g 析构 → 自动 unlock
```

### 原理：RAII

> **Resource Acquisition Is Initialization**
> 构造 = 获取资源（加锁），析构 = 释放资源（解锁）
> C++ 保证析构函数**无论什么情况**都会被调用

```cpp
LockGuard(Mutex& m) : mutex_(m) { mutex_.lock(); }   // 构造 → 加锁
~LockGuard()                     { mutex_.unlock(); } // 析构 → 解锁
```

这是参考项目里没有的，我新增的。原项目所有地方都要手动 `lock()/unlock()`，容易出错。

---

## 四、Condition（条件变量）

### 解决的问题

生产者-消费者通信：消费者不能在队列空时死循环轮询（浪费 CPU），需要一种"有数据了通知我"的机制。

### 核心机制：`wait()` 的三合一原子操作

```cpp
bool wait(pthread_mutex_t* mutex) {
    return pthread_cond_wait(&cond_, mutex) == 0;
}
```

`pthread_cond_wait` 做的事——三步**原子**完成：

```
① 解锁 mutex        → 让别的线程能进临界区
② 阻塞等待信号        → 睡觉，不占 CPU
③ 被唤醒后重新加锁    → 退出 wait 时锁已恢复
```

**为什么必须原子？** 如果分三步做，① 和 ② 之间信号可能已经发了：

```
unlock(mutex);          // 解锁后生产者立刻发信号
//    信号在这里发出！   // 信号丢失！
wait_for_signal();      // 消费者开始等，信号已过 → 永远卡住
```

### 为什么 while 不用 if

```cpp
// 正确
while (!ready) cond.wait(mutex);  // 被唤醒后重新检查条件

// 错误
if (!ready) cond.wait(mutex);     // 被唤醒后不检查，直接往下走
```

两个原因：
1. **虚假唤醒** — POSIX 允许 wait 无缘无故返回，while 兜底
2. **多线程竞争** — 醒过来时条件可能已被另一个线程消费了

---

## 四者关系图

```
        ┌────────临界区(mutex)────────┐
        │                             │
Semaphore  线程1  线程2  线程3         Condition
"限流"     ↓      ↓      ↓           "通知机制"
post()↑   [    共享数据    ]          wait() ← 消费者睡觉
wait()↓   ↓      ↓      ↓           notify() ← 生产者叫醒
        线程4 (排队等锁)              notify_all() ← 叫醒全部
        │                             │
        └─────────────────────────────┘
                ▲
           LockGuard
        ————自动 lock/unlock————
```

---

## C++ 风格改进

相比参考实现，我做了一些现代化改进：

| 改进点 | 原项目 | 我的实现 |
|--------|--------|----------|
| 禁止拷贝/移动 | 无 | `= delete` 四个函数，防止内核资源 double-free |
| explicit 构造 | 无 | `explicit` 禁止隐式类型转换 |
| 异常类型 | `std::exception` | `std::runtime_error`，提供错误信息 |
| RAII 守卫 | 无 | 新增 `LockGuard`，异常安全 |
| 命名风格 | C 风格 | 对齐 C++11 标准库：`native_handle`、`notify_one`、`timed_wait` |
| 构造失败 | 无错误处理 | throw 异常而非悄悄失败 |

---

## 测试结果

写了 8 个测试用例，14 项断言全部通过：

```
========== Locker 模块单元测试 ==========

--- Semaphore 基础 ---
  [PASS] wait() 在 post() 之前是阻塞的
  [PASS] post() 后 wait() 被唤醒，value == 42

--- Semaphore 初始计数器 ---
  [PASS] wait() #1 成功（计数器 3→2）
  [PASS] wait() #2 成功（计数器 2→1）
  [PASS] wait() #3 成功（计数器 1→0）
  [PASS] 第 4 次 wait() 阻塞（计数器为 0）
  [PASS] post() 后第 4 次 wait() 被唤醒

--- Mutex 互斥访问 ---
  [PASS] 双线程各加 10 万次，结果 = 200000（无竞态）

--- LockGuard RAII 自动解锁 ---
  [PASS] LockGuard 等效 mutex.lock/unlock，结果正确

--- Condition notify_one ---
  [PASS] notify_one 唤醒等待线程

--- Condition notify_all ---
  [PASS] notify_all 唤醒全部 3 个等待线程

--- Condition timed_wait 超时 ---
  [PASS] timed_wait 超时后返回 false（未被通知）

--- 构造函数异常安全 ---
  [PASS] Mutex 构造成功
  [PASS] Semaphore(5) 构造成功

========== 结果: 14 通过, 0 失败 ==========
```

---

## 遇到的问题

### 1. 为什么 `native_handle()` 要返回 `pthread_mutex_t*`

Condition 的 `wait()` 需要 `pthread_mutex_t*`，但我们的 Mutex 封装了它。一开始想直接让 Condition 持有 Mutex 引用，但这违背了"一个 Mutex 可以被多个条件变量 wait"的灵活性。最终暴露 `native_handle()` 方法，类似 C++11 `std::mutex::native_handle()` 的设计。

### 2. `timed_wait` 的时间计算

`pthread_cond_timedwait` 需要的是**绝对时间**，不是相对时间。需要先 `gettimeofday` 拿到当前时间，再加上超时。最开始搞错了，传了相对时间导致立即超时。

### 3. MinGW 环境适配

在 MSYS2 MinGW64 上用 g++ 16.1.0 编译，`sem_init` 和 `pthread_mutex_init` 都可以直接用，不需要额外配置。但后续模块遇到 `fopen` 不支持中文路径的问题，提前记一下。

---

## 总结

模块 1 虽然代码量不大（140 行），但每个类背后都有操作系统层面的设计考量：

- **Semaphore** 理解资源计数和线程调度
- **Mutex** 理解竞态条件和临界区
- **LockGuard** 理解 RAII 和异常安全
- **Condition** 理解生产者-消费者通信和原子操作

这些是后续所有模块的基石。

> 下一篇：[从零构建 Web 服务器（二）：日志系统 — 单例、阻塞队列与异步写](/blog/tinywebserver-logger)

---

> 项目地址：[qinguoyi/TinyWebServer](https://github.com/qinguoyi/TinyWebServer)
> 编译环境：g++ 16.1.0 (MSYS2 MinGW64) + C++11
