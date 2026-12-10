---
date: "2026-11-12"
draft: false
title: "Test-Time Training with Self-Supervision for Generalization under Distribution Shifts"
description: "TTT, 利用测试样本的自监督信号更新共享特征, 适应未知的分布变化"
author: MTandHJ
tags:
  - Paper
  - Generalization
  - Multi-Task
  - Rotation
  - Empirical
  - ICML
  - 2020
pinned: false
---

## 研究背景

- (**分布偏移**) 常规监督学习在训练集上学习参数, 测试时固定参数进行预测. 但测试图像可能出现噪声、模糊, 或来自不同的采集环境. 即使类别不变, 训练时学到的特征也可能不再适用. 例如, CIFAR-10.1 尽量复现 CIFAR-10 的采集流程, 本文分类模型的错误率仍从原测试集上的 8.9% 上升到 17.4%.

- (**测试数据的利用**) 训练时的数据增强和鲁棒学习主要改善一个固定模型; 无监督域适应通常要求训练时就能获得目标域的无标签数据. 本文考虑目标分布事先未知、测试样本逐个到来的场景: **虽然没有类别标签, 但当前输入本身能否提供调整模型的依据?**

- (**模型与符号**) 主任务是图像分类. $x$ 表示图像, $y$ 表示类别标签, $n$ 为训练样本数. 模型采用共享底层、分离上层的 Y 形结构:
    - $e_{\theta_e}$: 共享特征提取器, 参数为 $\theta_e$;
    - $m_{\theta_m}$: 主任务分支, 根据共享特征预测图像类别;
    - $s_{\theta_s}$: 自监督分支, 根据共享特征预测图像的旋转角度;
    - $\ell_m$ 和 $\ell_s$: 分别为图像分类损失和旋转预测损失.

## 核心思想

- (**旋转预测提供更新信号**) 将图像旋转 $0^\circ,90^\circ,180^\circ,270^\circ$, 并要求模型判断旋转角度. 旋转标签由施加的变换直接给出, 因而测试时也能计算损失. 例如, 即使不知道一张模糊图片中是什么动物, 仍然知道自己将它旋转了多少度. **TTT 利用这一自监督任务更新两个任务共享的特征, 再用更新后的特征完成分类.**

- (**联合训练建立共享表示**) 在训练集上同时优化图像分类与旋转预测:

    $$
    \min_{\theta_e,\theta_m,\theta_s}\frac{1}{n}\sum_{i=1}^{n}\left[\ell_m(x_i,y_i;\theta_e,\theta_m)+\ell_s(x_i;\theta_e,\theta_s)\right].
    $$

    两个损失共同训练 $\theta_e$, 各自的分支分别学习类别判断和旋转判断. 这里 $\ell_s(x_i)$ 已包含旋转图像及其旋转标签的构造. 联合训练让同一套底层特征服务于两个任务, 为测试时通过旋转预测改善分类提供基础.

- (**测试时更新共享特征**) 对一张新图像 $x$, 先构造它的多个增强版本及旋转标签, 再根据旋转损失更新共享参数. 以一次梯度下降为例:

    $$
    \theta_e'=\theta_e-\eta\nabla_{\theta_e}\ell_s(x;\theta_e,\theta_s), \qquad \hat y=\operatorname*{arg\,max}_{c}\left[m_{\theta_m}(e_{\theta_e'}(x))\right]_c.
    $$

    $\eta$ 为学习率, $c$ 为类别索引, $\hat y$ 为最终预测类别. 可以执行多次更新, 然后再分类. 按论文的基本形式, 两个任务分支保持固定, 只调整共享特征提取器. **类别分支虽然不更新, 但它接收的特征发生了变化, 所以类别预测也会改变.**

- (**单样本适应与在线适应**) 两种版本的区别在于是否保留之前的更新:

    | 版本 | 当前样本的参数起点 | 预测后如何处理 |
    | --- | --- | --- |
    | TTT | 始终从训练完成的参数出发 | 丢弃本次更新, 下一张图像重新适应 |
    | TTT-Online | 从上一张图像更新后的参数出发 | 保留更新, 用于后续图像 |

    TTT 只利用当前图像的信息. TTT-Online 则累积已经见过的测试输入所包含的信息, 适用于测试样本来自同一分布或分布逐渐变化的情形. 两者都是先利用当前样本进行自监督更新, 再预测该样本的类别.

- (**自监督更新何时有利**) 旋转预测变好, 不自动等于类别判断变好. 关键在于两个任务希望共享参数沿什么方向改变. 记主任务与自监督任务关于共享参数的梯度为

    $$
    \bm g_m=\nabla_{\theta_e}\ell_m(x,y;\theta_e,\theta_m), \qquad \bm g_s=\nabla_{\theta_e}\ell_s(x;\theta_e,\theta_s).
    $$

    对主任务损失做一阶展开, 自监督更新带来的变化约为:

    $$
    \ell_m(x,y;\theta_e-\eta\bm g_s,\theta_m)-\ell_m(x,y;\theta_e,\theta_m)\approx-\eta\langle\bm g_m,\bm g_s\rangle.
    $$

    **梯度内积为正时, 减小旋转损失的方向也有助于减小分类损失.** 作者在光滑凸损失下给出了一步更新改善主任务的充分条件. 对实际深度网络, Figure 4 统计了 15 种损坏、5 个强度共 75 个测试集: 平均梯度内积与错误率改善的相关系数, 在 TTT 和 TTT-Online 下分别为 0.93 和 0.89. 这里主任务梯度用于事后分析, 实际适应只计算自监督梯度, 无需类别标签.

- 本文提出的 Test-Time Training 和我想象的有些出入, 本文提出的 TTT 有点像是一种另类的 fine-tuning, 只是迫于 "标签" 的缺少而选择的无奈之举.

## 关键洞察

- (**收益来自测试时更新**) 论文除了纯分类基线, 还设置了联合训练后固定参数的基线, 用来区分训练阶段自监督的收益与测试阶段适应的收益. 以下均为错误率 (%), 越低越好:

    | 测试数据 | 仅训练分类 | 联合训练, 测试时固定 | TTT | TTT-Online |
    | --- | ---: | ---: | ---: | ---: |
    | 原始 CIFAR-10 | 8.9 | 8.1 | 7.9 | 8.2 |
    | CIFAR-10-C, Gaussian noise, level 5 | 50.5 | 49.4 | 45.6 | 25.8 |
    | CIFAR-10-C, Pixelation, level 5 | 55.8 | 51.6 | 47.2 | 18.1 |
    | CIFAR-10.1 | 17.4 | 16.7 | 15.9 | — |

    数据来自 Table A2 和 Table 4, 其中 — 表示该表未报告. 严重损坏下, 在线累积适应的收益明显; 对 CIFAR-10.1 中较隐蔽的自然偏移, TTT 相比联合训练改善了 0.8 个百分点. 原始 CIFAR-10 上, 在线更新则略弱于固定的联合训练模型.

- (**辅助任务的选择**) 旋转预测需要利用与类别判断相关的视觉结构. 在视频帧实验中, 飞机图像常带有黑边, 模型可以借黑边判断旋转; 天空中的飞机也可能没有明确的自然朝向. 此时辅助任务要么存在捷径, 要么本身含糊, TTT 在该类别上没有带来提升. 这说明辅助任务应具有明确的监督信号, 且需要依赖对主任务有用的特征.

- (**更新设置与计算成本**) 实验采用 ResNet-26 / ResNet-18. 标准 TTT 对每张图像更新 10 步, TTT-Online 更新 1 步; 测试阶段使用学习率 0.001 的 SGD, 不使用 momentum 和 weight decay. 每一步的 batch 都由当前图像的随机裁剪、水平翻转等增强版本构成. 由于同一 batch 内都是同一图像的变体, 主实验使用 GroupNorm. 测试阶段需要额外的前向与反向计算, 成本随增强样本数和更新步数增加.

## 继往开来

- TTT 将自监督从训练阶段的表示学习工具, 延伸为测试阶段的适应信号: 无标签输入到来后, 模型仍可继续学习, 然后再完成预测. 其核心设计是**共享表示、自监督更新、主任务预测**三者之间的连接.

- 梯度分析进一步明确了辅助任务的评价方向: 除了能否生成标签、能否降低自身损失, 还应关注它对共享参数的更新是否有利于主任务. 这也为设计新的测试时适应目标提供了依据.

## 附录

### 一步更新的下降条件

- 固定两个任务分支, 将关于共享参数的损失简写为 $\ell_m(\theta_e)$ 和 $\ell_s(\theta_e)$. 若 $\ell_m$ 为 $\beta$-光滑函数, 即其梯度变化速度受常数 $\beta$ 控制, 则:

    $$
    \ell_m(\theta_e-\eta\bm g_s)\le\ell_m(\theta_e)-\eta\langle\bm g_m,\bm g_s\rangle+\frac{\beta\eta^2}{2}\|\bm g_s\|_2^2.
    $$

    其中, 负的一阶项体现两个任务方向一致所带来的收益, 正的二阶项限制了步长. 若梯度内积大于 $\epsilon > 0$, 梯度范数不超过 $G$, 取论文 Theorem 1 中的步长 $\eta=\epsilon/(\beta G^2)$, 就能得到:

    $$
    \ell_m(\theta_e-\eta\bm g_s)-\ell_m(\theta_e) < -\frac{\epsilon^2}{2\beta G^2} < 0.
    $$

    原定理还假设主任务损失为凸函数. 上面直接通过光滑性给出这一单步下降关系, 说明小步长如何控制二阶代价; 多步适应则需要继续考察沿途的梯度关系.

## 参考文献

<ol class="reference">
  <li>
    Sun Y., Wang X., Liu Z., Miller J., Efros A. A. and Hardt M.
    <u>Test-Time Training with Self-Supervision for Generalization under Distribution Shifts.</u>
    <i>ICML</i>, 2020.
    <a href="https://arxiv.org/pdf/1909.13231" style="color: #007acc; font-weight: bold; text-decoration: none;">[PDF]</a>
    <a href="https://test-time-training.github.io/" style="color: #007acc; font-weight: bold; text-decoration: none;">[Project]</a>
  </li>
</ol>
