# Agent-Native: From LLM to Agent

> **向下手搓 GPT-2 祛魅大模型底座与微调边界；向上以分布式后端与 LBS 工程功底，深耕生产级 Agent Harness、Context Architecture 与 Agent Infra。**

[![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Package Manager](https://img.shields.io/badge/uv-managed-DE5FE9?logo=astral&logoColor=white)](https://docs.astral.sh/uv/)
[![Apple Silicon](https://img.shields.io/badge/Apple_Silicon-PyTorch_MPS-000000?logo=apple&logoColor=white)](https://pytorch.org/)
[![Focus](https://img.shields.io/badge/Focus-Harness_%7C_Context_%7C_MCP_%7C_Agent_Infra-0A66C2)](#)

---

## 一、仓库定位与转型宣言：为什么是 `From LLM to Agent` -> `Agent-Native`？

### 1. 关于作者与工程背景
- **当前背景**：一线大厂核心 **LBS（位置服务）/ 出行领域** 服务端（后端）研发工程师，长期深耕高并发分布式架构、微服务治理、状态机编排与时空检索业务。
- **目标航道**：系统性转型 **AI Agent 架构与应用工程师（AI Agent Architect & Engineer）**。

### 2. 转型技术宣言：拒绝做“API 套壳工”
在早期的 AI 应用浪潮中，用几百行胶水代码拼接 Prompt 与第三方框架即可跑通一个 Demo；但在真实的工业级生产环境中，脆弱的 Prompt 套壳在面对**长链路工具失败、上下文雪崩、延迟与 Token 成本失控、非确定性幻觉以及并发状态一致性**时会迅速崩溃。

本仓库命名为 **`Agent-Native`**，并以 **`From LLM to Agent`** 作为全链路演进主线，代表两条不可偏废的纵深路径：

1. **向下祛魅底座（Down to Weights & Tensors）**：通过《Build a Large Language Model (From Scratch)》从零手搓 GPT-2 的分词、Multi-Head Attention、预训练循环与指令微调（SFT）。只有亲手算过张量与 KV Cache，才能从物理机制上理解为什么 Prefix Caching 能决定 Agent 10 倍以上的推理成本，以及**什么问题该靠 Context / Harness 解决，什么问题才真正触及 SFT / Agentic-RL 的微调边界**。
2. **向上构建原生系统（Up to Production Agent Harness）**：大模型本质上是一个“概率性的无状态推理内核（Probabilistic CPU）”，而真正决定智能体上限与交付可靠性的，是包裹在模型外围的**确定性操作系统——Agent Harness**（上下文与分级记忆调度、MCP/A2A 协议治理、持久化状态机、安全沙盒、链路可观测与自动化轨迹评测）。

```mermaid
flowchart TB
    subgraph Prod["向上：生产级 Agent 系统工程 (Agent-Native Architecture)"]
        direction TB
        Domain["旗舰场景落地：LBS 时空约束求解 & 高可靠出行智能体"]
        Orchestration["多智能体编排 & 协议层：MCP 工具治理 | A2A 协同 | Task Board"]
        Harness["核心 Harness 层：Durable Agent Loop | Checkpointing | HITL | 错误自愈"]
        Context["上下文与记忆层：Context Compaction | Prefix Cache 优化 | 分级长期记忆"]
        Infra["Agent Infra & Eval：隔离执行沙盒 | OpenTelemetry Trace | Trajectory 评测闭环"]
    end

    subgraph Base["向下：大模型底座原理与后训练边界 (From LLM Scratch)"]
        direction LR
        Tokenizer["BPE 分词 & 滑动窗口"] --> Attention["Causal Attention & KV Cache"]
        Attention --> GPT2["手搓 GPT-2 主干 & 预训练"]
        GPT2 --> PostTrain["Instruction SFT & Agentic-RL (GRPO) 边界"]
    end

    Base ==>|"底座物理直觉支撑架构决策"| Prod
```

---

## 二、后端 + LBS 工程师转型 AI Agent 架构师的“非对称优势”

转型不是抛弃过往的分布式系统经验从零开始。相反，当 AI Agent 从“玩具 Demo”迈向“高可靠生产系统”时，**高并发后端架构与 LBS 领域壁垒恰恰是最稀缺的非对称工程优势**：

| 传统后端 + LBS 核心工程壁垒 | AI Agent 架构师核心能力映射 | 解决的生产级 Agent 痛点与落地形态 |
| :--- | :--- | :--- |
| **微服务架构 / RPC / API 网关** | **MCP 工具治理、A2A 多智能体协议与动态工具路由** | 将散乱的 Function Calling 升级为带强 Schema 校验、超时熔断、鉴权隔离、幂等控制与语义按需挂载（Tool Routing）的标准化网关体系。 |
| **高并发状态机 / 分布式事务** | **Agent Loop 状态持久化、断点恢复（Checkpointing）与 HITL Harness** | 解决长周期 Agent 进程崩溃丢现场、工具写操作不可逆难题；支持事件溯源（Event Sourcing）、任意节点挂起人工审批（Human-in-the-loop）与时间旅行分叉重放。 |
| **多级缓存架构与极致性能优化** | **Context Engineering、Prompt Caching 命中率优化与分级记忆架构** | 类比 CPU Cache / Redis / DB 分层，设计静态前缀固化（最大化 KV Cache 复用）、增量历史压缩（Compaction）以及 Working / Episodic / Semantic 三级记忆淘汰策略。 |
| **LBS / 空间检索与出行领域经验** | **空间与出行智能体（多源实时工具链编排与时空约束求解）** | 克服纯 LLM 的“地理空间幻觉”与“路线不可达”，融合 POI 检索、路网通行时间矩阵、实时天气/路况工具与确定性时间窗（Time-Window）约束求解器。 |
| **可观测性体系与线上稳定性保障** | **Agent Infra（安全执行沙盒、Trace 链路追踪、Trajectory 评测与护栏）** | 构建容器级代码/工具隔离沙盒、全链路 Token/延迟/工具调用火焰图追踪，以及基于真实业务轨迹回放（Trajectory Replay）与 LLM-as-a-Judge 的自动化防劣化流水线。 |

---

## 三、四阶段“去重互补”全景学习与实战路线图

本仓库整合了三大核心开源/经典技术脉络，执行**严格的“去重互补、代码优先”策略**：
- **《Build a Large Language Model (From Scratch)》**：负责底层模型祛魅（直接替代各 Agent 教程中浅尝辄止的 LLM 入门科普章节）。
- **[`datawhalechina/how-agentic`](https://github.com/datawhalechina/how-agentic)**（上篇 1-4 章核心底座 + 下篇 5-10 章前沿专题）：以持续迭代的“旅行助手”与独立专题实验为主干，深挖 **Agent Loop、Harness 封装、上下文压缩与 KV/前缀缓存复用、沙盒 Infra**（恰好天然契合出行/LBS 背景）。
- **[`datawhalechina/Hello-Agents`](https://github.com/datawhalechina/Hello-Agents)**（16 章体系化全栈教程）：互补补齐**三大经典范式横向手写对比、主流多智能体框架源码剖析、MCP/A2A/ANP 通信协议、BFCL/GAIA 量化评测基准以及 DeepResearch 综合工程实战**。

---

### Stage 1：大模型底座祛魅与微调边界（Down to Silicon & Weights）
> **核心产出目录**：[`llm-from-scratch/`](./llm-from-scratch/) | **算力环境**：根目录 `/.venv`（Apple M2 PyTorch MPS 加速）

- [ ] **分词与数据流水线**：手敲 BPE 分词（`tiktoken`）与滑动窗口 `Dataset` / `DataLoader`（*LLM-Scratch Ch1-Ch2*）
- [ ] **注意力机制与 KV Cache 物理直觉**：从零实现 Causal Self-Attention 与 Multi-Head Attention，推导并实验 KV Cache 对多轮推理复杂度的影响（*LLM-Scratch Ch3*）
- [ ] **手搓 GPT-2 主干架构**：完整拼装 LayerNorm、GELU、FeedForward、Residual 连接与自回归解码循环（*LLM-Scratch Ch4*）
- [ ] **预训练闭环与官方权重对齐**：编写交叉熵损失、学习率调度器，加载 OpenAI 公开 GPT-2 权重验证手写模型零误差对齐（*LLM-Scratch Ch5*）
- [ ] **微调实战与架构边界认知**：完成分类微调与 Alpaca 格式指令微调（SFT），输出《Prompt / Context / Harness vs Fine-tuning 工程决策边界》笔记（*LLM-Scratch Ch6-Ch7* -> [`notes/`](./notes/)）

---

### Stage 2：原生 Agent 核心机制、Harness 与上下文工程（Core Loop & Context）
> **核心产出目录**：[`agent-labs/`](./agent-labs/) | **去重策略**：跳过两本 Agent 教材的 LLM 概念导论，以《how-agentic》上篇工程线为主轴，横向对标《Hello-Agents》经典范式。

- [ ] **最小 Agent Loop 与旅行助手原型**：跑通并拆解《how-agentic》第 1 章旅行助手闭环，掌握模型、工具与环境反馈的原生控制流（*how-agentic Ch1*）
- [ ] **三大经典范式纯手写对比**：脱离框架在 `agent-labs/01-minimal-agent-loop` 中手写实现 **ReAct**、**Plan-and-Solve** 与 **Reflection**，对比各自的 Token 开销与错误传播特征（*Hello-Agents Ch4*）
- [ ] **Tool Harness 工程化治理**：实现工具输入输出 Schema 强校验、超时控制、结构化异常捕获与模型自愈重试机制（*how-agentic Ch2* -> `agent-labs/02-tool-harness`）
- [ ] **Context Engineering 与前缀缓存命中实验**：复现 Token 预算控制、多轮行程上下文摘要压缩与恢复，实测 KV 复用与 Prefix Cache 命中率优化（*how-agentic Ch3* -> `agent-labs/03-context-engineering`）
- [ ] **RAG 与长期记忆底座**：实现跨会话用户偏好提取、混合检索挂载与分层记忆读写（*how-agentic Ch4* + *Hello-Agents Ch8* -> `agent-labs/04-memory-hierarchy`）

---

### Stage 3：协议标准、多智能体编排与 LBS 旗舰项目一（Protocols & Multi-Agent）
> **核心产出目录**：[`agent-labs/`](./agent-labs/)、[`projects/`](./projects/)、[`notes/`](./notes/)

- [ ] **长期记忆高级演进**：深入长会话记忆冲突更新、检索噪声抑制与时间衰减权衡实验（*how-agentic Ch5*）
- [ ] **主流框架架构源码横向拆解**：对比实战 AutoGen、AgentScope、CAMEL 与 LangGraph 的状态管理及消息路由设计，输出框架选型架构笔记（*Hello-Agents Ch6* -> [`notes/`](./notes/)）
- [ ] **智能体通信协议实战（MCP / A2A / ANP）**：手写自定义 MCP Server 与 Client（Stdio & Streamable HTTP），实现标准化工具动态发现与权限隔离（*Hello-Agents Ch10* -> `agent-labs/05-mcp-and-a2a`）
- [ ] **多智能体并发协作与自进化机制**：实践基于任务板（Task Board）的多智能体任务认领与并发冲突控制，探索经历数据采集与技能提炼（*how-agentic Ch6-Ch7*）
- [ ] 🏆 **旗舰里程碑项目 1 — `geo-trip-harness`（LBS 时空约束求解与出行规划 Agent）**（沉淀至 [`projects/`](./projects/)）：
  - 构建标准化 LBS / 路网矩阵 / 天气 MCP 工具链；
  - 设计 **“LLM 启发式规划 + 确定性时空时间窗校验器（Verifier Harness）”** 双引擎闭环，彻底消灭地理位置幻觉与接驳时间不可达；
  - 支持动态路况/天气变更下的局部增量重规划与高命中率 Prefix Caching。

---

### Stage 4：生产级 Agent Infra、量化评测体系与后训练闭环（Infra, Eval & Agentic-RL）
> **核心产出目录**：[`projects/`](./projects/)、[`agent-labs/`](./agent-labs/)

- [ ] **Agent Infra 与安全执行沙盒**：构建基于容器/隔离进程的工具与代码执行沙盒，实践高并发沙盒生命周期管理与资源限额（*how-agentic Ch10* -> `agent-labs/06-sandbox-and-eval`）
- [ ] **智能体量化评测体系（Agent Evaluation）**：掌握 BFCL（函数调用准确率）、GAIA（多步真实任务）评测范式，搭建 AST 匹配 + Trajectory LLM-as-a-Judge 自动化评估流水线（*Hello-Agents Ch12*）
- [ ] **Agentic-RL（智能体强化学习）双视角实战**：打通从工具调用轨迹 SFT 到 **GRPO / 多步强化学习** 训练闭环，理解模型内化工具使用能力的底层机制（*Hello-Agents Ch11* + *how-agentic Ch8*；选读 *how-agentic Ch9 具身智能体* 拓展视野）
- [ ] **综合复杂系统架构复盘（DeepResearch）**：拆解自动化深度研究智能体的全栈架构（FastAPI + SSE 流式事件推送 + 多轮检索规划闭环）（*Hello-Agents Ch14*）
- [ ] 🏆 **旗舰里程碑项目 2 — `durable-agent-runtime`（带持久化状态机与轨迹回放评测的生产级 Agent Harness）**（沉淀至 [`projects/`](./projects/)）：
  - 实现基于事件溯源的 Agent Loop Checkpointing、断点恢复与 Time-Travel 分叉调试；
  - 内置高危写操作 Human-in-the-Loop (HITL) 挂起/审批网关与 OpenTelemetry 全链路追踪；
  - 集成线上 Badcase 轨迹一键录制回放（Trajectory Replay）与防劣化基准测试套件。

---

## 四、仓库目录导航与 `uv` 环境快速启动速查

### 1. 仓库目录结构

```text
Agent-Native/
├── .env.example              # 兼容百炼 DashScope(Qwen) / DeepSeek / ModelScope / OpenAI 配置模板
├── .python-version           # 锁定 Python 3.12（兼顾 AI 生态预编译 Wheel 与现代语法特性）
├── pyproject.toml            # 主仓库核心依赖声明（PyTorch MPS / tiktoken / OpenAI / JupyterLab）
├── llm-from-scratch/         # [原创] 《Build a Large Language Model (From Scratch)》手搓 GPT-2 代码与实验
├── agent-labs/               # [原创] 零黑盒框架手敲 Agent Loop / Harness / Context / Memory / MCP 核心原语
├── projects/                 # [原创] 结合高并发后端 + LBS/空间出行壁垒的自研生产级旗舰 Agent 项目
├── notes/                    # [原创] 框架源码拆解、Context/Harness 架构思考与核心论文笔记
└── repos/                    # [Git Submodules] 外部开源学习仓库（已配置 ignore = dirty 隔离本地虚拟环境）
    ├── Hello-Agents/         # Datawhale《从零开始构建智能体》源码与案例库
    └── how-agentic/          # Datawhale《从零开始设计智能体》源码与分章独立实验库
```

> **隐私与版权声明**：本地阅读使用的参考电子书及个人内部技术资料均已通过 `.gitignore` 严格物理隔离，不纳入版本控制。

---

### 2. 克隆与子模块初始化

```bash
# 首次克隆（连同两个学习子模块一并拉取）
git clone --recurse-submodules https://github.com/Wu-yikun/Agent-Native.git
cd Agent-Native

# 若已普通克隆，补充初始化子模块
git submodule update --init --recursive
```

---

### 3. `uv` + Python 3.12 多环境隔离启动速查（Apple Silicon 最佳实践）

为避免大型 AI 框架版本交叉污染，本仓库全程采用 **[`uv`](https://docs.astral.sh/uv/) + 显式指定 `--python 3.12`** 管理三套职责分明的虚拟环境：

#### ① 根目录主环境（手搓 LLM + 原创 `agent-labs` / `projects`）
```bash
# 1. 同步主环境（自动创建 /.venv 并安装 PyTorch / tiktoken / JupyterLab / OpenAI SDK）
uv sync --python 3.12

# 2. 复制环境变量并填入 DashScope / DeepSeek / OpenAI API Key
cp .env.example .env

# 3. 验证 Python 3.12 与 Apple Silicon GPU (MPS) 硬件加速状态
uv run --python 3.12 python -c "import sys, torch; print('Python:', sys.version.split()[0], '| PyTorch:', torch.__version__, '| MPS:', torch.backends.mps.is_available())"

# 4. 启动 JupyterLab 进行手搓 GPT-2 或 Agent 实验
uv run --python 3.12 jupyter lab
```

#### ② `repos/Hello-Agents` 学习环境
```bash
cd repos/Hello-Agents

# 创建 Python 3.12 虚拟环境并安装自研框架与核心工具依赖
uv venv --python 3.12 .venv
uv pip install --python .venv/bin/python hello-agents openai requests tavily-python python-dotenv

# 复制环境变量模板并填入 LLM_API_KEY / LLM_BASE_URL / LLM_MODEL_ID 后运行各章案例
cp code/chapter7/.env.example .env
source .venv/bin/activate
```

#### ③ `repos/how-agentic` 分章隔离实验环境
> 遵循 `how-agentic` 官方规范：**按章节实验目录独立管理依赖，切勿全局混装**。

```bash
# 以第 1 章（认识智能体 / 旅行助手 Agent Loop）为例：
cd repos/how-agentic/code/chapter01

# 方式 A（推荐，兼容任意版本 uv）：创建 Python 3.12 虚拟环境并安装该章锁定依赖树
uv venv --python 3.12 .venv
uv pip install --python .venv/bin/python -r requirements-lock.txt

# 方式 B（若本机 uv >= 0.12.23）：也可直接运行 uv sync --locked --python 3.12

# 配置该章环境变量（填入 BOOK_BASE_URL / BOOK_API_KEY / BOOK_MODEL / TAVILY_API_KEY）后启动
cp .env.example .env
.venv/bin/python -X utf8 travel_assistant/main.py
```

---

## 五、致谢与参考资料

- **书籍**：*Build a Large Language Model (From Scratch)* — Sebastian Raschka
- **开源课程**：[Datawhale `how-agentic`（从零开始设计智能体）](https://github.com/datawhalechina/how-agentic) & [Datawhale `Hello-Agents`（从零开始构建智能体）](https://github.com/datawhalechina/Hello-Agents)
- **工程协议与生态**：[Model Context Protocol (MCP)](https://modelcontextprotocol.io/) · [A2A Protocol](https://github.com/google/A2A)
