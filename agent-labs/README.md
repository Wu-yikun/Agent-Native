# `agent-labs` — Agent 核心机制纯手敲复现实验室

本目录聚焦于**脱离重型黑盒框架**，用最干净、可调试的原生 Python 代码逐一复现现代 AI Agent 的核心架构原语（Primitives），并与 `repos/how-agentic`、`repos/Hello-Agents` 形成对照实验。

## 实验专题规划

| 编号 | 模块目录 | 核心架构议题 | 后端工程对标视角 |
| :--- | :--- | :--- | :--- |
| `01` | `minimal-agent-loop/` | ReAct / Plan-and-Solve / Reflection 原生循环与终止条件控制 | 事件驱动状态机（FSM）与防死循环熔断 |
| `02` | `tool-harness/` | Tool Schema 强校验、超时隔离、幂等重试与错误反馈自愈（Self-Healing） | RPC 客户端治理、熔断降级与结构化异常 |
| `03` | `context-engineering/` | Token 预算管理、滑动/摘要压缩（Compaction）、Prefix Cache 命中率实验 | 多级缓存架构、冷热数据分层与序列化一致性 |
| `04` | `memory-hierarchy/` | Working / Episodic / Semantic 分级记忆构建、向量+关键词混合检索与时间衰减 | 读写分离存储、倒排+向量双路召回与 TTL 淘汰 |
| `05` | `mcp-and-a2a/` | 自定义 MCP Server/Client（Stdio & Streamable HTTP）与多智能体任务板（Task Board）协同 | 服务注册发现、API 网关协议转换与分布式锁协同 |
| `06` | `sandbox-and-eval/` | 代码/工具安全沙盒执行、OpenTelemetry Trace 埋点与 Trajectory 自动化回放评测 | 容器隔离、全链路追踪（Tracing）与回归压测 |

## 工程原则

1. **Zero-Magic First**：先用原生 `openai` SDK + 标准库写透控制流，再对比主流框架（LangGraph / AgentScope / AutoGen）的抽象取舍。
2. **Observable by Default**：每个实验默认打印或落盘完整的 Prompt Payload、Tool Call Arguments、Token 消耗（含 `cached_tokens`）与耗时分布。
