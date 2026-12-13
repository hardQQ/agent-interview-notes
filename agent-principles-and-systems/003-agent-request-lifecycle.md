# 003｜Agent 项目的一次请求经过哪些组件，状态和数据如何流转？

> 分类：Agent 原理与系统 · 请求流转

## 参考回答

> 以我的保险 Agent 为例，用户问「查一下这张保单，再看看它的等待期」。一次请求不是只调一次大模型，而是经过 **API 接入、上下文构建、Agent Loop、结果输出**。状态保存贯穿执行过程。
>
> **第一，接入请求。** FastAPI 先鉴权，确认用户有权访问该会话。用 `thread_id` 定位会话和检查点；如果走 SSE，服务端再生成一个 `run_id`，用来跟踪或停止本次执行。
>
> **第二，构建上下文。** LangGraph 恢复该会话的 State，再追加本轮消息。主模型看到的是整理后的消息、系统提示词和工具定义；本轮有可用的长期记忆，就拼到系统提示词里。用户 ID、产品编码等业务字段留在 State，工具按需读取，不把整份 State 发给模型。
>
> **第三，执行 Agent Loop。** 模型决定要不要调工具，并生成参数；服务端校验权限和参数后执行。比如先查保单，再检索对应条款。每次工具结果以 `ToolMessage` 写回 State，下一次模型调用据此决定继续查、追问还是回答。只问保单到期日时，查到结果就可以答，不必走 RAG。
>
> **第四，保存状态并返回结果。** 执行期间，Checkpointer 按 LangGraph 的 super-step 保存恢复所需的状态；聊天记录另存。前端通过 SSE 收到执行进度和回答，最终响应附上卡片或条款引用。模型输出结束不等于业务成功，比如理赔报案要以业务系统返回的回执为准。

<p align="center">
  <a href="assets/003-agent-request-lifecycle.png"><img src="assets/003-agent-request-lifecycle.png" width="720" alt="保险 Agent 的单次请求：从鉴权、上下文构建到模型工具循环与 SSE 输出"></a>
</p>

<table>
  <tr>
    <td><a href="002-state-checkpoint-db.md">‹ 上一题 · 002</a></td>
    <td><strong><a href="README.md">本分类目录</a></strong></td>
    <td><a href="004-agent-design-patterns.md">下一题 · 004 ›</a></td>
  </tr>
</table>
