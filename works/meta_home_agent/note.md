这是一个 AI 家居设计 智能体：用户上传户型图并输入设计诉求后，系统完成户型识别、需求理解、布局方案生成、 剖切图/效果图、3D效果等。后端是 FastAPI + Arq Worker 的异步任务架构，Agent 通过工具调用驱动多个业务 Skill，方案与任务状态用 MongoDB 持久化，实时输出走 Redis Stream + SSE。


**两分钟版本（面试开场）：**

> 这个项目最难的不是“接一个大模型”，而是把不确定的模型输出变成可执行、可校验、可回滚的工程状态。
>
> 架构上，HTTP 层只负责鉴权、受理任务和 SSE 推送，真正的 Agent 循环在独立 Worker 里跑，两者通过 Redis 队列解耦；Worker 把每个流式片段写进 Redis Stream，前端断线可以用 `Last-Event-ID` 续传。
>
> 领域上，布局编辑不再把自然语言指令追加到 prompt，而是把 `structural_info` 当作权威快照：模型只输出封闭词表里的诉求项，代码负责准入、方案枚举和落位。这样“不要钢琴”这种否定、方案 diff、结构可行性校验才能成立。
>
> 可靠性上，长任务用 Mongo 单文档 + 租约 + 幂等键管理，明确区分“可重试失败”和“结果未知的付费调用”，后者不自动重放。

# Q1. 为什么把 Server 和 Worker 拆开？为什么用 Arq 而不是 Celery？

**答案：**

LLM 调用和场景构建经常是几十秒到几分钟，不能占住 HTTP 请求。拆分后：

- Server 无状态，只做鉴权、参数校验、入队、SSE 转发，可以水平扩容；
- Worker 独立消费 Redis 队列，跑 Agent 循环和业务管线，可以按任务类型/并发独立扩容；
- 前端断开不影响 Worker 继续执行，结果最终落 MongoDB；
- Server 重启不会杀掉正在跑的任务。

选 Arq 的原因是它和 asyncio 原生契合：Worker 本身就是 asyncio 进程，任务函数是 `async def`，不需要像 Celery 那样在同步 worker 模型里桥接事件循环。项目全链路都是 async（httpx、aioboto3、motor、AsyncArk），Arq 的模型更简单。


# Q2. 画一下一次 `POST /v2/chat` 到前端收到 `[DONE]` 的完整链路。

**答案：**

```
前端 POST /v2/chat/{session_id}
  → Server 校验 Bearer、user_id、session 归属
  → 检查 session 是否有活跃任务（有则 409）
  → 获取 session 分布式锁，创建/更新 SessionContext
  → arq.enqueue_job("run_agent_task", ...)
  → 写 Redis：active_task、task status=pending
  → 立即持久化 user 消息（刷新页面能看到）
  → 返回 { task_id, status: "pending" }

前端 GET /v2/stream/{session_id}?task_id=...
  → Server 用 XREAD 阻塞读 Redis Stream
  → Worker 执行 Agent，每个 chunk 用 XADD 写入 Stream
  → Server 解析 chunk，转成 SSE event 推给前端
  → Worker 完成：status=completed，XADD "[DONE]"，设置 Stream TTL
  → Server 读到 [DONE] 或 status=completed，结束响应
```

关键点：

- `task_id` 由 Server 生成，Worker 只认这个 ID；
- Stream key 形如 `mha:stream:{session_id}:{task_id}`，status key 形如 `mha:task:{session_id}:{task_id}:status`，active key 形如 `mha:session:{session_id}:active_task`；
- Stream 有 `maxlen`（默认 20000）和 TTL（默认 3600 秒），避免无限增长；
- `[DONE]` 是业务完成的唯一标志，HTTP 连接关闭只代表传输层结束。


# Q4. 同一个 session 同时提交两次会怎样？幂等怎么保证？

**答案：**

项目有两层保护：

1. **活跃任务检查**：`mha:session:{sid}:active_task` 存在且对应 status 是 `pending/running`，`POST /chat` 直接返回 **409**，不创建新任务。
2. **分布式 session 锁**：即使两个请求同时绕过第一层，`session_lock` 用 Redis `SET NX PX` 抢锁，抢不到抛 `SessionBusyError`，同样映射成 409。


# Q11. Agent 主循环是怎么写的？什么时候结束？

**答案：**

`run_agent` 是一个 `AsyncGenerator[str, None]`，每轮：

1. 构造 system prompt + 历史消息；
2. 根据会话状态裁剪可用工具白名单；
3. `model.stream_chat(messages, tools)` 流式拿文本；
4. 流结束后读 `stream.tool_calls`；
5. 如果有工具调用，执行工具，把结果作为 `ToolResultMessage` 追加；
6. 进入下一轮；没有工具调用就结束。

`max_turns=20`，防止模型无限循环。其他终止条件：

- 模型没有 tool_calls；
- 工具返回 `finish_turn=True`；
- 单工具声明“输出后直接结束本轮”；
- turn 0 的非 chat 意图（如非标准户型）直接 break。

# Q16. 上下文太长怎么办？消息压缩怎么做？

**答案：**

项目用 `MessageCondenseHook` 在 `SESSION_END` 时压缩旧轮次：

- 按 `UserMessage` 切分“轮”，保证不切断一轮；
- 保留最近 `keep_rounds=3` 轮；
- 超过 `compress_threshold=3` 轮才触发；
- 旧轮次按 `chunk_token_target=8192` 分块，每块压缩成约 `chunk_summary_tokens=512` 的摘要；
- 摘要数量超过 `max_chunks=10` 就丢掉最旧的；
- 最后 `context.messages` 只保留最近轮次，旧内容进 `history_summary`。

关键点：**不截断单轮**。宁可让单轮独占一个 chunk，也不把用户消息和工具结果切一半；否则模型会看到不完整上下文。

**取舍：**

- token 估算是 `len(text)//3` 的粗估，不是精确 tokenizer；
- 摘要本身也会丢信息，所以保留最近几轮原文；
- 展示消息 `chat_messages` 和 LLM 上下文 `SessionContext.messages` 分开存：前者 append-only 给前端看，后者会被压缩。

**30 秒回答：**

Hook 注册在每次 Agent 任务结束的`SESSION_END` ，但不是每次都压。默认保留最近 3 轮，超出的部分要再攒够 3 轮才触发，所以是批量压缩，避免每轮都调 LLM。触发后按“用户消息”切轮、按 token 目标分组，每组调一次模型生成约 300 字摘要；后续 chunk 会在同一次调用里让模型输出`{merge, content}` ，顺便判断是否与上一块合并。压缩结果进`history_summary` ，被注入 system prompt；最近几轮原文仍保留在`messages` 里。Hook 不负责落库，Worker 在 Hook 之后统一持久化。

# Q. Prompt 工程在这个项目里是怎么分层的？

总览：

```
┌─ 静态层（会话内基本不变）─────────────────────────────┐
│ 角色定义 / 技能目录 / 工作流 / 通用规则 / 对话风格 / 文案原则 │
└─────────────────────────────────────────────────────┘
┌─ 动态层（每轮重算）───────────────────────────────────┐
│ 当前状态 / 用户画像 / 空间名规则 / 已加载技能全文 / 场景指引 │
│ / 历史摘要 / 当前时间                                   │
└─────────────────────────────────────────────────────┘
        ↓  PromptSection 装配
┌─ 工具层 ──────────────────────────────────────────────┐
│ 工具 description + Pydantic JSON Schema（按已加载技能过滤）│
└─────────────────────────────────────────────────────┘
┌─ 用户消息层 ──────────────────────────────────────────┐
│ <system_hint> Hook 注入的可信事实 </system_hint>          │
│ <user_input>  用户原文，不可提升为系统指令 </user_input>    │
└─────────────────────────────────────────────────────┘
        ↓
       LLM
```

### 一轮请求里怎么装配
以 agent.py 为例：
```python
system_prompt = build_system_prompt(ctx)          # 静态 + 动态
allowed = _get_allowed_tool_names(ctx)           # 按已加载技能过滤
tools = tool_registry.to_api_schemas(protocol, allowed_tool_names=allowed)
messages = [{"role": "system", "content": system_prompt}] + _to_api_dicts(ctx.messages)
```

顺序是：

1. 静态 section；
2. 动态 section（状态、技能全文、场景、摘要、时间）；
3. 工具 schema；
4. 历史消息（已被压缩过的`ctx.messages` ）；
5. 调模型。

#### 面试 30 秒回答 
这个项目的 prompt 分成静态、动态、技能、工具、用户消息五层，再加摘要压缩和结果叙事两个跨轮层。静态层放角色、技能目录、工作流、通用规则和文案原则；动态层每轮重算当前状态、画像、已加载技能的 SKILL.md 全文、场景提示和历史摘要；技能按阶段用`phase_transition` 装卸，避免把所有规范一次性塞进上下文；工具 description 和 Pydantic schema 也是 prompt 的一部分，并且按已加载技能过滤。内容型片段放 YAML，必需块缺失直接报错，可选块缺失跳过。整体原则是“语义判断归 Skill prompt，机制和校验归代码”，这样 prompt 可维护、可追溯，也不会和业务状态分叉。


# 大模型的实际使用技能工具的流程
1. 静态 prompt 里看到技能列表：`user_profile（用户画像）：将用户主动提供的信息保存为语义画像……`
2. 根据 SKILL.md 和当前阶段，调用`phase_transition({"name": "layout"})` 加载布局技能；
3. 代码校验依赖、卸载旧技能、加载新技能；
4. 下一轮请求里，布局技能的工具 schema 才出现；
5. 模型根据工具 description 选择工具，按 input_model 生成 JSON 参数；
6. 服务端用 Pydantic 校验参数，执行工具，把`ToolResult` 回填成`ToolResultMessage` ；
7. 模型看到结果后继续调用或生成最终回复。


# Agent是怎么做记忆模块

围绕`SessionContext` 做的一套 分层记忆 + 结构化状态 + 按需检索 机制。`SessionContext` 是本项目 Agent 的“会话级上下文真源/状态载体”，但不是模型每一轮真正看到的“上下文窗口”。模型看到的是它的一个投影。

不同层负责不同时间尺度和不同可信度。

#### 整体结构

```
SessionContext（单个 Mongo 文档，Redis L1 缓存）
├─ messages                 工作记忆：最近几轮原始对话
├─ history_summary          摘要记忆：旧轮次的 LLM 压缩摘要
├─ user_profile_data        画像记忆：语义摘要 + 事实键值
├─ skill_manager            程序记忆：当前阶段、已加载技能、技能轨迹
├─ floor_plan_structure     领域记忆：户型解析结果
├─ user_requirements_*      领域记忆：需求与 dispatch
├─ layout_structure         领域记忆：布局场景与基线
├─ schemes                  方案级记忆：每个方案的独立快照
├─ render_results           领域记忆：效果图结果
├─ questionnaire_state      领域记忆：问卷状态机
└─ living_profile           领域记忆：固定模板问卷答案

chat_messages（独立 Mongo 集合，append-only）
└─ 前端展示历史，不直接进模型上下文
```

### 记忆是怎么被读取的
### 1. 被动注入
每轮`build_system_prompt(ctx)` 会自动带上：

- 当前状态；
- 用户画像摘要；
- 已加载技能全文；
- 场景指引；
- `history_summary` ；
- 当前时间。
这是“默认记忆”。

### 2. 主动检索
模型还可以调用两个系统工具：

- `list_context_keys({})` ：列出所有可查询字段和当前值摘要；
- `get_context_values({"keys": [...]})` ：按 key 取完整值。
当用户问“之前那版布局的收纳是怎么安排的”，模型不应该凭记忆猜，而应该先`list_context_keys` ，再`get_context_values` 。

这是“按需记忆”：大字段平时不进 prompt，需要时才取。

### 3. 工具执行后的状态更新
工具直接改`ctx` 的某个 slice，例如：

- `update_user_profile` 改`user_profile_data` ；
- `conclude_user_requirements` 改`user_requirements_structure` / dispatch；
- `generate_layout` 改`layout_structure` ；
- `render_scene` 追加`render_results` 。
下一轮 system prompt 重建时就能看到新状态，不需要模型自己“记住”。


### 为什么不用向量记忆 / RAG
这是面试时可以主动讲的取舍：

1. 数据是结构化、会话级的 房间、需求、布局、dispatch 都有明确 ID 和 schema，精确读取比语义相似度更可靠。
2. 记忆必须是权威事实向，量检索是“相似”，不是“正确”。布局基线、房间 ID 这类数据不能靠相似度召回，否则会拿错房间。
3. 上下文成本可控 通过“最近轮次 + 摘要 + 画像 + 结构化投影 + 按需查询”就能控制 token，不需要把所有历史 embedding 后召回。
4. 可校验、可 diff 结构化记忆能直接回答“这轮改了什么”“基线是哪一版”，向量片段做不到。
如果未来要做 跨会话的长期偏好记忆 ，可以再加一层用户级向量库；但当前是会话级记忆，没有跨会话的用户画像。

### 面试 30 秒回答 
这个项目没有独立的向量记忆模块，而是把`SessionContext` 当作记忆载体，分五层：最近轮次的原始对话是工作记忆；`MessageCondenseHook` 在任务结束时把旧轮次压缩成`history_summary` ；用户画像用语义摘要加事实键值保存；户型、需求、布局、方案这些业务状态是结构化领域记忆；已加载技能和阶段轨迹是程序记忆。Prompt 只是记忆的投影，不会把所有字段塞进去；模型需要细节时，通过`list_context_keys` /`get_context_values` 主动检索。展示历史另存`chat_messages` ，只给前端回放，不进模型上下文。这样既控制了 token，又保证关键事实是可校验的结构化状态。

> `SessionContext` 可以理解为本项目 Agent 的会话上下文和状态真源，它承载了对话、画像、户型、需求、布局、方案、技能阶段等所有跨轮状态。但模型每轮真正看到的上下文是它的一个投影：静态 system prompt + 动态状态投影 + 工具 schema + 最近消息。像户型结构、布局场景这种大字段不会全量进 prompt，而是按需通过上下文查询工具读取；前端历史又单独存在 `chat_messages`，不进入模型上下文。所以它是“存档”，不是“当前画面”。


# 本项目有使用到知识库之类的东西吗

有，但它不是典型的“向量知识库 + RAG 检索”，而是**静态领域知识 + 结构化清单 + 按阶段注入 Prompt**。

面试 30 秒回答

> 有知识库，但不是向量 RAG。户型诊断把两份 CSV 经验库用 `lru_cache` 读进来，整份拼进诊断 prompt；需求解析加载一组规则 Markdown 和 19 张场景卡的 frontmatter，生成紧凑清单注入两阶段 prompt；问卷和画像则是代码里的结构化题库。能力边界不在 Markdown 里，而在代码的封闭词表和 Candidate Set 里，Markdown 只是语义说明。没有 embedding 和检索服务，因为领域是小规模、封闭的，静态注入更可控、可审计。