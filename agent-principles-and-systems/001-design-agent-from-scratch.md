# 001｜如果由你实现一个 Agent，整体架构及主要组件如何设计？

> 分类：Agent 原理与系统 · 架构设计

## 参考回答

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

<p align="center">
  <a href="assets/001-design-agent-from-scratch.png"><img src="assets/001-design-agent-from-scratch.png" width="720" alt="Agent 架构：LLM 负责决策，Harness 负责执行与约束；工具结果回到 Agent Loop"></a>
</p>

<table>
  <tr>
    <td>‹ 上一题 · 无</td>
    <td><strong><a href="README.md">本分类目录</a></strong></td>
    <td><a href="002-state-checkpoint-db.md">下一题 · 002 ›</a></td>
  </tr>
</table>
