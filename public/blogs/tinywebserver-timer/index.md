## 前言

[模块 1](/blog/tinywebserver-locker)、[2](/blog/tinywebserver-logger)、[3](/blog/tinywebserver-threadpool) 构建了线程同步、日志、线程池三块基础设施。模块 4 解决一个务实的运维问题：**服务器上线后，如何自动清理不活跃的连接？**

新增 `include/timer.h`，一个**升序双向链表**定时器。

---

## 一、定时器解决什么问题

假设你的服务器上线了：

```
客户端 A ─── 连接成功 ─── 发送请求 ─── 收到响应 ─── 正常关闭
                                          ✅ 用时 0.1 秒

客户端 B ─── 连接成功 ─── ...没动静了...
                                          ❓ 占用资源，服务器不知道它是不是死了
```

客户端 B 可能：
- 用户把浏览器关了
- 网络断了
- 恶意程序故意建立连接但不发请求（SYN Flood 攻击）

**如果服务器不处理这种情况，连接数一直增长，文件描述符最终耗尽，新连接进不来，服务器挂掉。**

---

## 二、定时器怎么解决

每个新连接上来时，给它挂一个定时器，设置超时时间（比如 60 秒）。服务器定期检查（比如每 5 秒），到期的就关掉。

```
客户端连接 ─── 创建 TimerNode ─── 插入升序链表
            expire = now + 60s         │
            callback = 关闭连接         │
                                       │
        ┌──────────────────────────────┘
        │
        ▼
  ┌─────────────────────────────────────────┐
  │  SortTimerList (升序链表)                │
  │                                          │
  │  [conn_1 到期 14:30:10] ─→ [conn_2 到期 14:30:35] ─→ ...
  │       ↑ 最早到期                     ↑ 晚到期
  │
  │  tick() 每 5 秒调一次:
  │    cur = 14:30:12
  │    → conn_1 到期了！→ 回调：关闭 conn_1，释放资源 ✓
  │    → conn_2 还没到期（14:30:35 > 14:30:12），停止遍历
  └─────────────────────────────────────────┘
```

关键操作：如果连接上有新数据到达，**延长**它的定时器：

```
conn_1 收到新请求:
  原来的 expire = 14:30:10
  新的 expire   = 14:31:10 (现在时间 + 60s)

  adjust_timer(timer):
    把节点从链表旧位置摘下
    以新 expire 重新插入到后面
```

所以定时器对每个连接有三个操作：

| 场景 | 操作 | 效果 |
|------|------|------|
| 新连接建立 | `add_timer` | 插入链表 |
| 连接收到新数据 | `adjust_timer` | 往后延期 |
| 连接主动关闭 | `del_timer` | 从链表移除 |
| 定时触发 | `tick()` | 找到所有过期的，触发回调关闭连接 |

---

## 三、数据结构

```
head_ → [expire=100, cb=λ1] → [expire=200, cb=λ2] → [expire=350, cb=λ3] → tail_

tick() 在 cur=250 时:
  → 100 < 250 ✓ 触发 λ1 + delete
  → 200 < 250 ✓ 触发 λ2 + delete
  → 350 > 250 ✗ 停止（升序保证后面都不会过期）
```

**为什么用有序链表？** 过期时间天然升序排列，`tick()` 从头遍历，遇到第一个未过期的就可以停止——时间复杂度 O(k)，k = 过期节点数，不需要扫描全部 N 个节点。

**为什么不用堆？** 堆的 `adjust`（增大某个 key）是 O(log n) 但实现复杂。Web 服务器场景下连接数通常在千级别，链表的 O(n) 插入足够快，且 `adjust` 实现简单（从后一个节点开始搜）。

---

## 四、三个核心方法

### add_timer — 按 expire 升序插入

```cpp
void add_timer(TimerNode* node) {
    if (!head_) {
        // 空链表：这个节点同时是头尾
        head_ = tail_ = node;
        return;
    }
    if (node->expire < head_->expire) {
        // 比当前头更早到期：插到最前面当新头
        node->next = head_;
        head_->prev = node;
        head_ = node;
        return;
    }
    // 从头开始找第一个 expire > node->expire 的位置
    TimerNode* cur = head_;
    while (cur->next && cur->next->expire <= node->expire) {
        cur = cur->next;
    }
    // 插入到 cur 和 cur->next 之间
    node->next = cur->next;
    node->prev = cur;
    if (cur->next) cur->next->prev = node;
    else           tail_ = node;       // 插入到末尾
    cur->next = node;
}
```

三个分支：
1. **空链表** → 头尾都是它
2. **比头早** → 插到最前面，更新 `head_`
3. **其他** → 遍历找到正确位置，插入到中间或尾部

升序不变量保证：**从头到尾，`expire` 单调递增**。

### adjust_timer — 活跃连接延期

```cpp
void adjust_timer(TimerNode* node) {
    if (!node->next) return;   // 已在末尾，本身最晚，不需要动

    // 从链表摘下
    if (node == head_) head_ = node->next;
    if (node->prev)  node->prev->next = node->next;
    if (node->next)  node->next->prev = node->prev;
    node->prev = node->next = nullptr;

    // 从原下一个节点开始重新找插入位置
    // （因为 expire 只能变大，位置只会往后移）
    TimerNode* cur = node->next ? node->next : head_;
    while (cur->next && cur->next->expire <= node->expire) {
        cur = cur->next;
    }
    node->next = cur->next;
    node->prev = cur;
    if (cur->next) cur->next->prev = node;
    else           tail_ = node;
    cur->next = node;
}
```

关键优化：**从原位置的后一个节点开始搜索**，而不是从头开始。因为 `expire` 只能变大（延期），插入位置不可能比原来更靠前。

### tick — 批量清理

```cpp
void tick() {
    time_t cur = time(nullptr);
    while (head_ && head_->expire <= cur) {
        TimerNode* target = head_;
        head_ = head_->next;
        if (head_) head_->prev = nullptr;

        if (target->callback) target->callback();  // 触发回调（关闭连接）
        delete target;
    }
    if (!head_) tail_ = nullptr;  // 清空了
}
```

因为链表是升序的，从头开始遍历，遇到第一个未到期的就可以停下来——后面的到期时间都比它大。时间复杂度 O(k)，k = 过期节点数。

---

## 五、对比原始代码的改进

原始代码用 C 风格的函数指针 `void (*cb)(client_data*)` + `void*` 传参。我换成 `std::function<void()>` + lambda 捕获：

```cpp
// 原始：函数指针 + void* 传参
struct TimerNode {
    time_t expire;
    void (*cb)(client_data*);
    client_data* user_data;    // 要从外面传递
};

// 从零版：std::function + lambda 捕获
struct TimerNode {
    time_t expire;
    std::function<void()> callback;  // lambda 捕获了需要的上下文
};
```

**lambda 捕获的优势**：

```cpp
// 添加连接关闭定时器
timer_list.add_timer(new TimerNode{
    expire:  time(nullptr) + 60,
    callback: [conn_fd, epollfd]() {   // 闭包捕获需要的外部变量
        epoll_ctl(epollfd, EPOLL_CTL_DEL, conn_fd, nullptr);
        close(conn_fd);
    }
});
```

不需要额外定义 `client_data` 结构体，不需要传 `void*`，回调的上下文直接写在 lambda 捕获里。这就是 C++11 的正确打开方式。

其他改进：

| 改进点 | 原始 | 从零版 |
|--------|------|--------|
| 回调类型 | `void (*cb)(client_data*)` | `std::function<void()>` + lambda |
| 空指针 | `NULL` | `nullptr` |
| 字段初始化 | 不初始化 | 类内默认值 `= 0`、`= nullptr` |
| 析构 | 裸析构 | 遍历剩余节点 delete，不泄漏 |

---

## 六、怎么触发 tick

原始项目用 Unix 的 `alarm()` 函数：

```cpp
void Utils::timer_handler() {
    m_timer_lst.tick();     // 触发所有过期定时器
    alarm(m_TIMESLOT);      // 重新设置闹钟：5 秒后再发 SIGALRM 信号
}
```

`alarm(5)` = "5 秒后向本进程发 SIGALRM 信号"，信号触发 → 通知主循环 → 调 `timer_handler` → `tick()`。如此循环，每 5 秒清理一次过期连接。

**MinGW/Windows 没有 `alarm()`**，所以我们的从零版把它做成了纯数据结构。等模块 9 总装时，用 `epoll_wait` 的超时参数来替代：

```cpp
// epoll_wait 最后一个参数 = 超时毫秒数，没事件就超时返回
int n = epoll_wait(epollfd, events, MAX_EVENTS, 5000);  // 最多等 5 秒
// 超时返回后调 tick()
timer_list.tick();
```

效果一样——每 5 秒清理一次过期连接。并且这种方式不需要处理信号，比 `alarm` + `SIGALRM` 的方案更简洁。

---

## 七、全部基础组件回顾

```
模块 4: timer.h          ← 定时器（升序链表）
模块 3: thread_pool.h    ← 线程池（半同步/半异步）
模块 2: logger.h/.cpp    ← 日志系统（单例 + 异步）
        block_queue.h    ← 阻塞队列
模块 1: locker.h         ← 线程同步（Semaphore/Mutex/Condition）
```

四个模块全部完成，**基础组件已经齐备**。下一步进入模块 5——HTTP 解析，这是整个服务器最核心的业务层：用状态机解析 HTTP 请求报文。

> 下一篇：[从零构建 Web 服务器（五）：HTTP 解析器 — 状态机与分片处理](/blog/tinywebserver-http)

---

> 上一篇：[从零构建 Web 服务器（三）：线程池](/blog/tinywebserver-threadpool)
> 项目地址：[qinguoyi/TinyWebServer](https://github.com/qinguoyi/TinyWebServer)
> 编译环境：g++ 16.1.0 (MSYS2 MinGW64) + C++11
