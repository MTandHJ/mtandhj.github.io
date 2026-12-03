---
date: "2026-12-01"
draft: false
title: "What Can Transformers Learn In-Context? A Case Study of Simple Function Classes"
description: "Transformer 可以成为 few-shot 函数逼近器"
author: MTandHJ
tags:
  - Paper
  - In-Context Learning
  - Generalization
  - Empirical
  - NeurIPS
  - 2022
pinned: false
---

## 研究背景

- (**In-Context Learning**) 给语言模型几组法英词对, 再输入一个法语单词, 模型就能续写对应的英语翻译. 大模型所展现出来的 few-shot 能力令人惊叹, 但翻译本身是预训练中常见的任务, prompt 几组词的实例或许只是起到了指定翻译方向的作用. 大模型究竟能通过 prompt 适配一个下游任务到什么程度值得进一步探讨.

- (**合成数据验证**) 为了避免其他因素的干扰, 最能直接验证 ICL 能力方式就是采取合成数据.


## 核心思想

![20261201173905](https://raw.githubusercontent.com/MTandHJ/blog_source/master/images/20261201173905.png)

- (**函数逼近器**) 作者探究大模型能不能仅凭借 prompt 中的 $(x, y)$ (变量-值) 对, 就能自适应地拟合其背后的函数, 从而成为一个万能的函数逼近器. 以线性函数 $f_{\bm{w}}(\bm{x}) = \bm{w}^{\top}\bm{x}$ 为例, $\bm{x} \in \mathbb{R}^d$ 是输入, $\bm{w} \in \mathbb{R}^d$ 决定各维的系数. 作者希望仅仅通过 $k$ 个函数对 $\{(\bm{x}, f_{\bm{w}}(\bm{x}))\}$ 作为 context 进行函数值的预测

  $$
  \underbrace{[(\bm{x}_1, y_1), (\bm{x}_2, y_2), \ldots, (\bm{x}_k, y_k), (\bm{x}_{test}, )]}_{\text{prompt}} \longrightarrow y_{test}.
  $$

- (**训练目标**) 对同一个函数 $f$, 随机抽取输入 $\bm{x}_1,\ldots,\bm{x}_{k+1}$, 计算 $y_i = f(\bm{x}_i)$, 将输入与输出交替送入从头训练的 GPT-2 架构. 读到第 $i+1$ 个输入时, Transformer $M_\theta$ 已经看到前 $i$ 组示例, 对其函数值的预测为

    $$
    \hat y_{i+1} = M_\theta(\bm{x}_1,y_1,\ldots,\bm{x}_i,y_i,\bm{x}_{i+1}), \qquad i = 0,\ldots,k.
    $$

    训练时对所有输入位置的**平方误差**取平均, 跨 prompt 更新模型参数 $\theta$. 测试时固定 $\theta$, 给出新函数的 $k$ 组示例和一个查询输入, 一次前向传播得到预测值.

- (**最小范数最小二乘**) 在线性实验中, $\bm{w}$ 和各个输入独立采自标准高斯分布. 假设 $d = 2$, 唯一的示例是 $(1,0) \mapsto 3$, 那么第一个系数已确定为 3, 第二个系数的条件均值仍为 0. 对查询 $(a,b)$, 平方误差下的最优预测是 $3a$. 若再观察到 $(0,1) \mapsto -2$, 最优预测就变为 $3a-2b$. 一般地, $k$ 个示例只能确定 $\bm{w}$ 在这 $k$ 个输入张成的子空间上的投影. **最小范数最小二乘解恰好等于这个投影**, 因而可以用它衡量 Transformer 对已有示例的利用程度.

![20261201173936](https://raw.githubusercontent.com/MTandHJ/blog_source/master/images/20261201173936.png)

- (**经验结果**) 如上图所示, Transformer (蓝线) 仅凭实例几乎最小二乘解 (橙线) 相媲美了, 反映其强大的 ICL 能力.

![20261201175024](https://raw.githubusercontent.com/MTandHJ/blog_source/master/images/20261201175024.png)

- (**复杂函数**) 作者进一步在稀疏, 加噪, 非线性函数 (两层 ReLU 网络) 上进行了测试, Transformer 的 ICL 依旧让人叹为观止.


## 关键洞察

- (**输入匹配**) 为了处理连续输入向量 $\bm{x} \in \mathbb{R}^d$ 和函数值 $y \in \mathbb{R}^1$, 作者通过如下方式将其转换为固定维度的 embedding:

  $$
  \begin{align*}
  \bm{x} \in \mathbb{R}^d \rightarrow \mathbf{W}\bm{x} \in \mathbb{R}^{p}, 
  \quad y \in \mathbb{R}^1 \rightarrow [y, \underbrace{0, \ldots, 0}_{d-1}] \rightarrow \mathbf{W}[y, 0, \ldots, 0]^\top \in \mathbb{R}^{p}, 
  \quad \mathbf{W} \in \mathbb{R}^{p \times d}.
  \end{align*}
  $$

- (**Double Descent Error**) 上图的 noisy linear regression 中出现了有趣的 double descent error 现象, 此现象通常出现在模型 (持续) 训练当中. 这个现象似乎也暗示了, Transformer 的 ICL 能力本质或许就是一种隐式的梯度下降.

## 继往开来

- 自从 GPT3 揭示了大模型的 In-Context Learning 能力, 有很多工作尝试探究其背后的机理, 不论是贝叶斯推断角度亦或是梯度下降角度, 都让人耳目一新.

## 参考文献

<ol class="reference">
  <li>
    Garg S., Tsipras D., Liang P. and Valiant G.
    <u>What Can Transformers Learn In-Context? A Case Study of Simple Function Classes.</u>
    <i>NeurIPS</i>, 2022.
    <a href="https://arxiv.org/pdf/2208.01066v3" style="color: #007acc; font-weight: bold; text-decoration: none;">[PDF]</a>
    <a href="https://github.com/dtsip/in-context-learning" style="color: #007acc; font-weight: bold; text-decoration: none;">[Code]</a>
  </li>
</ol>
