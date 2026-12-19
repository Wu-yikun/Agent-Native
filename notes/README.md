# `notes` — 源码拆解、架构思考与论文阅读笔记

本目录沉淀转型过程中的深度技术输出，坚持**“不写流水账摘抄，只写带源码证据与工程判断的架构笔记”**。

## 笔记分类规划

- **`01-llm-internals/`**：Transformer / Attention / KV Cache / RoPE / SFT vs RL（GRPO）底层原理推导与实验复盘。
- **`02-harness-deep-dive/`**：主流工业级 Agent Harness 与框架源码拆解（如 Claude Code / Codex 工具编排机制、LangGraph 状态图与 Checkpointer、AgentScope / AutoGen 消息路由对比）。
- **`03-context-and-memory/`**：Context Engineering 最佳实践、Prompt Caching 失效根因排查、长会话记忆架构演进对比。
- **`04-infra-and-eval/`**：Agent 安全沙盒隔离方案、MCP / A2A 协议演进、Trajectory 评测基准（GAIA / BFCL / SWE-bench）拆解与线上稳定性保障。
- **`05-papers/`**：Agent 领域核心论文精读（ReAct, Reflexion, Voyager, Generative Agents, DeepSeek-R1 / Agentic-RL 等）。
