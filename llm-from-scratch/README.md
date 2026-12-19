# `llm-from-scratch` — 大模型底座手搓与微调边界实验

本目录用于存放阅读与复现 **《Build a Large Language Model (From Scratch)》**（Sebastian Raschka）的全流程手敲代码、实验记录与 Apple Silicon (`MPS`) 性能调优脚本。

## 核心目标

拒绝把 LLM 当作纯黑盒 API。通过从零手搓 GPT-2 架构与训练闭环，在代码与张量维度彻底搞懂：
- **Tokenization & Sliding Window**：BPE 分词（`tiktoken`）、上下文窗口切分与 Batch DataLoader 构建。
- **Attention & KV Cache 物理本质**：Causal Self-Attention、Multi-Head Attention 的矩阵运算细节，理解为何推理阶段存在 Prefill / Decode 分离以及 Prefix Caching 在 Agent 多轮循环中的成本决定性作用。
- **GPT-2 完整主干构建**：LayerNorm、GELU、Residual Stream、参数量估算与显存占用分析。
- **Pretraining & OpenAI 权重挂载**：交叉熵 Loss、学习率 Warmup + Cosine Decay、加载公开 GPT-2 预训练权重验证架构正确性。
- **Fine-tuning 边界祛魅**：分类微调与指令微调（Instruction SFT）实战，建立工程决策直觉——**什么时候该改 Prompt / Context / Harness，什么时候才需要 SFT / Agentic-RL**。

## 规划目录结构

```text
llm-from-scratch/
├── ch02_tokenization_dataloader/   # BPE 分词、滑动窗口采样与 PyTorch Dataset
├── ch03_attention_mechanisms/      # Causal Attention、Multi-Head Attention 与 KV Cache 实验
├── ch04_gpt_architecture/          # 从零拼装 GPT-2 模型主干与前向生成循环
├── ch05_pretraining_and_weights/   # 预训练 Loop、Loss 监控与官方权重映射加载
├── ch06_classification_finetune/   # 文本分类任务微调实验
└── ch07_instruction_finetune/      # 指令微调（Alpaca 格式）与推理评测
```

## 运行方式

统一使用仓库根目录的 Python 3.12 + PyTorch MPS 环境：

```bash
# 在仓库根目录启动 JupyterLab 或运行单章脚本
uv run --python 3.12 jupyter lab
```
