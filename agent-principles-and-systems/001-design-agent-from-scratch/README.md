# 001｜如果由你实现一个 Agent，整体架构及主要组件如何设计？

> 分类：Agent 原理与系统 · 架构设计

![Agent 架构：Harness 负责执行和约束，LLM 负责决策，工具结果返回 Agent Loop](architecture.png)

如果让我从零设计一个生产级 Agent，我会采用 **LLM + Harness 的架构思想，以 Autonomous Agent（自主 Agent）为核心，使用 LangGraph 构建执行引擎，通过 Tool、RAG、Memory 等能力连接外部系统。**

结合你正在做的保险 Agent，我会从整体架构、核心组件、执行流程和技术选型四个方面设计。

## 一、整体架构设计

我会将整个 Agent 系统划分为七个层次：

**用户交互层（Interaction Layer）**

Web / App / 小程序 / API / SSE

**Agent 接入层（Gateway）**

## Agent Harness（核心运行层）

**Agent Loop**

ReAct / Plan-and-Execute / Reflection

**模型层（LLM）**

DeepSeek / Qwen

**能力层（Tools）**

RAG / SQL / API / MCP

**数据与基础设施层**

PostgreSQL / Redis / 对象存储 / Checkpoint / 日志与监控

可观测性与评估贯穿整个 Agent 运行过程。

这七层不是必须一一对应七个微服务，可以先做成一个模块化单体，后续根据并发和业务规模拆分。

## 二、核心组件分别如何设计？

### 1. Agent Loop：整个系统的执行引擎

这是 Agent 的核心。

我会使用 ReAct 作为基础执行模式，让 LLM 自主决定：

- 是否需要调用工具。
- 应该调用哪个工具。
- 工具参数应该是什么。
- 工具执行结果是否满足要求。
- 是否需要继续调用其他工具。

基本执行流程：

```python
while not finished:
    response = llm.invoke(context)

    if response.tool_calls:
        results = execute_tools(response.tool_calls)
        update_state(results)
    else:
        finished = True
        return response.content
```

对于复杂任务，再结合 Plan-and-Execute，让模型提前拆分任务，使用 TodoListMiddleware 维护进度。

我不会强制所有任务都先规划，因为简单问题没有必要增加额外的模型调用。

### 2. LLM：提供智能决策能力

LLM 负责：

| 能力 | 具体作用 |
|--------|--------|
| 意图理解 | 理解用户真正想做什么 |
| 推理 | 分析问题、判断信息是否充分 |
| 任务规划 | 将复杂任务拆解为子任务 |
| 工具选择 | 从可用工具中选择合适的工具 |
| 参数生成 | 生成 Tool Call 参数 |
| 结果分析 | 根据工具结果决定下一步 |

模型层我会做成可插拔架构，避免 Agent 与具体模型供应商强耦合。

例如通过统一的 Model Adapter 对接 DeepSeek、Qwen 等模型。

### 3. Context Engineering：上下文工程

我会分成两个部分。

**第一部分：上下文构建**

将本次请求需要的信息组装成 LLM Context：

- System Prompt。
- 当前用户消息。
- 历史对话。
- 可用工具定义。
- 用户长期记忆。
- 当前任务进度。
- RAG 检索结果。
- 必要的业务上下文。

**第二部分：上下文管理**

解决上下文越来越长的问题：

- 历史消息自动压缩。
- 大型工具结果外置。
- 工具结果裁剪。
- Skill 渐进式加载。
- Token 预算控制。

我的原则是：只向模型提供完成当前任务所必需的信息，不要把所有历史数据和工具结果都塞进去。

### 4. Tool &amp; Skill Management：工具和技能管理

这一层负责让 Agent 具备外部执行能力。

我会将工具分成几类：

| 工具类别 | 保险 Agent 示例 |
|--------|--------|
| 业务 API Tool | 查询保单、提交理赔 |
| RAG Tool | 查询保险条款、产品知识 |
| SQL Tool | 统计保费、查询业务数据 |
| Browser Tool | 浏览器自动化操作 |
| File Tool | 读取、生成、修改文件 |
| MCP Tool | 对接外部 MCP Server |

工具管理模块还需要负责：

- 工具注册和发现。
- 工具参数 Schema 管理。
- 工具参数校验。
- 工具权限控制。
- 工具执行与异常处理。
- 工具结果标准化。

Skill 则主要沉淀专业知识和任务操作指南，通过渐进式披露按需加载。

### 5. RAG：企业知识检索系统

RAG 不应该直接和 Agent Loop 耦合，而应该封装成一个独立 Tool。

整体分为两个流程。

**离线知识入库：**

```text
PDF / Word / Excel
       |
       v
MinerU 文档解析
       |
       v
文本清洗与结构化
       |
       v
Chunk 切分
       |
       v
Embedding 向量化
       |
       v
PostgreSQL 入库
```

**在线知识检索：**

```text
用户问题
   |
   v
Query 处理
   |
   +------ BM25 关键词检索
   |
   +------ Vector 向量检索
   |
   v
RRF 融合
   |
   v
Reranker 重排序
   |
   v
Top-K 文档
   |
   v
返回 Agent
```

结合你之前讨论的技术选择：

- 向量模型：公司内部部署的 Qwen3-4B 向量模型。
- 向量存储：pgvector。
- 关键词检索：可以采用 ParadeDB / pg\_search。
- 召回融合：RRF。
- 重排序：Reranker 模型。
- 初始候选规模：先以 Top20 为起点，通过评测调整。

### 6. Memory &amp; State：记忆和状态管理

这里我会明确区分短期记忆和长期记忆。

| 类型 | 保存内容 | 存储方式 |
|--------|--------|--------|
| 短期记忆 | 当前会话历史 | AgentState |
| 运行状态 | 当前任务、工具结果、中间数据 | AgentState |
| 任务进度 | Todo、子任务状态 | AgentState |
| Checkpoint | 每个执行阶段的状态快照 | PostgreSQL |
| 长期记忆 | 用户画像、偏好、历史经历 | PostgreSQL / Store |

长期记忆需要实现：

1. 记忆提取。
2. 记忆写入。
3. 记忆更新。
4. 记忆检索。
5. 冲突检测。
6. 记忆遗忘。

短期记忆和长期记忆不要混在一起管理。

### 7. Runtime &amp; Guardrails：运行管理和安全控制

这两个模块我会重点设计。

**Runtime 负责：**

- Run 创建和 ID 管理。
- 并发控制。
- 超时控制。
- 任务取消。
- 中断和恢复。
- 模型及工具调用重试。
- Checkpoint 协调。
- SSE 流式输出。

**Guardrails 负责：**

- 工具调用权限。
- 用户数据权限隔离。
- 参数合法性校验。
- SQL 安全校验。
- 敏感操作人工审批。
- Shell 沙箱。
- Prompt Injection 防护。

例如，查询保单可以直接执行，但退保、退款、支付等敏感操作必须经过权限校验和人工确认。

### 8. Observability &amp; Evaluation：监控和评估

我会使用 Langfuse 或 LangSmith 记录 Agent 的完整执行链路。

重点监控：

| 指标 | 目的 |
|--------|--------|
| Agent 任务完成率 | 判断任务是否真正完成 |
| LLM 调用次数 | 分析模型调用成本 |
| Tool 调用成功率 | 判断工具可靠性 |
| Tool 选择准确率 | 判断模型是否选对工具 |
| RAG Recall\@K | 判断知识召回效果 |
| 首 Token 延迟 | 分析响应速度 |
| 整体任务耗时 | 发现性能瓶颈 |
| Token 消耗 | 控制运行成本 |

同时建立评测数据集，对每次 Prompt、模型、检索策略变更进行回归测试。

---

## 三、一个完整的 Agent 是如何运行的？

以用户提出以下需求为例：

> 帮我查询最近三个月的车险保单，分析保障情况，并生成一份 PDF 报告。

整个执行过程：

**用户提交任务**

查询保单、分析保障、生成 PDF

**Agent 理解意图并制定计划**

规划需要完成的子任务

**Agent Loop 开始运行**

LLM 自主选择工具

1. **调用保单查询 Tool**
   
   查询最近三个月的保单数据。
2. **调用 RAG Tool**
   
   检索对应产品条款、保障责任及免责条款。
3. **LLM 分析**
   
   分析保障范围、重复投保和保障缺口。
4. **调用 PDF Tool**
   
   根据分析结果生成 PDF 报告。
5. **结果验证**
   
   检查 PDF 是否生成成功、内容是否完整。

**任务完成**

返回 PDF 文件及分析结论

这里最重要的是：Agent 不需要提前写死所有工具的调用顺序。

它可以根据实际执行结果调整下一步行动。但涉及权限、安全和必须遵循的业务规则，仍然要通过程序强制约束。

## 四、技术选型

结合 Python 技术栈和保险业务场景，我会这样选择：

| 技术层 | 推荐方案 | 作用 |
|--------|--------|--------|
| 后端服务 | FastAPI | 提供 HTTP 接口 |
| Agent 框架 | LangGraph | Agent Loop、状态管理 |
| LLM | DeepSeek / Qwen | 推理与决策 |
| Embedding | Qwen3-4B 内部部署模型 | 文本向量化 |
| 向量数据库 | PostgreSQL + pgvector | 知识向量存储 |
| 全文检索 | ParadeDB / pg\_search | BM25 检索 |
| Reranker | 专用重排序模型 | 检索结果排序 |
| 业务数据库 | PostgreSQL / MySQL | 业务数据存储 |
| 缓存及运行协调 | Redis（按需） | 并发、任务协调 |
| 文件存储 | S3 / MinIO | 文档和报告 |
| 工具连接 | MCP | 标准化外部工具接入 |
| 可观测性 | Langfuse / OpenTelemetry | Trace、日志、指标 |
| 沙箱 | Docker | 隔离代码和命令执行 |

## 五、架构设计中我会特别注意的五件事

这部分其实比单纯堆叠组件更重要。

**1\. 自主性与可控性平衡**

主 Agent 自主理解意图、选择工具、规划任务，不要把所有业务流程写死。但权限校验、参数校验、敏感操作确认必须由程序控制。

**2\. 不要过度使用 Agent**

简单的查询直接调用 API，固定业务流程使用 Workflow，复杂且不确定的任务再交给 Autonomous Agent。

**3\. 工具必须具备可靠性**

工具需要有超时、重试、幂等、参数校验和标准化返回结构。不能因为 LLM 能够调用工具，就认为工具执行一定可靠。

**4\. 不要过度设计 Memory**

短期记忆优先使用 AgentState 和 Checkpoint，长期记忆按需检索，不要把所有历史信息都写入向量数据库。

**5\. 先做好单 Agent，再考虑 Multi-Agent**

不要一开始就拆分多个 Agent。只有当任务领域、权限边界或执行环境确实需要隔离时，再引入 SubAgent。

---

## 面试时可以直接这样回答

> 我会采用 LLM + Harness 的整体架构，以自主 Agent 为核心，使用 LangGraph 构建 Agent 执行引擎。
>
> 整体主要分为几个模块：
>
> 第一，模型层，负责意图理解、推理规划、工具选择和参数生成。
>
> 第二，执行层，通过 Agent Loop 驱动模型持续推理和工具调用，支持 ReAct、Plan-and-Execute 等模式。
>
> 第三，上下文工程，负责上下文构建、历史消息压缩、工具结果清理和 Token 管理。
>
> 第四，工具管理，负责 Tool、Skill、MCP 的注册、发现和执行，并通过工具连接外部业务系统。
>
> 第五，知识检索，通过 RAG 实现企业非结构化知识的检索，结构化数据则通过业务 API 或 Text-to-SQL 查询。
>
> 第六，记忆和状态管理，利用 AgentState、Checkpoint 管理短期状态，利用数据库实现长期记忆。
>
> 第七，安全与运行管理，包括权限校验、Human-in-the-Loop、沙箱、任务取消、超时和异常恢复。
>
> 最后，通过 Langfuse 等工具实现全链路可观测性和 Agent 评测。
>
> 整体设计原则是：让 LLM 负责自主决策，让 Harness 提供执行能力和工程保障，同时通过程序约束保证安全性和可靠性。
