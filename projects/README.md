# `projects` — 自研生产级 AI Agent 架构项目

本目录用于孵化面向真实工程约束（上下文效率、安全隔离、状态持久化、可恢复性与量化可评测性）的自研开源 Agent 架构项目，将 **`Agent = Model + Harness`** 的系统设计原理转化为高质量生产级代码。

## 规划旗舰项目里程碑

### Milestone 1: `mini-coding-harness` — 轻量级生产向 Coding Agent & MCP Runtime
- **核心定位**：对标《深入理解 AI Agent》Ch1-Ch5 与现代工业级 Coding Agent（Claude Code / Codex）底盘机制，从零用原生 Python 构建可演进的终端代码智能体运行时。
- **核心架构特性**：
  - **代码与命令行动作空间**：支持受控文件读写、行级增量 Patch 编辑、代码检索（Grep/AST）与超时受限 Shell 执行。
  - **Prefix-Cache 友好的 Context & Skills 引擎**：严格固化系统前缀与工具定义以最大化 KV Cache 命中率，支持按需动态注入 `SKILL.md` 与长会话自动摘要压缩（Auto-Compaction）。
  - **原生 MCP Client & Sidecar 安全护栏**：支持标准 Stdio / Streamable HTTP MCP Server 挂载，并对高危文件变更与危险命令实施规则拦截与 Human-in-the-loop (HITL) 二次确认。

### Milestone 2: `durable-agent-eval` — 持久化多智能体编排与轨迹评测运行时
- **核心定位**：融合《深入理解 AI Agent》Ch7/Ch9/Ch10、《how-agentic》Ch6/Ch10 与《Hello-Agents》Ch12/Ch14，解决长周期 Agent 线上状态易失、多智能体上下文污染以及缺乏自动化防劣化评测三大工程痛点。
- **核心架构特性**：
  - **Durable Execution & Time-Travel Checkpointing**：对每一轮 Agent Step 输入输出与工具副作用做事件溯源持久化，支持进程崩溃断点恢复（Resume）与任意历史节点分叉重放（Fork & Replay）。
  - **上下文隔离的多智能体任务板（Task Board）**：子智能体拥有独立上下文窗口与工具沙盒，通过结构化契约与任务板协同，避免全局上下文雪崩。
  - **Trajectory Replay & Automated Evaluator**：内置标准化轨迹录制回放器、工具调用契约断言以及 LLM-as-a-Judge 回归评测流水线。
