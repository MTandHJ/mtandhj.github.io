---
date: "2026-12-01"
draft: false
title: "Asymmetric Duos: Sidekicks Improve Uncertainty"
description: "Asymmetric Duos, 通过大小模型的加权组合, 以少量额外计算改善预测与不确定性排序"
author: MTandHJ
tags:
  - Paper
  - Ensemble
  - Uncertainty Quantification
  - Lightweight
  - Empirical
  - NeurIPS
  - 2025
pinned: false
---

## 研究背景

- (**不确定性与决策**) 分类模型除了需要回答“这是什么”, 还需要判断“这次预测有多可靠”. 例如, 系统可以自动处理高置信度样本, 将不确定样本交给人工. 这要求模型能够把更可能出错的预测排在前面, 而不只是提高整体准确率.

- (**集成的成本**) Deep Ensemble 独立训练多个模型, 在推理时组合它们的输出, 通常能够改善准确率和不确定性估计. 但在预训练大模型的微调场景中, 两个问题更加突出: 多次微调同一预训练模型所产生的差异较小, 而部署多个大模型的成本很高. 即使只有两个同等规模的模型, 总计算量也约为单模型的两倍.

- (**符号说明**) $x$ 为输入, $y$ 为真实类别, $C$ 为类别数. 大模型 $f_L$ 与小模型 $f_S$ 均输出 $\mathbb R^C$ 中的 logits, 对应概率为 $\operatorname{softmax}(f(x))$. 单模型的预测与不确定性定义为:

    $$
    \hat y(x)=\operatorname*{arg\,max}_{c}f_c(x), \qquad u(x)=1-p_{\hat y(x)}(x).
    $$

    其中 $p_{\hat y(x)}(x)$ 是预测类别的概率. 概率越低, 不确定性 $u(x)$ 越高.

## 核心思想

- (**用小模型补充大模型**) Asymmetric Duos 将一个已有的大模型与一个计算量小得多的 Sidekick 配对, 如 ViT-B 与 ResNet-34. 两者分别在同一任务上训练或微调, 可以采用不同架构, 推理时共同处理每个输入. 小模型独立使用时可能明显更差, 但它仍可能对大模型的部分判断提供不同信息. 因而本文关注的关键问题是: **能否以少量额外计算, 利用这种差异改善大模型的预测, 尤其是判断预测是否可靠的能力?**

- (**加权组合适应模型能力差异**) 大小模型的准确率不对称, 直接等权平均会让较弱模型产生过大的影响. 作者对两个模型的 logits 分别引入可学习的标量系数:

    $$
    \bm z_D(x)=T_Lf_L(x)+T_Sf_S(x), \qquad \bm p_D(x)=\operatorname{softmax}(\bm z_D(x)).
    $$

    $T_L,T_S$ 在一个带标签验证集 $\mathcal D_{\mathrm{val}}$ 上通过最小化负对数似然学习:

    $$
    \min_{T_L,T_S}-\frac{1}{|\mathcal D_{\mathrm{val}}|}\sum_{(x,y)\in\mathcal D_{\mathrm{val}}}\log p_{D,y}(x).
    $$

    两个网络保持固定, 只优化这两个数. 它们对所有输入共用, 推理时也保持固定. 论文将其称为 temperature parameters, 但公式采用的是**乘在 logits 上的系数**, 两者无需相加为 1. 当 Sidekick 较弱时, 加权可以减小它的影响; 当两个模型都能提供有效信息时, 权重可以更接近. Figure 3 显示, 等权组合在大小模型极不均衡时会明显降低准确率; 学习权重则显著缓解了这一问题.

- (**从组合分布得到预测与不确定性**) 标准 Duo 使用组合 logits 预测类别, 再读取该类别的概率:

    $$
    \hat y_D(x)=\operatorname*{arg\,max}_c z_{D,c}(x), \qquad u_D(x)=1-p_{D,\hat y_D(x)}(x).
    $$

    一个直观理解是, 小模型的输出可能改变大模型对某些类别的相对支持. 即使这个变化不足以改变 argmax, 也可以改变预测类别的概率, 从而调整样本之间的置信度排序. **因此, 小模型不必把某个错误答案纠正过来, 也可能帮助系统识别这个答案不够可靠.**

- (**单独验证不确定性排序的改善**) 如果 Duo 的准确率更高, 它的选择性分类表现也可能自然变好. 为分离这两个因素, 作者设计了 UQ Only Duo: 最终类别仍使用大模型的预测 $\hat y_L(x)$, 只用组合分布重新评估这个类别的置信度:

    $$
    \hat y_{\mathrm{UQ}}(x)=\hat y_L(x), \qquad u_{\mathrm{UQ}}(x)=1-p_{D,\hat y_L(x)}(x).
    $$

    此时每个样本的分类结果、对错状态以及整体准确率都不变. Figure 4–6 中, UQ Only 仍能改善正确性识别和选择性分类, 说明收益确实来自**更好地排列哪些预测可靠、哪些预测值得拒绝**, 而不只是分类变准.

- (**额外计算由 Sidekick 控制**) 论文用 FLOPs Balance 衡量组合的额外成本:

    $$
    r=\frac{\operatorname{FLOPs}(f_S)}{\operatorname{FLOPs}(f_L)}, \qquad \operatorname{FLOPs}(\mathrm{Duo})\approx(1+r)\operatorname{FLOPs}(f_L).
    $$

    $r=0.1$ 表示比单独使用大模型多约 10% 的计算. 主实验中, 额外 10%–20% FLOPs 的组合已经能够改善多项指标; 更小的 Sidekick 也可能改善不确定性排序, 即使准确率变化很小.

## 继往开来

- 本文将异构模型集成的重点放在**显著不对称的计算规模与预测能力**上. 核心设计很简单: 单独获得大小模型, 在验证集上学习两个 logit 系数, 推理时组合输出. 它适合已有大模型的微调流程, 不要求联合训练或修改网络结构.

- 更有启发性的结论是, 模型的独立准确率并不能充分衡量其作为辅助模型的价值. Sidekick 即使无法独立胜任任务, 仍可能通过调整置信度排序改善大模型的拒绝决策. UQ Only 实验使这一贡献能够与准确率提升分开观察.

## 参考文献

<ol class="reference">
  <li>
    Zhou T. G., Shelhamer E. and Pleiss G.
    <u>Asymmetric Duos: Sidekicks Improve Uncertainty.</u>
    <i>NeurIPS</i>, 2025.
    <a href="https://arxiv.org/pdf/2505.18636" style="color: #007acc; font-weight: bold; text-decoration: none;">[PDF]</a>
    <a href="https://github.com/timgzhou/asymmetric-duos" style="color: #007acc; font-weight: bold; text-decoration: none;">[Code]</a>
  </li>
  <li>
    Wortsman M., Ilharco G., Gadre S. Y., et al.
    <u>Model Soups: Averaging Weights of Multiple Fine-tuned Models Improves Accuracy without Increasing Inference Time.</u>
    <i>ICML</i>, 2022.
  </li>
</ol>
