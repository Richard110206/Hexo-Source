---
title: LLM From Scratch
date: 2026-10-22 15:08:13
tags:
  - Agent
  - LLM
archive: true
categories:
  - Agent
---

目前主要跟着这个项目学习：[glm-5.3-flash-from-scratch](https://github.com/vukrosic/glm-5.3-flash-from-scratch)

### 推荐资料

- [LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch)：《Build a Large Language Model (From Scratch)》配套仓库，从零一步步搭 GPT
- [nanoGPT](https://github.com/karpathy/nanoGPT)：Karpathy 的极简 GPT 训练实现，读懂主干架构的最佳参考
- [minbpe](https://github.com/karpathy/minbpe)：Karpathy 的极简 BPE 分词器实现，学 Tokenizer 用
- [train-llm-from-scratch](https://github.com/FareedKhan-dev/train-llm-from-scratch)：在自定义数据集上从零训练 LLM 的完整流程

### 学习路线

1. **Tokenizer**：先弄懂分词（BPE），理解文本是怎么变成 token 的，配合 minbpe 看实现
2. **Embedding → Attention → Transformer**：模型主干这一套，从词嵌入、自注意力机制到 Transformer 整体架构，参考 nanoGPT 和 LLMs-from-scratch
3. **SFT**：在预训练模型的基础上做监督微调
4. **模型后续点**：训练跑通之后，再深入一些模型的改进方向

