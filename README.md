# Agent 面试题库

按主题查题，一题一页。每页只有题目、参考回答和对应配图，适合快速翻阅。

**[从第 001 题开始：从零设计一个 Agent](agent-principles-and-systems/001-design-agent-from-scratch.md)**

## 题目索引

| 分类 | 关注什么 | 入口 |
| --- | --- | --- |
| RAG 与知识系统 | 文档入库、检索、重排序与评估 | [查看目录](rag-and-knowledge-systems/README.md) · 暂无题目 |
| Agent 原理与系统 | Agent Loop、工具调用、上下文、记忆与状态 | [查看目录](agent-principles-and-systems/README.md) · [001 从零设计一个 Agent](agent-principles-and-systems/001-design-agent-from-scratch.md) · [002 State、Checkpoint、DB](agent-principles-and-systems/002-state-checkpoint-db.md) · [003 Agent 单次请求流转](agent-principles-and-systems/003-agent-request-lifecycle.md) · [004 Agent 设计模式](agent-principles-and-systems/004-agent-design-patterns.md) · [005 多 Agent 通信与派发](agent-principles-and-systems/005-multi-agent-communication.md) |
| AI 应用工程与治理 | 工程落地、评测、监控与安全治理 | [查看目录](ai-engineering-and-governance/README.md) · 暂无题目 |

## 仓库结构

<p align="center">
  <img src="assets/readme/repository-map.png" width="620" alt="仓库结构图：总 README 下有三个分类，每个分类内一题一 Markdown，配图存入该分类的 assets 目录">
</p>

首页是总索引。每个分类用自己的 `README.md` 列题目；题目直接存成同级的 `编号-主题.md`，对应图片放在该分类的 `assets/` 里。首页用的插图单独放在 `assets/readme/`。

## 使用流程

<p align="center">
  <img src="assets/readme/reading-flow.png" width="620" alt="使用流程：按分类选题，先口述，再对照参考回答和配图，最后用页底导航继续">
</p>

1. **选题。** 从首页进入分类，点开一道题。
2. **先答，再对照。** 先用自己的话答一遍，再读「参考回答」。配图放在答案后，点图可以看清细节。
3. **接着翻。** 用页底的「上一题」「下一题」在分类内继续，或者回到本分类目录。没有相邻题时不会出现无效链接。
