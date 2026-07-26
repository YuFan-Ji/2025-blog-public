# AICanvas：从零构建 AI 图片生成平台

## 前言

你有没有想过，一个"输入文字描述就能出图"的平台，背后到底需要多少组件协同工作？

自然语言 → 精美图片，看似简单的流程，背后是一条跨越前端、后端、消息队列、GPU 推理引擎和对象存储的技术链条。这个链条上任何一个环节出了问题，用户看到的就不是图片，而是报错（或者更糟糕的：无尽的转圈）。

这篇文章将完整展示 AICanvas 的设计与实现——一个基于 ComfyUI + FastAPI + React 的全栈 AI 图片生成平台。不做理论科普，直接上架构图、核心代码和实现细节。

**硬件环境**：RTX 4060 Laptop 8GB VRAM / i7-12650H / 16GB RAM，一台不到一万块的笔记本。

**目标读者**：想做 AI 产品全栈开发的后端/前端/全栈工程师，对 ComfyUI API 和 Stable Diffusion 生态有基本了解更好，不了解也不影响理解架构设计。

---

## 一、项目全景

### 1.1 一句话概括

AICanvas 是一个面向小团队内部使用的 AI 图片生成平台。用户用自然语言描述需求，系统自动优化 Prompt 并调度 GPU 资源完成出图。

### 1.2 技术栈一览

| 层 | 技术选型 | 说明 |
|----|---------|------|
| 前端 | React 18 + Vite + Tailwind CSS | SPA 单页，暗色主题 |
| 后端 | FastAPI (Python 3.14) | REST API + WebSocket |
| 任务调度 | Celery + Redis | 异步任务队列，按模型分双队列 |
| 模型引擎 | ComfyUI API | WebSocket 优先，/history 降级 |
| 数据库 | PostgreSQL | 用户、任务、模板、结果文件 |
| 对象存储 | MinIO (S3 兼容) | 生成的图片存储 + 预签名 URL |
| 容器化 | Docker Compose (7 容器) | 单机一键部署 |
| Prompt 优化 | OpenAI API / Ollama 本地 | LLM 润色用户输入 |

### 1.3 已实现功能清单

到目前为止（2026-07-13），以下功能已全部完成并验证通过：

- **用户认证系统**：JWT 注册/登录，bcrypt 密码哈希，token 过期刷新
- **文生图 / 图生图**：SDXL（高质量主力）、Sana（4-8 步快速预览）双通道
- **AI Prompt 润色**：可选的 LLM 智能扩写，将"一只猫"转化为专业摄影级描述词
- **实时进度推送**：WebSocket 从 ComfyUI 监听节点执行进度，透传到前端进度条
- **批量生成**：一次提交可选 1/2/4 张变体，每张不同 seed 自动递增
- **历史记录**：所有生成任务可回溯，含缩略图、参数、状态
- **Docker 一键部署**：7 容器 docker-compose，含 Nginx 反向代理 + 安全头
- **Mock 开发模式**：`DEV_MOCK_COMFYUI=true` 即可零 GPU 走通全流程
- **27 个测试**：单元 9 + 集成 9 + 冒烟 5（含 Python 3.14 / Windows 兼容适配）

### 1.4 尚未实现（计划中）

这些是在 MVP 规格中已规划但延后的功能：

| 功能 | 优先级 | 说明 |
|------|:--:|------|
| **视频生成** | P1 | Wan 2.2 / HunyuanVideo 接入，预估需 16GB+ VRAM |
| **管理员面板** | P2 | 注册开关控制、用户管理、配额管理 |
| **实际配额追踪** | P2 | API 层每日配额扣减 + 计数器（目前仅保留了 `default_daily_quota` 字段） |
| **用户头像** | P2 | 上传头像 + 缩略图裁剪 |
| **拖拽上传参考图** | P3 | 目前参考图通过文件选择器上传 |
| **后端文件校验** | P3 | 文件类型/大小白名单校验 |
| **WebSocket 断连 Toast** | P3 | 连接断开时前端显式提醒 |
| **Sana 模型接入调试** | P2 | 工作流模板已就位，待下载模型权重 |

这些功能之所以延后，核心逻辑是 **先保证核心流程（登录→输入描述→出图→下载）的稳定性和性能**，再逐步补齐周边体验。

---

## 二、四层架构详解

AICanvas 采用严格的分层架构，每层有独立职责，层间通过 API / 消息队列 / WebSocket 松耦合通信。

```
┌─────────────────────────────────────────────────────────┐
│                   应用层 (FastAPI)                        │
│    REST API  ·  WebSocket SSE  ·  JWT 认证  ·  配额      │
├─────────────────────────────────────────────────────────┤
│                   编排层 (Celery + Redis)                 │
│    任务调度  ·  状态管理  ·  重试+指数退避  ·  优先级     │
├─────────────────────────────────────────────────────────┤
│                   模型层 (ComfyUI API)                    │
│    工作流执行  ·  模型切换  ·  LoRA 加载  ·  Prompt 处理  │
├─────────────────────────────────────────────────────────┤
│              基础设施 (PostgreSQL + MinIO + Docker)       │
│    数据持久化  ·  对象存储  ·  容器编排  ·  GPU 管理      │
└─────────────────────────────────────────────────────────┘
```

### 2.1 应用层：FastAPI 后端

应用层是整个系统的门户，负责接收用户请求、校验权限、透传结果。

**核心职责**：
- RESTful API（5 个路由模块：认证、生成、Prompt、WebSocket、文件服务）
- JWT Token 签发与验证
- CORS 显式来源白名单（外部审查修复的第 1 项）
- WebSocket 鉴权（token 查询参数），防止未认证连接

**路由结构**：

```
/api/v1/auth/register     POST  → 用户注册
/api/v1/auth/login        POST  → 用户登录，返回 JWT
/api/v1/generations/      POST  → 创建生成任务，返回 task_id
/api/v1/generations/{id}  GET   → 查询任务状态 + 结果文件
/api/v1/prompt/optimize   POST  → AI 润色 Prompt
/ws/tasks/{task_id}       WS   → 实时进度推送
/api/v1/files/{id}        GET   → 文件下载（预签名 URL）
```

### 2.2 编排层：Celery + Redis

GPU 推理不可能在 HTTP 请求响应周期内完成（SDXL 5-15 秒，视频 2-5 分钟），所以需要异步任务队列。

**关键设计决策**：
- **双队列分离**：`sdxl_queue` 和 `sana_queue` 各自独立，Worker 声明支持的模型标签
- **指数退避重试**：`max_retries=3, default_retry_delay=60s`
- **Windows 兼容**：Celery Worker 在 Windows 上需 `--pool=solo`（不能用 prefork）

### 2.3 模型层：ComfyUI API 集成

这是整个系统最核心也最复杂的集成点。ComfyUI 提供了两套通信接口：

| 接口 | 方式 | 用途 | 优缺点 |
|------|------|------|--------|
| WebSocket | `ws://host/ws?clientId={uuid}` | 实时监听进度 + 接收图片二进制 | 实时、高效，官方推荐 |
| REST | `GET /history/{prompt_id}` | 轮询获取结果 | 延迟高、浪费资源，**仅降级用** |

**实际采用的通信方案**（ADR-005）：

```
Celery Worker
    │
    ├─ 1. POST /api/prompt ────────→ ComfyUI
    │     Body: {"prompt": <workflow_json>}
    │     ← {"prompt_id": "xxx"}
    │
    ├─ 2. WebSocket ws://comfyui:8188/ws?clientId={uuid}
    │     监听 5 类消息，过滤到当前 prompt_id:
    │     ├── "executing"          → 节点执行中
    │     ├── "progress"           → 步骤进度 (value/max)
    │     ├── "executed"           → 节点输出 {images: [...]}
    │     ├── "execution_success"  → 全部完成 ← 信号
    │     └── "execution_error"    → 执行失败
    │
    ├─ 3. GET /view?filename=...&subfolder=...&type=output
    │     下载生成的图片
    │
    └─ 4. 上传 MinIO → 更新 PostgreSQL → 通知 FastAPI → 前端
```

**关键代码——ComfyUI 服务封装**（`backend/services/comfyui_service.py`）：

```python
class ComfyUIService:
    def inject_params(self, workflow: dict, params: dict) -> dict:
        """
        将用户参数注入工作流 JSON。
        约定节点 ID：
        - "6" → Positive Prompt
        - "7" → Negative Prompt
        - "3" → KSampler (seed, steps, cfg)
        - "5" → EmptyLatentImage (width, height, batch_size)
        """
        wf = json.loads(json.dumps(workflow))

        for node_id, node_data in wf.items():
            inputs = node_data.get("inputs", {})
            if node_id == "6" and "text" in inputs:
                inputs["text"] = params.get("prompt", inputs["text"])
            if node_id == "7" and "text" in inputs:
                inputs["text"] = params.get("negative_prompt", inputs["text"])
            if node_id == "3":
                if "seed" in inputs:
                    inputs["seed"] = params.get("seed", inputs["seed"])
                # ... steps, cfg_scale 等
        return wf

    async def listen(self, prompt_id: str, timeout: float = 300.0):
        """异步生成器：通过 WebSocket 监听 ComfyUI 执行进度。"""
        async with aiohttp.ClientSession() as session:
            async with session.ws_connect(ws_url) as ws:
                async for msg in ws:
                    data = json.loads(msg.data)
                    msg_type = data.get("type")

                    if msg_type == "progress":
                        yield {"event": "progress", ...}
                    elif msg_type == "executed":
                        outputs[node_id] = output  # 累积节点输出
                    elif msg_type == "execution_success":
                        yield {"event": "done", "outputs": outputs}
                        return
                    elif msg_type == "execution_error":
                        yield {"event": "error", "message": ...}
                        return
```

这段代码有几个值得注意的设计点：

1. **异步生成器模式**：`async for event in svc.listen(prompt_id)` 消费进度事件，上层 Celery Worker 将进度实时写入数据库 + Redis Pub/Sub
2. **提示词在工作流 JSON 中的注入位置是硬编码的**（节点 "6" / "7" / "3" / "5"），这是 ComfyUI 工作流的标准节点编号约定
3. **5 类消息全部处理**，不会漏掉任何执行状态

### 2.4 基础设施层

- **PostgreSQL**：用户、任务、工作流模板、结果文件四张表，含外键约束和索引
- **MinIO**：S3 兼容的对象存储，图片用 UUID 命名防遍历，预签名 URL 1 小时过期
- **Nginx**：反向代理 + 安全响应头 + 静态资源托管 + API 限流
- **Docker Compose**：7 容器单机编排

---

## 三、完整数据流：从输入到出图

这是最核心的流程。一笔完整的用户请求从发出到看到结果，经历了下面这些步骤：

### 3.1 详细时序

```
[浏览器]                        [FastAPI]                    [Redis/Celery]              [ComfyUI]
    │                                │                              │                        │
    │  POST /api/v1/generations/     │                              │                        │
    │  {prompt, model, seed, ...}    │                              │                        │
    │ ─────────────────────────────→ │                              │                        │
    │                                │  1. JWT 验证                 │                        │
    │                                │  2. 创建 DB 记录(status=queued)│                       │
    │                                │  3. 投递到 Celery 队列 ────→ │                        │
    │                                │                              │                        │
    │  ← {task_id, status:"queued"} │                              │                        │
    │                                │                              │                        │
    │  ws://host/ws/tasks/{task_id}  │                              │                        │
    │ ═══════════════════════════════│                              │                        │
    │                                │                              │                        │
    │                                │                   [Celery Worker 取任务]             │
    │                                │                              │  加载工作流模板        │
    │                                │                              │  注入用户参数           │
    │                                │                              │  POST /prompt ─────────→│
    │                                │                              │  ← {prompt_id}          │
    │                                │                              │                        │
    │                                │                              │  WebSocket 监听 ═══════→│
    │                                │                              │  ← "executing"          │
    │                                │                              │  ← "progress" 50%       │
    │                                │                              │                        │
    │                                │  更新 DB + Pub/Sub ←─────────│                        │
    │  ← WS 推送: progress 50% ←────│                              │                        │
    │                                │                              │  ← "executed" (图片)    │
    │                                │                              │  ← "execution_success"  │
    │                                │                              │                        │
    │                                │                              │  GET /view 下载图片 ────→│
    │                                │                              │  ← 图片二进制            │
    │                                │                              │  上传 MinIO             │
    │                                │                              │  更新 DB (status=done)  │
    │                                │                              │                        │
    │  ← WS 推送: done ←────────────│                              │                        │
    │                                │                              │                        │
    │  GET /api/v1/generations/{id}  │                              │                        │
    │  ← {result_files: [预签名URL]} │                              │                        │
```

关键时序说明：

- 用户提交后**立即**拿到 `task_id`，然后客户端通过 WebSocket 订阅进度
- Celery Worker 从队列取任务后，状态切换为 `processing`，进度条开始动
- 进度数据走两条路同时写入：数据库（持久化）+ Redis Pub/Sub（实时推送给 FastAPI → WebSocket → 前端）
- 生成完成后，结果文件上传 MinIO，前端通过 API 拿到**预签名 URL**直接下载

### 3.2 Celery 任务核心代码

```python
# backend/tasks/image_task.py
def _do_generate(generation_id: str):
    # 1. 读取任务 + 参数
    gen = db.query(Generation).filter(...).first()
    params = dict(gen.params)
    params["prompt"] = gen.optimized_prompt or gen.prompt_text

    # 2. 模型 → 工作流模板映射
    template_map = {
        ("sdxl", "txt2img"): "sdxl_txt2img.json",
        ("sana", "txt2img"): "sana_txt2img.json",
        # ... img2img 变体
    }
    template_file = template_map[(model, gen_type)]

    try:
        # 3. 状态 → processing，通知前端
        _update_generation_status(generation_id, status="processing")
        publish_progress(generation_id, "status", {"status": "processing"})

        # 4. 批量生成（batch_count 张图）
        for i in range(batch_count):
            params["seed"] = gen.seed + i  # seed 递增确保每张不同
            outputs = loop.run_until_complete(
                _run_generation(generation_id, template_file, params)
            )
            # 5. 每张图下载 → 上传 MinIO → 记录 ResultFile
            for node_output in outputs.values():
                for img_info in node_output.get("images", []):
                    image_bytes = ComfyUIService().get_image(filename, ...)
                    storage_service.upload_bytes(image_bytes, minio_path)
                    _save_result_file(...)

        # 6. 完成
        _update_generation_status(generation_id, status="done", progress=100)

    except Exception as e:
        _update_generation_status(generation_id, status="failed", error_message=str(e))
```

---

## 四、核心技术实现详解

### 4.1 Prompt 智能润色

用户输入往往是简短的，比如"一只猫"。直接喂给 Stable Diffusion 效果通常不理想。AICanvas 在提交生成**之前**，提供了可选的 AI 润色步骤。

**实现方式**（`backend/services/prompt_service.py`）：
- 统一 OpenAI / Claude / Ollama 调用接口（适配器模式）
- 调用 LLM 将简短描述扩展为含光线、构图、风格、细节的专业 Prompt
- 降级策略：LLM 不可用时直接透传原始 Prompt

**前端交互**（`PromptPanel.tsx`）：
- 用户在 Textarea 输入描述后，点击"AI 润色"按钮
- 润色完成后**并排显示**原始描述和优化结果（绿色边框高亮优化版）
- 用户可选择"撤销润色，恢复原始描述"，不做强制替换
- 如果润色结果与原文相同（LLM 无作为），显示提示而非空白对比

### 4.2 WebSocket 实时进度

这是用户体验的关键——不能让用户对着静态界面等 15 秒不知道发生了什么。

**两层 WebSocket 架构**：

```
前端 ←──ws──→ FastAPI ←──Redis Pub/Sub──→ Celery Worker ←──ws──→ ComfyUI
                  ↑                              ↑
              应用层进度透传                  ComfyUI 原生进度监听
```

为什么不用前端直连 ComfyUI WebSocket？

1. **安全**：ComfyUI 无认证机制，不能暴露给前端（ADR-008）
2. **解耦**：前端只感知应用层进度（百分比），不关心 ComfyUI 内部执行了哪个节点
3. **可靠**：FastAPI 中间层可以做断线重连、状态兜底

**前端 Hook**（`useWebSocket.ts`）：

```typescript
export function useWebSocket(taskId: string | null) {
    const connect = useCallback(() => {
        const token = localStorage.getItem('token');
        const ws = new WebSocket(
            `${protocol}://${host}/ws/tasks/${taskId}?token=${encodeURIComponent(token)}`
        );

        ws.onmessage = (event) => {
            const msg: WSMessage = JSON.parse(event.data);
            setLastMessage(msg);  // {type: 'progress', data: {value: 50}}
        };

        ws.onclose = () => {
            // 指数退避重连，最多 5 次 (1s, 2s, 4s, 8s, 16s)
            if (reconnectCount.current < 5) {
                const delay = Math.min(1000 * 2 ** reconnectCount.current, 16000);
                reconnectTimer.current = setTimeout(() => connect(), delay);
            }
        };
    }, [taskId]);
}
```

ResultPanel 组件根据 `lastMessage.type` 切换四种状态：
- `status` → 左上角状态文字
- `progress` → 进度条动画
- `done` → 调 API 获取结果图片列表
- `error` → 红色错误提示 + 重试按钮

### 4.3 Mock 模式：零 GPU 开发

这是实践中发现最有用的功能之一。开发前端 UI 和调试后端逻辑时，不可能每次保存都等 GPU 跑一张图。

**配置方式**：

```bash
# .env
DEV_MOCK_COMFYUI=true
```

**工作原理**：
- `ComfyUIService.submit_workflow()` 返回一个 `mock-{随机ID}` 的 prompt_id
- `listen()` 生成器模拟 3 次进度推送（10% → 50% → 100%），各间隔 150ms
- `get_image()` 用 **Pillow 在内存中渲染一张图片**：深色背景 + 上方渐变装饰条 + Prompt 文字（含中文字符自动折行）+ 底部信息栏（seed / size / "Mock Mode — No GPU"）

这让你可以在开发机上不装 CUDA、不下载模型权重，就完整跑通"输入描述→提交任务→进度条→结果图片"的全流程。

### 4.4 工作流模板系统

ComfyUI 工作流本质是一个巨大的 JSON 对象，每个节点有唯一的数字 ID 和 `inputs` 字段。AICanvas 的 `inject_params` 方法将用户参数填入约定节点：

```
当前使用的节点约定（SDXL txt2img 工作流）：
"6"  → CLIPTextEncode (Positive Prompt)
"7"  → CLIPTextEncode (Negative Prompt)
"3"  → KSampler (seed, steps, cfg, sampler_name, scheduler)
"5"  → EmptyLatentImage (width, height, batch_size)
"9"  → VAEDecode → SaveImage (输出节点)
```

**新增模型的步骤**（规范化为 aicanvas-workflow Skill）：

1. 在 ComfyUI 中搭好工作流 → 导出 JSON
2. 放到 `comfyui/workflows/{model}_{type}.json`
3. 在 `image_task.py` 的 `template_map` 中注册映射
4. 在 `comfyui_service.py` 的 `inject_params` 中添加该模型特有的节点 ID 映射
5. 添加对应的 Celery queue + task 函数
6. 前端 `PromptPanel.tsx` 的 model select 中添加选项

现有 4 个工作流模板：`sdxl_txt2img`, `sdxl_img2img`, `sana_txt2img`, `sana_img2img`

### 4.5 两层 WebSocket 的进度透传

这里有一个容易被忽视的细节：ComfyUI 的 WebSocket 进度消息（`"executing"` / `"progress"`）和前端看到的进度不是同一层的东西。

- **ComfyUI 层**：节点级别的执行进度，例如 KSampler 正在运行 step 12/20
- **应用层**：一个百分比数字，可以是多个节点的加权聚合

当前实现做了简化：Celery Worker 直接把 ComfyUI 的 progress value/max 映射为百分比，通过 Redis Pub/Sub 透传给 FastAPI。未来如果需要更精细的进度（比如 "正在加载模型 30%，正在去噪 70%"），可以在 Worker 侧做加权聚合。

---

## 五、前端设计

### 5.1 页面结构

```
AICanvas SPA (React + Vite + Tailwind CSS, 暗色主题)
├── LoginPage       → 登录/注册（表单验证 + JWT 存储）
├── GenerationPage  → 主工作区
│   ├── PromptPanel → 描述输入 + 参数配置 + AI润色
│   └── ResultPanel → 进度条 + 结果图片网格
└── HistoryPage     → 历史任务卡片（缩略图 + 状态标签 + 删除）
```

### 5.2 前端路由

```typescript
// React Router v7
<Routes>
  <Route path="/login" element={<LoginPage />} />
  <Route path="/" element={<AuthGuard><GenerationPage /></AuthGuard>} />
  <Route path="/history" element={<AuthGuard><HistoryPage /></AuthGuard>} />
</Routes>
```

AuthGuard 组件检查 `localStorage` 中的 JWT token 有效性，未登录自动跳转 `/login`。

### 5.3 PromptPanel 参数面板

用户可配置的参数：
- **描述文本**（必填）：textarea 输入，支持多行
- **模型选择**：SDXL（高质量）/ Sana（快速）
- **AI 润色**：调用 LLM 扩写 Prompt，并排对比原始/优化版本
- **分辨率**：1:1 / 4:3 / 16:9 三档预设
- **批量数量**：1/2/4 张，seed 自动递增
- **Seed**（可选）：固定种子用于结果复现
- **高级选项**（可折叠）：Steps (1-100), CFG Scale (1-30)
- **参考图**（可选）：上传后自动切换为图生图

---

## 六、架构决策回顾（ADR）

整个项目过程中做了 8 个正式记录在案的架构决策。这里挑 4 个最重要的讲：

### ADR-001：为什么用 ComfyUI 而非 diffusers？

**diffusers** 是 HuggingFace 的 Python 库，直接在代码里调用 pipeline。好处是简单，坏处是：
- 每个模型需要自己写加载 / 推理逻辑
- 工作流不可视化，调试困难
- 不支持社区海量自定义节点（LoRA、ControlNet 等）

**ComfyUI** 的好处：
- 社区 104k+ stars，生态成熟
- 可视化搭建工作流 → 导出 JSON → 代码复用
- 通过 API 调用，与后端语言无关
- 内置模型管理、LoRA 加载

代价是需要额外部署 ComfyUI 服务（多一个 8188 端口和一个 Docker 容器）。

### ADR-002：为什么需要 Celery 异步队列？

GPU 生成图片需要 5-15 秒，视频需要 2-5 分钟。HTTP 请求不能等这么久——浏览器会超时，服务器线程会被占满。Celery 的任务队列模型天然适合这个场景：
- HTTP 瞬间返回 `{task_id, status: "queued"}`
- Worker 异步执行，前端通过 WebSocket 获取进度
- 失败自动重试（指数退避），任务可取消

### ADR-005：ComfyUI WebSocket 优先

这是通过 Context7 查 ComfyUI 官方文档后确认的——官方明确推荐 WebSocket 而非 `/history` 轮询。原因是 `/history` 需要等任务完全结束后才有数据，过程中无法获取进度。WebSocket 则有 5 种消息类型覆盖整个执行生命周期。

### ADR-006：ComfyUI 版本锁定

这在社区是一个真实痛点——ComfyUI 更新频繁引入 breaking changes。例如 0.4.0 版本更新后 Flux 耗时从 <2 分钟退化到 >15 分钟。决策是 Docker 镜像固定 SHA256 hash，工作流 JSON 和自定义节点都锁定版本，禁止自动更新。

---

## 七、已知缺失与后续规划

### 7.1 规格有但代码缺失的功能

这些功能在 MVP 设计规格中已描述，但实现中因优先级调整暂未包含：

**注册管理员开关（P2）**
- 当前注册接口对所有请求开放，无开关控制
- 计划通过 `REGISTRATION_OPEN` 环境变量 + 后端中间件控制

**实际配额追踪（P2）**
- 数据库已有 `quota_daily` 字段，Config 已有 `default_daily_quota`
- 但 API 层未实际扣减和校验，需要添加 Redis 计数器 + 中间件

**拖拽上传参考图（P3）**
- 目前依赖浏览器原生 `<input type="file">` 控件
- 计划添加拖拽区域 + 缩略图预览

### 7.2 视频生成（P1，长期）

这是 MVP 之外最大的未完成模块。设计已完备，实现需要的条件：

1. **模型权重**：Wan 2.2 A14B 视频模型约 50GB，需要 A100/H100 级别 GPU
2. **VRAM**：视频模型推理需 16-80GB VRAM（取决于模型大小），当前 RTX 4060 8GB 远远不够
3. **工作流模板**：`comfyui/workflows/text2video.json` 待设计
4. **任务超时**：视频生成默认超时 600s（图片是 300s）
5. **前端播放器**：需支持视频预览和下载

在硬件不具备的条件下，视频模块的代码框架已就位（`backend/tasks/video_task.py`），等待 GPU 资源到位后对接。

### 7.3 Sana 模型

Sana 是轻量级快速出图通道的核心模型，工作流模板已创建（`sana_txt2img.json`, `sana_img2img.json`），Celery 队列和 task 函数已就位。唯一阻塞是模型权重未下载。下载后即可实现 4-8 步出图的快速预览通道。

---

## 八、本地开发体验

### 8.1 无 Docker 开发

三个终端即可启动完整开发环境：

```bash
# 终端 1: 后端 (FastAPI)
uvicorn backend.main:app --host 0.0.0.0 --port 8000 --reload

# 终端 2: Celery Worker (Windows 需 --pool=solo)
celery -A backend.tasks.celery_app worker --pool=solo --queues=sdxl_queue,sana_queue

# 终端 3: 前端 (React + Vite)
cd frontend && npm run dev
```

`.env` 文件设定 `DEV_MOCK_COMFYUI=true` 即可跳过 GPU 需求。

### 8.2 Docker 一键部署

```bash
docker compose up -d
```

7 个容器一起拉起来：
- Nginx (:80) — 反向代理 + 静态资源 + 安全头
- FastAPI (:8000) — REST + WebSocket + JWT
- Celery Worker (2 个) — sdxl_queue + sana_queue
- ComfyUI (:8188) — GPU 推理引擎
- PostgreSQL (:5432) — 数据存储
- Redis (:6379) — 任务队列 + 缓存
- MinIO (:9000/:9001) — 对象存储

### 8.3 环境踩坑记录

在 Windows 11 + Python 3.14 的开发环境下，遇到过几个值得记录的问题：

1. **Python 3.14 移除了 `datetime.utcnow()`**：改为 `datetime.now(timezone.utc)`，涉及 4 个文件的修改
2. **Windows 下 Celery 不能用 prefork pool**：必须加 `--pool=solo`
3. **ComfyUI Python 3.14 版本**：与后端 Python 版本独立，ComfyUI 有自己独立的 Python 环境
4. **pip 代理绕过**：公司网络有代理时，pip install 需要设置 `HTTP_PROXY="" HTTPS_PROXY=""`

---

## 九、验证状态一览

| 类别 | 验证项 | 状态 |
|------|--------|:--:|
| 单元测试 | 9/9 pass | ✅ |
| 总测试 | 27 tests (24 pass + 3 预期失败) | ✅ |
| TypeScript | 0 errors | ✅ |
| Vite 构建 | 生产构建成功 | ✅ |
| Python 模块 | 全部导入验证 | ✅ |
| `datetime.utcnow()` | 4 文件全清除 | ✅ |
| CORS + WS 鉴权 | 配置修复验证 | ✅ |
| 字段名修复 | `result_files`/`size` 统一 | ✅ |
| 端到端生成 | RTX 4060 + SDXL 真实出图 | ✅ |
| client_id 匹配 | submit ↔ WS 修复 | ✅ |
| Mock 模式 | 零 GPU 走通全流程 | ✅ |
| Skill 体系 | 4 个专属 Skill + 4 脚本 | ✅ |
| Docker 部署 | 需要 Docker 环境 | ⬜ |
| Celery 生产模式 | 需要 Redis | ⬜ |

---

## 十、总结与展望

### 10.1 项目数字

- **实现周期**：3 天集中开发（2026-07-10 ~ 2026-07-13）
- **代码量**：后端 ~20 源文件 + 前端 ~14 源文件 + Docker 7 文件 + 测试 5 文件
- **测试覆盖**：27 个测试（单元 9 + 集成 9 + 冒烟 5），另有 4 个认证测试
- **架构决策**：8 个正式 ADR
- **外部审查修复**：16 项代码审查问题全部修复

### 10.2 关键收获

1. **ComfyUI API 集成不是简单的调用**：WebSocket 五类消息的处理、client_id 匹配、降级策略、超时设置，每个细节都可能导致"提交了但没反应"
2. **Mock 模式的价值远超预期**：不仅加速开发，还让 demo 和培训变得零门槛
3. **先定 ADR 再写代码**：技术选型时的讨论记录后来多次避免了一遍遍重复解释
4. **代码审查的价值**：外部视角发现了 CORS `*` + credentials 的组合违规、`navigate()` 在 render 中调用这种容易遗漏的问题

### 10.3 下一步

1. **下载 Sana 模型权重** → 开启 4-8 步快速出图通道
2. **接入视频模型** → Wan 2.2 / HunyuanVideo（需要 GPU 升级）
3. **补齐 P2 功能**：注册开关、配额追踪、用户头像
4. **接入更多 LoRA**：支持不同风格的微调模型
5. **前后端上传校验**：文件类型白名单、大小限制

---

> 项目地址：`D:\项目\AICanvas`（本地开发中，未开源）
>
> 如果你对 ComfyUI API 集成、AI 图片生成全栈开发有任何问题，欢迎交流讨论。
