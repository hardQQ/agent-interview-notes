# 005｜如何开发类似 Coding Agent 的多 Agent 系统，并实现子 Agent 通信？

> 分类：Agent 原理与系统 · 多 Agent 协作

## 参考回答

我会把这个问题拆成三件事：**怎么交结果、怎么中途问问题、怎么动态派发子 Agent。** 用一个例子：主 Agent 接到「开发一个从 Excel 导入保费的功能」，需要 Code Agent 写代码，Excel Agent 读表。

**第一，只需要结果，就把子 Agent 当普通 Tool。** 比如主 Agent 调用 `analyze_excel(file_id)`，工具内部启动 Excel Agent。它分析完后返回列名、单位和样例，框架把返回值包装成 `ToolMessage`，主 Agent 再把这些信息交给 Code Agent。这个场景里，**工具的 `return` 就是通信**，不需要消息队列，也不用让两个子 Agent 直接对话。

**第二，运行到一半要等别人回答，就把「提问」和「恢复」拆成两步。** 比如 Code Agent 写到金额转换时，发现不知道「保费」列是元还是分。它通过 Harness 给 Excel Agent 发一条带任务 ID 的问题，然后用 LangGraph 的 `interrupt()` 保存状态并暂停。Excel Agent 核对表格后回复「元」和对应表头。Harness 找到原问题，用 **Code Agent 原来的 `thread_id`** 执行 `Command(resume=回复)`，让它继续做。**消息表负责送信，Checkpoint 负责续跑。** 这跟保险 Agent 的确认卡是同一个恢复机制，只是这次回答问题的是另一个 Agent。恢复会重跑被中断的节点，所以发问题要做幂等，避免重发。[LangGraph：Interrupts](https://docs.langchain.com/oss/python/langgraph/interrupts)

**第三，固定的是派发入口，不是子 Agent 的角色和数量。** 主 Agent 只注册 `discover_agents` 和 `start_agent` 这类通用工具。角色注册表里，`code` 配代码编辑和测试工具，`excel` 配读表和计算工具。运行时先查角色，再按需创建实例；三份表也可以开三个 Excel Agent 分开处理。同样，新增合规的 CSV 角色可以只改注册表，不必给主 Agent 写一个新 Tool。**动态创建实例，不等于让模型自行安装工具或扩大权限。** [LangChain：统一派发工具](https://docs.langchain.com/oss/python/langchain/multi-agent/subagents#single-dispatch-tool)

如果问 **LangChain 有没有现成方案**：同步委派可以直接做；[Deep Agents 的 Async Subagents](https://docs.langchain.com/oss/python/deepagents/async-subagents) 也支持主 Agent 启动后台子任务、按任务 ID 追问或补充指令。但 **Code 和 Excel 直接互问、按回复恢复执行**，我会用 LangGraph 的暂停恢复，再由业务层实现消息路由。第一版先做统一派发和结果返回，真遇到中途依赖再加邮箱。

<p align="center">
  <a href="assets/005-multi-agent-communication.png"><img src="assets/005-multi-agent-communication.png" width="720" alt="以 Excel 保费导入为例，说明统一派发、同步工具回传与中途问答"></a>
</p>

<table>
  <tr>
    <td><a href="004-agent-design-patterns.md">‹ 上一题 · 004</a></td>
    <td><strong><a href="README.md">本分类目录</a></strong></td>
    <td>下一题 · 暂未收录 ›</td>
  </tr>
</table>
