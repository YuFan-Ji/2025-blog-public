## 前言

[模块 1](/blog/tinywebserver-locker) 搞定了锁和条件变量，[模块 2](/blog/tinywebserver-logger) 用它们搭了阻塞队列和日志系统。模块 3 要解决的是：**Web 服务器怎么同时处理成千上万个 HTTP 请求？**

答案就是线程池——预先创建一组工作线程，任务来了分配空闲线程执行，执行完线程不销毁、回去继续等下一个任务。避免了频繁创建/销毁线程的开销。

新增一个文件 `include/thread_pool.h`，基于模块 1 的 Semaphore + Mutex + LockGuard。

---

## 一、整体架构

```
主线程 (append)                     Worker 线程 xN (run)
     │                                    │
     ├─ lock                              │
     ├─ 队列满? → return false            │
     ├─ push_back(task)                   │
     ├─ unlock                            │
     ├─ sem_.post() ────────────►         ├─ sem_.wait() 醒来
     │                                    ├─ lock
     │                                    ├─ pop task
     │                                    ├─ unlock
     │                                    ├─ task() 执行
     │                                    └─ loop 回去继续等
     │
     └─ 继续干别的事
```

**半同步/半异步模式**：主线程（生产者）同步提交任务，工作线程（消费者）异步执行任务。中间通过信号量和任务队列解耦。

---

## 二、成员一览

```
ThreadPool
├── int num_threads_                  线程数
├── int max_requests_                 任务队列最大长度
├── vector<pthread_t> threads_        线程集合（RAII 管理）
├── list<function<void()>> workqueue_ 任务队列
├── Mutex mutex_                      保护队列
├── Semaphore sem_                    信号量（初始 0，计数 = 待处理任务数）
├── bool stop_                        关闭标志
│
├── append(task) → bool               提交任务
├── pending_count() → int             查询积压
└── ~ThreadPool()                     优雅关闭
```

---

## 三、头文件与依赖

```cpp
#include <list>         // 任务队列——频繁头删尾插，O(1)
#include <vector>       // 线程 ID 集合
#include <functional>   // std::function<void()> 类型擦除
#include <stdexcept>    // std::invalid_argument, std::runtime_error
#include <pthread.h>    // pthread_create, pthread_join
#include "locker.h"     // Semaphore, Mutex, LockGuard
```

| 头文件 | 为什么用它 |
|--------|-----------|
| `<list>` | 任务队列频繁在头部删除、尾部插入，`list` 的 O(1) 插入删除优于 `vector` 的 O(n) |
| `<vector>` | 存线程 ID，只增不改，`vector` 连续内存 cache 友好 |
| `<functional>` | `std::function<void()>` — 类型擦除，能装 lambda、函数指针、bind 表达式 |

**`std::function<void()>` 是 C++11 的类型擦除容器**：

```cpp
std::function<void()> task;
task = []() { std::cout << "lambda"; };           // lambda
task = std::bind(&MyClass::method, &obj);          // 成员函数绑对象
void my_func() { } task = my_func;                 // 普通函数指针
```

一个变量，三种写法都能装。这就是为什么线程池可以脱离 HTTP 类独立测试——泛型化设计。

---

## 四、类声明

```cpp
class ThreadPool {
public:
    ThreadPool(int num_threads, int max_requests = 10000);
    ~ThreadPool();

    ThreadPool(const ThreadPool&) = delete;
    ThreadPool& operator=(const ThreadPool&) = delete;
    ThreadPool(ThreadPool&&) = delete;
    ThreadPool& operator=(ThreadPool&&) = delete;

    bool append(std::function<void()> task);
    int  pending_count();

private:
    static void* worker(void* arg);
    void run();
    // ...
};
```

**拷贝和移动都 `= delete`**：内部的 `pthread_t`、`Mutex`、`Semaphore` 都是内核对象。拷贝后两个对象共享同一组线程和锁，析构时 double-free → 未定义行为。

---

## 五、构造函数 — 为什么 Semaphore 初始值 = 0

```cpp
ThreadPool(int num_threads, int max_requests = 10000)
    : num_threads_(num_threads)
    , max_requests_(max_requests)
    , stop_(false)
```

`sem_` 自动调用默认构造函数 `Semaphore()`，计数器设为 **0**。

```
初始值 0 的含义：

  工人 sem_.wait()   →   计数器 -1 = -1 < 0   →   工人阻塞睡觉
  任务进来 sem_.post()  →   计数器 +1 = 0       →   唤醒一个工人

  换一种说法：
  - 工人必须先阻塞等待
  - 只有任务 post 后才有一个工人被唤醒
  - 初始时没有任务，工人自然应该睡着
```

### 参数校验

```cpp
if (num_threads_ <= 0 || max_requests_ <= 0) {
    throw std::invalid_argument(
        "num_threads and max_requests must be > 0");
}
```

用 `std::invalid_argument` 而不是裸 `std::exception`。这样调用方可以 catch 具体类型，也能拿到错误消息。原始代码 `throw std::exception()` 没有消息，不利于排查。

### 创建线程

```cpp
threads_.reserve(num_threads_);
for (int i = 0; i < num_threads_; ++i) {
    pthread_t tid;
    if (pthread_create(&tid, nullptr, worker, this) != 0) {
        throw std::runtime_error("pthread_create failed");
    }
    threads_.push_back(tid);
}
```

逐行解释：

| 代码 | 含义 |
|------|------|
| `threads_.reserve(num_threads_)` | 预分配 vector 容量，避免 `push_back` 多次 realloc |
| `pthread_create(&tid, nullptr, worker, this)` | 创建线程，`tid` 存线程 ID，`static` 方法 `worker` 做跳板，`this` 作为参数传给 `worker` |
| `pthread_create` 返回非 0 | 创建失败，抛异常 |

> 注意：如果第 N 个线程创建失败，前面 N-1 个已创建的线程会泄漏——这是已知局限，生产环境需要回滚逻辑。

### 为什么 `worker` 是 `static`

`pthread_create` 要求线程函数签名是 `void* (*)(void*)`——一个接收 `void*`、返回 `void*` 的**自由函数**。普通的成员函数有一个隐式 `this` 指针，签名不匹配。

```cpp
static void* worker(void* arg) {
    static_cast<ThreadPool*>(arg)->run();
    return nullptr;
}
```

用 `static` 方法去掉 `this` 指针，然后通过 `arg` 参数把 `this` 传进去。这是 pthread 编程的经典模式：**static 做跳板，arg = this，内部强转后调用真正的成员函数**。

---

## 六、析构函数 — 优雅关闭

这是和原始代码最大的区别。原始代码用 `pthread_detach`，线程分离后无法 join，析构时直接 `delete[]` 线程数组。线程可能还在执行，访问已析构的对象 → 未定义行为。

我的实现是**三步优雅关闭**：

```cpp
~ThreadPool() {
    {
        LockGuard guard(mutex_);
        stop_ = true;
    }
    for (int i = 0; i < num_threads_; ++i) {
        sem_.post();
    }
    for (auto& tid : threads_) {
        pthread_join(tid, nullptr);
    }
}
```

### 第一步：设置停止标志

```cpp
{
    LockGuard guard(mutex_);
    stop_ = true;
}
```

内层大括号是**显式作用域**，让 `LockGuard` 在作用域结束时自动析构解锁。加锁是因为 worker 的 `run()` 会读 `stop_`，pthread mutex 的 lock/unlock 建立了 happens-before 关系，保证 worker 能看到最新的 `stop_` 值。

### 第二步：唤醒所有 worker

```cpp
for (int i = 0; i < num_threads_; ++i) {
    sem_.post();
}
```

每个 worker 都在 `sem_.wait()` 上阻塞着。对每个 worker 调一次 `post()`，总共 N 次，正好把 N 个阻塞的 worker 全部唤醒。

**为什么不用 `Condition::notify_all()`？** 因为我们用的是 `Semaphore` 而不是 `Condition`。Semaphore 没有 broadcast 方法，只能一次 post 唤醒一个。

### 第三步：等待所有线程退出

```cpp
for (auto& tid : threads_) {
    pthread_join(tid, nullptr);
}
```

`pthread_join` 阻塞等待指定线程退出。等 N 个 join 全部返回，说明所有 worker 都执行完了 `run()` 的 `return` 并退出。

**队列里的剩余任务怎么办？** 当 `stop_ = true` 但队列非空时，worker 不会立刻退出——它会先把剩余任务处理完，然后再次循环时发现 `stop_ && empty` 才退出。所以任务不会丢失。

---

## 七、append — 提交任务

```cpp
bool append(std::function<void()> task) {
    {
        LockGuard guard(mutex_);
        if (static_cast<int>(workqueue_.size()) >= max_requests_) {
            return false;
        }
        workqueue_.push_back(std::move(task));
    }  // ← 这里解锁
    sem_.post();
    return true;
}
```

### 内层作用域：加锁操作队列

```cpp
{
    LockGuard guard(mutex_);
    if (static_cast<int>(workqueue_.size()) >= max_requests_) {
        return false;
    }
    workqueue_.push_back(std::move(task));
}
```

- `std::move(task)` 把 `std::function` 的内部状态**转移**而不是拷贝。转移后原来的 `task` 变成空壳（nullptr 状态），不能再调用。这样做避免了 function 内部的堆分配拷贝。
- `static_cast<int>` 是因为 `list::size()` 返回 `size_t`（无符号），和 `int` 型 `max_requests_` 比较时编译器可能警告。显式转换消除警告。

### 关键设计：先解锁再发信号

```
好的顺序：                     坏的顺序：
  unlock                           sem_.post()
  sem_.post()                      unlock

好的效果：                       坏的效果（hurry up and wait）：
  消费者醒来 → 锁可用 → 直接拿锁    消费者醒来 → 锁还被生产者持有 → 又挂起等锁
  一次上下文切换                    两次上下文切换
```

```
时间线（好）:              时间线（坏）:
  生产者:  push             生产者:  push
  生产者:  unlock           生产者:  sem_.post()
  生产者:  sem_.post()      消费者:  被唤醒
  消费者:  wait醒来         消费者:  尝试 lock → 阻塞（生产者还持有锁）
  消费者:  lock → 成功      生产者:  unlock
  消费者:  pop              消费者:  lock → 成功
                            消费者:  pop
```

### 为什么用 Semaphore 而不是 Condition？

两种不同的同步模型，各有适用场景：

**Condition 模型（BlockQueue）**：
```cpp
// 消费者
while (empty) {
    cond_.wait(mutex_);  // wait 内部原子解锁+睡眠
}

// 生产者
cond_.notify_one();      // 通知一个等待者
```

**Semaphore 模型（ThreadPool）**：
```cpp
// 消费者
sem_.wait();   // 计数器 -1，为负则阻塞

// 生产者
sem_.post();   // 计数器 +1，唤醒等待者
```

ThreadPool 选 Semaphore 的原因是**简单直接**：信号量天然是一个"任务计数器"。每次 post 代表"有一个新任务"，每次 wait 代表"我要领一个任务"。信号量内部维护了精确的唤醒计数，不需要 while 循环检查条件。

---

## 八、run — worker 主循环

这是整个线程池最核心的方法，每一步都有原因：

```cpp
void ThreadPool::run() {
    while (true) {
        sem_.wait();           // 第1层：阻塞等待任务信号

        mutex_.lock();         // 第2层：拿锁检查
        if (stop_ && workqueue_.empty()) {
            mutex_.unlock();
            return;            // ← 唯一正常退出的出口
        }
        if (workqueue_.empty()) {
            mutex_.unlock();
            continue;          // ← 虚假唤醒，回去继续等
        }
        auto task = std::move(workqueue_.front());  // 第3层：取出任务
        workqueue_.pop_front();
        mutex_.unlock();       // ← 执行前解锁！

        task();                // 第4层：不加锁执行
    }
}
```

### 第一层：阻塞等待

```cpp
sem_.wait();
```

计数器初始为 0。第一个 `wait` 把计数器减到 -1，线程阻塞。直到 `append` 调了 `post`，计数器 +1 = 0，一个 worker 的 `wait` 返回。

### 第二层：检查退出条件和虚假唤醒

```cpp
mutex_.lock();
if (stop_ && workqueue_.empty()) {
    mutex_.unlock();
    return;          // 优雅关闭：没任务了才退
}
if (workqueue_.empty()) {
    mutex_.unlock();
    continue;        // 虚假唤醒：回去 sem_.wait()
}
```

两个条件必须同时满足才退出：

| `stop_` | `workqueue_.empty()` | 行为 |
|---------|---------------------|------|
| `true` | `true` | 退出 ✅ |
| `true` | `false` | 还有任务没处理，继续干活 |
| `false` | `true` | 可能是虚假唤醒，回去继续等 |
| `false` | `false` | 正常拿任务执行 |

`sem_wait` 理论上也可能被信号中断（`EINTR`），虽然比 `pthread_cond_wait` 的虚假唤醒罕见得多。有了这个检查，不管什么原因导致的虚假唤醒都能安全处理。

### 第三层：取出任务

```cpp
auto task = std::move(workqueue_.front());
workqueue_.pop_front();
mutex_.unlock();
```

`std::move` 把 `std::function` 从 list 节点转移出来，避免拷贝。`function` 内部可能有堆分配（lambda 捕获大对象时），move 比 copy 高效。

`pop_front()` 只删节点，不调析构（内容已被 move 走，变成一个空壳）。

### 第四层：不加锁执行 — 锁粒度设计

```cpp
task();   // 可能执行很久（网络I/O、磁盘I/O）
```

```
好的设计:
  [lock] 取任务 [unlock] ...长时间执行... [lock] 取下一个 [unlock]
   ↑                                    ↑
   worker1 拿锁1ms                   worker1 执行500ms（worker2 可以同时拿锁）

坏的设计:
  [lock] 取任务 ...长时间执行... 取下一个 [unlock]
   ↑
   整个执行期间，所有其他 worker + 生产者全部阻塞 = 多线程退化成了单线程
```

**锁的粒度**是并发编程的核心概念：锁只保护共享数据的操作（队列的 push/pop），不保护业务逻辑（任务执行）。

---

## 九、pending_count — 查询积压

```cpp
int pending_count() {
    LockGuard guard(mutex_);
    return static_cast<int>(workqueue_.size());
}
```

只是读取队列长度，但必须在锁内读取——`std::list::size()` 不是原子操作，其他线程可能同时在 push/pop。

---

## 十、完整交互时序图

```
 主线程                    Worker 1              Worker 2
    │                         │                     │
    │                         │ sem_.wait() 阻塞     │ sem_.wait() 阻塞
    │                         │                     │
    ├─ append(task_a) ────────┼─ sem_.wait() 返回   │
    │    lock                  │  lock               │
    │    push task_a           │  pop task_a         │
    │    unlock                │  unlock             │
    │    sem_.post() ─────────►│  execute task_a     │
    │                         │                     │
    ├─ append(task_b) ────────┼─────────────────────┼─ sem_.wait() 返回
    │    lock                  │  仍在执行 task_a    │  lock
    │    push task_b           │                     │  pop task_b
    │    unlock                │                     │  unlock
    │    sem_.post() ──────────┼─────────────────────►│  execute task_b
    │                         │                     │
    ├─ append(task_c) ────────┼─ task_a 完成         │
    │                         │  sem_.wait() 立即返回│  仍在执行 task_b
    │                         │  lock pop task_c     │
    │                         │  execute task_c      │
    │                         │                     │
    ├─ ~ThreadPool()          │                     │
    │    stop_=true           │                     │
    │    post ×2              │                     │
    │                         ├─ task_c 完成         ├─ task_b 完成
    │                         │  wait 返回           │  wait 返回
    │                         │  stop_ && 空 → return│  stop_ && 空 → return
    │    join → ✓             │                     │
    │    join → ✓             │                     │
    │                         │                     │
    └── 析构完成
```

---

## 十一、对比原始代码的改进

| 改进点 | 原始代码 | 我的实现 |
|--------|---------|----------|
| 模板绑定 | `template<T>` 绑定 HTTP 类 | `std::function<void()>` 泛型 |
| 线程管理 | `pthread_t*` 手动管理 | `std::vector<pthread_t>` RAII |
| 退出方式 | `detach` 暴力终止 | `stop + post + join` 优雅关闭 |
| 锁管理 | 手动 `lock/unlock` | `LockGuard` 异常安全 |
| 异常类型 | `throw std::exception()` 无消息 | `std::invalid_argument` 带消息 |
| 锁粒度 | 执行在锁内 | **先解锁再执行任务** |

---

## 十二、模块串联

模块 1/2/3 全部完成，基础组件已经齐备：

```
模块 3: ThreadPool ────── 泛型线程池
         │
    ┌────┴────┐
    │         │
  Semaphore  Mutex + LockGuard
  (信号量)   (来自模块 1)

模块 2: Logger ────────── 日志系统
         │
    BlockQueue ── Mutex + Condition (来自模块 1)

模块 1: locker.h ─────── 线程同步四件套
```

下一步是**模块 4：定时器**，用来处理客户端连接的超时管理。

> 下一篇：[从零构建 Web 服务器（四）：定时器 — 升序链表与超时管理](/blog/tinywebserver-timer)

---

> 上一篇：[从零构建 Web 服务器（二）：日志系统](/blog/tinywebserver-logger)
> 项目地址：[qinguoyi/TinyWebServer](https://github.com/qinguoyi/TinyWebServer)
> 编译环境：g++ 16.1.0 (MSYS2 MinGW64) + C++11
