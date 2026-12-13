# 002｜State、Checkpoint、DB 有什么区别？

> 分类：Agent 原理与系统 · 状态持久化

## 参考回答

> **State 是运行中的工作状态。** 比如保险 Agent 的消息、工具结果和待办清单。用户补充材料、工具查到保单，更新的是 State。
>
> **Checkpoint 是某个执行边界的恢复存档。** 它不只保存当时的状态值，还记录恢复执行所需的信息。比如理赔报案在等用户确认，存档既能找回这轮的对话和待办，也能让图知道该恢复哪个待确认的节点。
>
> **DB 是持久化存储。** 我们用 Postgres Checkpointer 保存和读取检查点，用 `thread_id` 定位会话，必要时用 `checkpoint_id` 定位某一版存档。聊天历史和业务记录独立保存：想知道**用户说过什么**，查聊天记录；想知道**报案是否成功**，看业务系统的回执；想知道 **Agent 从哪儿接着跑**，读 Checkpoint。

<p align="center">
  <a href="assets/002-state-checkpoint-db.png"><img src="assets/002-state-checkpoint-db.png" width="720" alt="State 是运行状态，Checkpoint 是恢复存档，DB 是持久化存储；以理赔报案的暂停、保存、恢复为例"></a>
</p>

<table>
  <tr>
    <td><a href="001-design-agent-from-scratch.md">‹ 上一题 · 001</a></td>
    <td><strong><a href="README.md">本分类目录</a></strong></td>
    <td><a href="003-agent-request-lifecycle.md">下一题 · 003 ›</a></td>
  </tr>
</table>
