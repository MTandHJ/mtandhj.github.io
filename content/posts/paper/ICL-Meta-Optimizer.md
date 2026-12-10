---
date: "2026-12-09"
draft: false
title: "Why Can GPT Learn In-Context? Language Models Secretly Perform Gradient Descent as Meta-Optimizers"
description: "从线性注意力的外积形式理解隐式微调, 比较预训练 GPT 在上下文学习与显式微调下的行为"
author: MTandHJ
tags:
  - Paper
  - In-Context Learning
  - Attention
  - Optimization
  - Empirical
  - ACL
  - 2023
pinned: false
---

## 研究背景

- (**In-Context Learning**) 给语言模型几组法英词对, 再输入一个法语单词, 模型就能续写对应的英语翻译. 大模型所展现出来的 few-shot 能力令人惊叹, 但究竟 ICL 的能力是如何达成依旧缺乏明确的解释.

- (**上下文学习与微调**) 给定一个新的下游任务, 最传统的方式其实是利用梯度下降微调来适配, 本文的猜测是有没有可能大模型的 ICL 能力本身就是隐式地进行梯度下降呢?

## 核心思想

![20261210180405](https://raw.githubusercontent.com/MTandHJ/blog_source/master/images/20261210180405.png)

- (**线性层的梯度更新**) 先看一个线性层 $\bm z_i=\mathbf W\bm x_i$. 对训练样本 $i$, 令 $\bm e_i=-\gamma\nabla_{\bm z_i}\ell_i$, 其中 $\ell_i$ 是该样本的损失, $\gamma$ 是学习率. 由链式法则, 这一步对权重的更新是外积 $\bm e_i\bm x_i^\top$. 将各步更新相加, 对新输入 $\bm x$ 的预测变化可以写成

    $$
    \Delta\mathbf W=\sum_i\bm e_i\bm x_i^\top,\qquad \Delta\mathbf W\bm x=\sum_i\bm e_i(\bm x_i^\top\bm x).
    $$

    同一个结果有两种算法. 左边先把训练样本的贡献累积到权重里, 再乘新输入. 右边先算新输入与每个训练输入的内积, 再对误差信号加权求和. **右边正好是线性注意力的形式**, 其中新输入作 query, 训练输入作 key, 误差信号作 value.

- (**微调 $\mathbf W_V,\mathbf W_K$**) 微调适配在训练时做反向传播, 得到投影矩阵的改变量 $\Delta\mathbf W_V,\Delta\mathbf W_K$. 预测时只输入待分类文本. 将其 token 表示按列排成矩阵 $\mathbf X$, 设 $\bm q$ 为待预测位置的 query,  在相同的线性注意力近似下, 一个头的输出为 (为了方便分析, 作者考虑**线性 attention**):

    $$
    \tilde{\bm h}_{\mathrm{FT}}=(\mathbf W_V+\Delta\mathbf W_V)\mathbf X\mathbf X^\top(\mathbf W_K+\Delta\mathbf W_K)^\top\bm q=(\mathbf W_{\mathrm{ZSL}}+\Delta\mathbf W_{\mathrm{FT}})\bm q.
    $$

    其中 $\mathbf W_{\mathrm{ZSL}}=(\mathbf W_V\mathbf X)(\mathbf W_K\mathbf X)^\top$, $\Delta\mathbf W_{\mathrm{FT}}$ 是微调前后这个有效矩阵的差. 

- (**ICL 的隐式更新**) 回到 GPT 的一个注意力头.  $X$ 为待分类文本中可见的 token, $D$ 为示例中的 token 且各 token 的 key 和 value 分别记为 $\bm k_i,\bm v_i$. 将两组 token 的贡献拆开, 线性注意力输出为:

    $$
    \tilde{\bm h}_{\mathrm{ICL}}=\left(\underbrace{\sum_{j\in X}\bm v_j\bm k_j^\top}_{\mathbf W_{\mathrm{ZSL}}}+\underbrace{\sum_{i\in D}\bm v_i\bm k_i^\top}_{\Delta\mathbf W_{\mathrm{ICL}}}\right)\bm q.
    $$

    因此, Transformer 可以利用数据本身形成对标 $\Delta \mathbf{W}_{\text{FT}}$ 的隐式更新量 $\Delta \mathbf{W}_{\text{ICL}}$. 换言之, Transformer 完全可以把自己训练成一个 `meta-optimizer` 来利用上下文以适配下游任务.


## 参考文献

<ol class="reference">
  <li>
    Dai D., Sun Y., Dong L., Hao Y., Ma S., Sui Z. and Wei F.
    <u>Why Can GPT Learn In-Context? Language Models Secretly Perform Gradient Descent as Meta-Optimizers.</u>
    <i>Findings of ACL</i>, 2023.
    <a href="https://aclanthology.org/2023.findings-acl.247.pdf" style="color: #007acc; font-weight: bold; text-decoration: none;">[PDF]</a>
    <a href="https://aka.ms/icl" style="color: #007acc; font-weight: bold; text-decoration: none;">[Code]</a>
  </li>
  <li>
    von Oswald J., Niklasson E., Randazzo E., Sacramento J., Mordvintsev A., Zhmoginov A. and Vladymyrov M.
    <u>Transformers Learn In-Context by Gradient Descent.</u>
    <i>ICML</i>, 2023.
    <a href="https://proceedings.mlr.press/v202/von-oswald23a/von-oswald23a.pdf" style="color: #007acc; font-weight: bold; text-decoration: none;">[PDF]</a>
  </li>
</ol>
