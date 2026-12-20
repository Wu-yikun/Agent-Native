# Agent-Native: From LLM to Agent

> **向下手搓 GPT-2 祛魅大模型底座与后训练边界；向上以 `Agent = Model + Harness` 为纲，深耕 Context Engineering、Memory、MCP/A2A、Coding Agent、Multi-Agent 与生产级 Agent Infra。**

[![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Package Manager](https://img.shields.io/badge/uv-managed-DE5FE9?logo=astral&logoColor=white)](https://docs.astral.sh/uv/)
[![Apple Silicon](https://img.shields.io/badge/Apple_Silicon-PyTorch_MPS-000000?logo=apple&logoColor=white)](https://pytorch.org/)
[![Focus](https://img.shields.io/badge/Focus-LLM_Internals_%7C_Harness_%7C_Context_%7C_MCP_%7C_Agent_Infra-0A66C2)](#)

---

## 一、仓库定位与架构主线：为什么是 `From LLM to Agent` -> `Agent-Native`？

### 1. 背景与目标
- **当前背景**：一线大厂服务端（后端）研发工程师，长期深耕高并发分布式架构、微服务治理与核心系统稳定性。
- **目标方向**：转型 **AI Agent 架构与应用工程师（AI Agent Architect & Engineer）**——构建一套**去重互补、理论与手敲代码闭环**的 `LLM -> Agent` 全栈工程学习框架与实践仓库。

### 2. 核心理念：拒绝做“API 套壳工”，贯通 `Model + Harness` 全栈
早期 Demo 式的智能体开发往往止步于“拼装 Prompt + 调包黑盒框架”，一旦进入复杂长程任务便面临**上下文膨胀失焦、工具调用级联失败、Token 成本与延迟失控、状态不可恢复以及缺乏量化评测闭环**等系统性瓶颈。

本仓库以 **`Agent-Native`** 命名，沿着 **`From LLM to Agent`** 的纵向脉络打通两层核心壁垒：

1. **向下祛魅模型底座（Down to Weights & Tensors）**：基于《Build a Large Language Model (From Scratch)》手搓 GPT-2（BPE 分词、Causal Self-Attention、预训练与指令微调 SFT）。从张量与 KV Cache 物理机制出发，建立清晰的架构决策边界——**什么问题该由 Context / Harness 解决，什么问题才真正需要 SFT 或 Agentic-RL（后训练）介入**。
2. **向上构建确定性底盘（Up to Production Agent Harness）**：确立 **`Agent = LLM + Context + Tools = Model + Harness`** 的系统工程视角。将 LLM 视为概率性的推理内核（Probabilistic CPU），在其外围构建高可靠的确定性操作系统层——涵盖上下文与分级记忆调度、工具与 MCP/A2A 协议治理、Coding Agent 动作空间、安全执行沙盒、轨迹评测（Eval）与持续进化门禁。

```mermaid
flowchart TB
    subgraph Prod["向上：Agent 系统架构与工程实践 (Model + Harness)"]
        direction TB
        Apps["高阶形态：Coding Agent | Computer Use | DeepResearch | 多智能体协同 (Multi-Agent)"]
        Protocols["工具与通信协议层：Function Calling | Agent Skills | MCP 协议 | A2A / ANP"]
        Harness["核心 Harness 控制层：Perceive-Think-Act Loop | 状态持久化 Checkpointing | HITL 安全门禁"]
        Context["上下文与记忆层：Context Engineering | KV/Prefix Cache 优化 | 上下文压缩 | 分级记忆 & RAG"]
        Infra["Agent Infra & 闭环演进：隔离执行沙盒 | Trajectory 全链路评估 | 持续进化 & Agentic-RL"]
    end

    subgraph Base["向下：大模型底座原理与后训练边界 (From LLM Scratch)"]
        direction LR
        Tokenizer["BPE 分词 & DataLoader"] --> Attention["Causal Attention & KV Cache"]
        Attention --> GPT2["手搓 GPT-2 主干 & 预训练"]
        GPT2 --> PostTrain["Instruction SFT & RL (GRPO) 边界"]
    end

    Base ==>|"底座物理直觉驱动上层架构取舍"| Prod
```

---

## 二、分布式后端工程师转型 AI Agent 架构师的“非对称优势”

当 AI Agent 从实验室原型走向生产级复杂系统，其核心瓶颈本质上是**分布式系统工程问题**。后端研发积累的架构功底可无缝映射为 Agent 架构核心竞争力：

| 分布式后端核心工程能力 | AI Agent 架构师核心能力映射 | 解决的生产级 Agent 痛点与架构落地 |
| :--- | :--- | :--- |
| **微服务 / RPC / API 网关** | **工具系统、MCP 协议治理与 A2A 多智能体路由** | 将松散工具调用升级为具备强 Schema 校验、动态工具按需挂载（Tool/Skill Routing）、Sidecar 权限拦截、超时熔断与幂等保障的标准协议层。 |
| **高并发状态机 / 分布式事务** | **Durable Agent Loop、断点恢复（Checkpointing）与 HITL Harness** | 解决长链路推理中断丢现场与不可逆写操作风险；基于事件溯源实现任意 Step 恢复、时间旅行分叉调试（Time-Travel Fork）与人工审批挂起（Human-in-the-loop）。 |
| **多级缓存架构与存储性能优化** | **Context Engineering、Prefix Caching 优化与分级记忆架构** | 类比 L1/L2 Cache 与冷热存储分层，固化静态前缀以榨干 KV Cache 命中率，结合滑动/摘要压缩（Compaction）与 Working / Episodic / Semantic 分级记忆检索。 |
| **容器虚拟化、异步调度与并发控制** | **Coding Agent 沙盒运行时（Agent Infra）与多智能体并发协同** | 为“代码作为通用动作空间”提供安全进程/容器沙盒隔离，管理异步交互观察流，并通过任务板（Task Board）与上下文隔离规避多智能体状态踩踏。 |
| **可观测性、回归压测与稳定性护栏** | **Trace 全链路追踪、Trajectory 量化评测与持续进化门禁** | 构建 Token/耗时/工具调用火焰图追踪，落地基于真实轨迹回放（SWE-bench / GAIA / BFCL 范式）与 LLM-as-a-Judge 的自动化防劣化流水线。 |

---

## 三、“四源合一、去重互补”全景学习框架与路线图

本仓库将四部高口碑核心资料按**“底层模型 -> 顶层设计原理 -> 原生代码拆解 -> 框架与综合实战”**编织为一张严密的去重互补知识网：

| 核心资料来源 | 在本学习框架中的角色定位 | 去重与互补使用策略 |
| :--- | :--- | :--- |
| **《Build a Large Language Model (From Scratch)》** | **底座层**：大模型微观结构与训练闭环 | 直接替代所有 Agent 书籍中浅层重复的 Transformer / LLM 科普导论，亲手写透张量、Attention 与 SFT。 |
| **[`bojieli/ai-agent-book`](https://github.com/bojieli/ai-agent-book)**<br>*《深入理解 AI Agent：设计原理与工程实践》* | **架构总纲**：`Model + Harness` 系统方法论（10 章体系） | 作为每个模块的**架构设计第一视角**，重点吸收其 Context Engineering、Agent Skills、Coding Agent、交互空间扩展、评估与持续进化理论体系。 |
| **[`datawhalechina/how-agentic`](https://github.com/datawhalechina/how-agentic)**<br>*《从零开始设计智能体》* | **机制实验线**：零黑盒框架原生 Python 实验（上篇 4 章 + 下篇 6 专题） | 与 `ai-agent-book` 形成“理论 <-> 代码实验”一一印证，重点跑通其原生 Loop、Harness 封装、KV/前缀缓存命中实验、Task Board 协同与沙盒 Infra。 |
| **[`datawhalechina/Hello-Agents`](https://github.com/datawhalechina/Hello-Agents)**<br>*《从零开始构建智能体》* | **生态与全栈线**：经典范式、主流框架、协议与大型综合项目（16 章体系） | 补齐三大经典范式横向手写对比、主流框架（LangGraph/AgentScope/AutoGen）源码实践、MCP/A2A/ANP 协议、BFCL/GAIA 评估器及 DeepResearch 全栈复现。 |

---

### Stage 1：大模型底座祛魅与微调边界（LLM Internals & Post-Training Boundary）
> **核心产出目录**：[`llm-from-scratch/`](./llm-from-scratch/) | **算力环境**：根目录 `/.venv`（Apple Silicon PyTorch MPS 加速）

- [ ] **分词与张量流水线**：手敲 BPE 分词（`tiktoken`）与滑动窗口 `Dataset` / `DataLoader`（*LLM-Scratch Ch1-Ch2*）
- [ ] **注意力机制与 KV Cache 物理直觉**：从零实现 Causal Self-Attention 与 Multi-Head Attention，推导 Prefill / Decode 阶段计算访存特征与 KV Cache 复用原理（*LLM-Scratch Ch3* + *ai-agent-book Ch2 KV Cache 节*）
- [ ] **手搓 GPT-2 主干架构**：拼装 LayerNorm、GELU、FeedForward、Residual Stream 与自回归生成解码器（*LLM-Scratch Ch4*）
- [ ] **预训练循环与官方权重挂载**：编写交叉熵损失与学习率调度，加载 OpenAI 公开 GPT-2 权重验证手写架构零误差对齐（*LLM-Scratch Ch5*）
- [ ] **指令微调（SFT）实战与架构边界总结**：完成分类微调与指令微调实验，输出《Prompt / Context / Harness vs Fine-tuning 决策边界》笔记（*LLM-Scratch Ch6-Ch7* -> [`notes/`](./notes/)）

---

### Stage 2：Model + Harness 底座、上下文工程与记忆架构（Core Loop, Context & Memory）
> **核心产出目录**：[`agent-labs/`](./agent-labs/) | **方法**：以 `ai-agent-book` Ch1-Ch3 建立顶层设计观，用 `how-agentic` Ch1-Ch4 与 `Hello-Agents` Ch4 手敲落地。

- [ ] **`Model + Harness` 架构分工与原生 Agent Loop**：精读 `Agent = LLM + Context + Tools` 闭环原理（*ai-agent-book Ch1*），跑通并拆解零框架原生行动循环（*how-agentic Ch1*）
- [ ] **三大经典推理范式纯手写对比**：在 `agent-labs/01-minimal-agent-loop` 中手写实现 **ReAct**、**Plan-and-Solve** 与 **Reflection**，量化对比延迟、Token 消耗与容错边界（*Hello-Agents Ch4*）
- [ ] **Tool Harness 约束与错误自愈**：实现工具输入输出 Schema 强校验、超时隔离、Sidecar/规则安全拦截与结构化报错回传自愈（*how-agentic Ch2* + *ai-agent-book Ch1/Ch4* -> `agent-labs/02-tool-harness`）
- [ ] **Context Engineering、Agent Skills 与前缀缓存优化**：精读上下文能力上限与 Skills 按需加载设计（*ai-agent-book Ch2* + *Hello-Agents Ch9*），复现 Token 长度管理、多轮上下文压缩（Compaction）与 Prefix Cache 命中率验证实验（*how-agentic Ch3* -> `agent-labs/03-context-engineering`）
- [ ] **跨会话用户记忆与知识检索架构**：系统掌握分级记忆、RAG、结构化索引与知识图谱取舍（*ai-agent-book Ch3*），完成长期记忆读写、检索噪声抑制与时间衰减权衡实验（*how-agentic Ch4-Ch5* + *Hello-Agents Ch8* -> `agent-labs/04-memory-hierarchy`）

---

### Stage 3：MCP 协议、Coding Agent、动作空间扩展与多智能体协同（Tools, Coding Agent & Multi-Agent）
> **核心产出目录**：[`agent-labs/`](./agent-labs/)、[`projects/`](./projects/)、[`notes/`](./notes/)

- [ ] **工具生态与智能体通信协议（MCP / A2A / ANP）**：深入理解感知/执行适配器与 MCP 协议设计（*ai-agent-book Ch4* + *Hello-Agents Ch10*），手写自定义 MCP Server/Client（Stdio & Streamable HTTP）（-> `agent-labs/05-mcp-and-a2a`）
- [ ] **Coding Agent 与交互动作空间扩展**：精读“代码作为通用动作空间”与完整 Coding Agent Harness 实现（*ai-agent-book Ch5*），拓展异步交互、多模态与 Computer Use / GUI 观察动作空间设计（*ai-agent-book Ch6*；对照 *how-agentic Ch9* 交互环境）
- [ ] **主流框架源码拆解与自研轻量框架对标**：横向剖析 LangGraph、AgentScope、AutoGen、CAMEL 的状态图与消息抽象（*Hello-Agents Ch6-Ch7* -> [`notes/`](./notes/)）
- [ ] **多智能体协作架构（Multi-Agent）**：研究多 Agent 上下文共享 vs 隔离策略（*ai-agent-book Ch10*），实战基于任务板（Task Board）的多智能体任务认领与并发冲突消解（*how-agentic Ch6*）
- [ ] 🏆 **旗舰里程碑项目 1 — `mini-coding-harness`（生产向轻量级 Coding Agent & MCP Runtime）**（沉淀至 [`projects/`](./projects/)）：
  - 基于原生 Python 从零实现 `Model + Harness` 架构的终端 Coding Agent；
  - 支持文件检索/增量补丁编辑、受控命令执行、Agent Skills 动态挂载与 MCP 工具接入；
  - 内置 Prefix-Cache 友好的上下文自动压缩（Auto-Compaction）与高危命令 HITL 审批门禁。

---

### Stage 4：Agent Infra、量化评估、持续进化与后训练闭环（Infra, Eval, Evolution & Post-Training）
> **核心产出目录**：[`projects/`](./projects/)、[`agent-labs/`](./agent-labs/)

- [ ] **Agent Infra 与安全隔离沙盒**：构建基于容器/受限进程的代码与工具安全执行沙盒，实践高并发沙盒池生命周期管理（*how-agentic Ch10* -> `agent-labs/06-sandbox-and-eval`）
- [ ] **Agent 量化评估体系（Evaluating Agents）**：系统掌握任务成功率、轨迹质量与主流基准（SWE-bench / GAIA / OSWorld / BFCL），实现 AST 匹配 + Trajectory LLM-as-a-Judge 评估器（*ai-agent-book Ch7* + *Hello-Agents Ch12*）
- [ ] **持续进化智能体（Self-Evolving Agents）**：剖析运行经验驱动的“知识、指令、程序、参数”四类更新机制与安全上线门禁（*ai-agent-book Ch9* + *how-agentic Ch7*）
- [ ] **模型后训练与 Agentic-RL 实战**：打通面向 Agent 的 SFT、奖励设计与强化学习（GRPO 等多步工具调用训练）全流程（*ai-agent-book Ch8* + *Hello-Agents Ch11* + *how-agentic Ch8*）
- [ ] **全栈复杂系统复盘（DeepResearch）与旗舰里程碑项目 2 — `durable-agent-eval`**：
  - 复盘 DeepResearch 异步流式深度研究架构（*Hello-Agents Ch14*）；
  - 在 [`projects/`](./projects/) 构建带**事件溯源 Checkpointing、时间旅行重放（Trajectory Replay）、多 Agent 上下文隔离编排与自动化防劣化回归评测**的生产级 Agent 运行时引擎。

---

## 四、仓库目录导航与 `uv` 环境快速启动速查

### 1. 仓库目录结构

```text
Agent-Native/
├── .env.example              # 兼容百炼 DashScope(Qwen) / DeepSeek / ModelScope / OpenAI 配置模板
├── .python-version           # 锁定 Python 3.12（兼顾 AI 生态预编译 Wheel 与现代语法特性）
├── pyproject.toml            # 主仓库核心依赖声明（PyTorch MPS / tiktoken / OpenAI / JupyterLab）
├── llm-from-scratch/         # [原创] 《Build a Large Language Model (From Scratch)》手搓 GPT-2 代码与实验
├── agent-labs/               # [原创] 零黑盒框架手敲 Loop / Harness / Context / Memory / MCP / Sandbox 核心原语
├── projects/                 # [原创] 自研生产级架构作品集（mini-coding-harness / durable-agent-eval）
├── notes/                    # [原创] 读书与架构笔记、主流框架源码拆解、核心论文精读
└── repos/                    # [Git Submodules] 三大开源学习仓库（已配置 ignore = dirty 隔离本地环境）
    ├── ai-agent-book/        # 李博杰《深入理解 AI Agent：设计原理与工程实践》开源书稿与资源
    ├── how-agentic/          # Datawhale《从零开始设计智能体》源码与分章独立实验库
    └── Hello-Agents/         # Datawhale《从零开始构建智能体》源码与综合案例库
```

> **隐私与版权声明**：本地参考电子书与个人内部资料均已通过 `.gitignore` 严格拦截隔离，不纳入版本控制。

---

### 2. 克隆与子模块初始化

```bash
# 首次克隆（连同三个学习子模块一并拉取）
git clone --recurse-submodules https://github.com/Wu-yikun/Agent-Native.git
cd Agent-Native

# 若已普通克隆，补充初始化或更新全部子模块
git submodule update --init --recursive
```

---

### 3. `uv` + Python 3.12 多环境隔离启动速查（Apple Silicon 最佳实践）

为避免不同实验项目的依赖版本冲突，本仓库全程采用 **[`uv`](https://docs.astral.sh/uv/) + 显式指定 `--python 3.12`** 管理隔离的虚拟环境：

#### ① 根目录主环境（手搓 LLM + 原创 `agent-labs` / `projects`）
```bash
# 1. 同步主环境（自动创建 /.venv 并安装 PyTorch / tiktoken / JupyterLab / OpenAI SDK）
uv sync --python 3.12

# 2. 复制环境变量并填入 DashScope / DeepSeek / OpenAI API Key
cp .env.example .env

# 3. 验证 Python 3.12 与 Apple Silicon GPU (MPS) 硬件加速状态
uv run --python 3.12 python -c "import sys, torch; print('Python:', sys.version.split()[0], '| PyTorch:', torch.__version__, '| MPS:', torch.backends.mps.is_available())"

# 4. 启动 JupyterLab 进行手搓 GPT-2 或 Agent 原语实验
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
# 以第 1 章（认识智能体 / 原生 Agent Loop）为例：
cd repos/how-agentic/code/chapter01

# 创建 Python 3.12 虚拟环境并安装该章锁定依赖树（或 uv >= 0.12.23 直接 uv sync --locked --python 3.12）
uv venv --python 3.12 .venv
uv pip install --python .venv/bin/python -r requirements-lock.txt

# 配置该章环境变量（填入 BOOK_BASE_URL / BOOK_API_KEY / BOOK_MODEL / TAVILY_API_KEY）后启动
cp .env.example .env
.venv/bin/python -X utf8 travel_assistant/main.py
```

#### ④ `repos/ai-agent-book` 阅读与 111 个配套实验环境
> 本地已通过部分克隆（`--filter=blob:none`）检出全书 10 章中文原稿（`book/chapter1.md` ~ `chapter10.md`），跳过 15 国外语翻译副本；需要运行某章实验代码时可按需秒级检出并按 `--extra chX` 同步依赖：

```bash
cd repos/ai-agent-book

# 1. 按需检出共享库与指定章节实验代码（以第 1 章为例，可替换为 chapter2 ~ chapter10）
git checkout HEAD -- uv.lock agentbook chapter1

# 2. 按章节 extra 同步 Python 3.12 依赖并配置 .env
uv sync --locked --python 3.12 --extra ch1
cp .env.example .env
```

---

## 五、致谢与核心参考

- **大模型底座**：*Build a Large Language Model (From Scratch)* — Sebastian Raschka
- **Agent 架构原理**：[`bojieli/ai-agent-book`《深入理解 AI Agent：设计原理与工程实践》](https://github.com/bojieli/ai-agent-book) — 李博杰
- **Agent 代码实验与全栈教程**：[Datawhale `how-agentic`《从零开始设计智能体》](https://github.com/datawhalechina/how-agentic) · [Datawhale `Hello-Agents`《从零开始构建智能体》](https://github.com/datawhalechina/Hello-Agents)
- **开放协议**：[Model Context Protocol (MCP)](https://modelcontextprotocol.io/) · [A2A Protocol](https://github.com/google/A2A)
