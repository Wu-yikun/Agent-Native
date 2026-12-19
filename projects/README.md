# `projects` — 后端 + LBS 壁垒自研生产级 Agent 项目

本目录用于孵化结合**高并发分布式后端工程能力**与 **LBS / 空间出行领域经验**的原创旗舰开源项目，面向真实生产级约束（延迟、成本、幂等性、可恢复性与可评测性）进行架构设计。

## 规划旗舰项目里程碑

### Milestone 1: `geo-trip-harness` — 多源时空约束求解与出行规划智能体
- **问题痛点**：通用大模型在真实出行规划中普遍存在“空间幻觉（POI 坐标/营业时间失真）”、“多交通方式接驳时间不可达”以及“动态天气/路况变更后无法局部重规划”三大顽疾。
- **核心架构**：
  - **标准化 LBS MCP 工具链**：封装 POI 空间检索、路径规划矩阵（驾车/公交/骑行/步行）、实时天气与日历冲突检测 MCP Server。
  - **LLM 规划 + 确定性时空约束校验器（Verifier Harness）**：模型负责意图拆解与偏好权衡，确定性算子负责距离矩阵、时间窗（Time-Window）与折返率硬约束校验，未通过校验自动触发局部 Reflection 修正。
  - **Prefix-Cache 友好的多轮改签上下文设计**：静态系统指令与工具 Schema 严格前缀固化，动态行程状态增量追加。

### Milestone 2: `durable-agent-runtime` — 带持久化状态机与轨迹评测的生产级 Agent Harness
- **问题痛点**：长周期多步 Agent 在生产环境中面临进程重启丢失现场、高危写操作缺乏人工审批卡点、线上 Badcase 难以复现与量化回归。
- **核心架构**：
  - **Durable Execution & Checkpointing**：对每个 Agent Step 的输入输出与工具副作用做事件溯源持久化，支持任意节点断点恢复（Resume）与时间旅行分叉调试（Time-Travel Fork）。
  - **Human-in-the-Loop (HITL) 审批网关**：针对高风险写工具内置挂起（Suspend）、审批回调与超时回滚机制。
  - **Trajectory Replay & Evaluator**：内置标准化轨迹回放器、BFCL 风格工具调用准确率评估与 LLM-as-a-Judge 回归套件。
