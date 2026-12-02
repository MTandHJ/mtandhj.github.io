---
date: "2026-12-02"
draft: false
title: "FORGE: Forming Semantic Identifiers for Generative Retrieval in Industrial Datasets"
description: "FORGE, 商品协同关系与末层碰撞对生成式检索的影响, 以及 SID 质量的离线评估"
author: MTandHJ
tags:
  - Paper
  - Generative
  - Retrieval
  - Evaluation
  - Empirical
  - KDD
  - 2026
pinned: false
---

## 研究背景

- (**Semantic ID**) 生成式检索将商品编码为多级 Semantic ID (SID), 再根据用户历史逐位生成目标商品的 SID. 显然 SID 的构建质量直接决定了下游任务上的表现 (例如 HitRate, NDCG 等指标).

- (**SID benchmark**) 过往的数据集在评估 SID 质量方面存在不足: 1. 训练集测试集的划分存在数据泄露问题; 2. 商品信息不够充分, 难以充分评估 SID 构建方法.


## 核心思想

### AL-GR 数据集

- (**数据规模**) AL-GR 覆盖淘宝推荐和搜索两个场景, 包含 1.31 亿用户、2.51 亿件商品和 140 亿次交互. 作者连续 10 天每天抽取 4000 万条行为序列, 按时间分为 4 天、3 天、3 天三个训练阶段, 每个阶段从次日另取 10 万条样本评估.

- (**行为序列**) 每条样本对应一次页面展示. 输入是进入该页面前的商品交互序列 (最多 100 件), 搜索场景还包含查询词. 训练时预测当前页面上第一件被点击的商品, 评估时将该页面上所有发生交互的商品作为目标:

    | 场景 | 历史商品 action_seq | 查询词 query | 目标商品 target_item |
    | --- | --- | --- | --- |
    | 推荐训练 | …, 895390654577, 895382438483, 844457291108 | 空 | 835905354006 |
    | 搜索训练 | …, 940280943038, 918448888947, 792039516661 | Fullerene Serum (富勒烯精华) | 762971121687 |

- (**商品信息**) 公开数据按匿名商品 ID 关联. 以下分别节选标题、三级 SID 和图文向量文件, 每段保留表头和一条实际记录. 向量只展示 Base64 字符串的开头.

    ```text
    # item_title.csv
    base62_string,title
    Tp2BF,运动裤 长裤

    # sid_final.csv
    item_id,codebook_lv1,codebook_lv2,codebook_lv3
    Rfryh,2278,3472,14

    # final_feature/part_0.csv
    base62_string,feature
    LqTMh,7fXuPPgb7TsOT689ryVkvahXyr3zAmw9…
    ```

    - **标题.** 作者用命名实体识别 (NER) 提取品类、属性等词, 保留简短的商品描述. [标题 CSV](https://huggingface.co/datasets/AL-GR/Item-Info/resolve/main/item_title.csv)
    - **SID.** 每行给出一件商品的三个码字. 用 `item_id` 与其他文件中的 `base62_string` 按字符串匹配. [Base 映射](https://huggingface.co/datasets/AL-GR/Item-SID/resolve/main/sid_base.csv) / [Final 映射](https://huggingface.co/datasets/AL-GR/Item-SID/resolve/main/sid_final.csv)
    - **图文向量.** 用 `np.frombuffer(base64.b64decode(feature), dtype=np.float32)` 将完整的 `feature` 还原为 512 维向量. [Base 向量](https://huggingface.co/datasets/AL-GR/Item-EMB/tree/main/base_feature) / [Final 向量](https://huggingface.co/datasets/AL-GR/Item-EMB/tree/main/final_feature)
    - **协同关系.** 对比学习样本包中的 `pairs` 保存共现商品对, `itemEncID` 将商品 ID 映射到向量矩阵 `embeds` 的行号. [共现样本 NPZ](https://huggingface.co/datasets/AL-GR/Item-EMB/resolve/main/contrastive_data_mask.npz)

- (**已处理数据 (Base / Final / Tiny)**) Base 和 Final 对应两种 SID 编码方案, Tiny 是使用 Final 编码的抽样版. 三者都提供按 `system`、`user`、`answer` 整理好的训练样本.

    | 版本 | 数据规模 | 商品编码 | 下载 |
    | --- | --- | --- | --- |
    | Base | 全量 | 基础版 SID. 使用少量商品共现信息, 按相似度分配末位码字, 每个完整 SID 最多容纳 25 件商品. | [AL-GR](https://huggingface.co/datasets/AL-GR/AL-GR/tree/main) |
    | Final | 全量 | 改进版 SID. 加入更丰富的共现关系及类目、卖家等信息, 用 Random-5 在同一前缀下轮流分配末位码字. | [AL-GR-v1](https://huggingface.co/datasets/AL-GR/AL-GR-v1/tree/main) |
    | Tiny | 抽样, 约 4000 万条训练样本 | 训练集和测试集均使用 Final SID. 用随包的 Base 映射替换原始行为序列中的商品 ID, 即可在同一批样本上比较两种编码. | [AL-GR-Tiny](https://huggingface.co/datasets/AL-GR/AL-GR-Tiny/tree/main) |


### SID 的构建与评估

![20261202125720](https://raw.githubusercontent.com/MTandHJ/blog_source/master/images/20261202125720.png)

- (**商品表示**) 文本和图片描述商品本身, 用户行为则反映哪些商品经常被一起浏览或购买. FORGE 用 Q-Former 融合文本与图像特征, 再从商品共现表中取正样本, 以同一批次中的其他商品为负样本, 通过对比学习拉近共现商品的表示. 这样, 后续量化时分到相近编码的商品也能反映用户的行为偏好.

- (**残差量化**) 默认采用 [RQ-VAE](/posts/rq-vae/) 将商品表示逐层量化为 $(c_1,c_2,c_3)$, 每层有 8192 个码字. 第一层编码商品的整体特征, 后两层依次编码上一层留下的残差. 作者也比较了 RQ-Kmeans 和 OPQ, 两者的召回效果与基础版 RQ-VAE 接近.

- (**末层碰撞处理**) 固定前缀 $(c_1,c_2)$ 后, **最后一个码字既可以保留细粒度语义, 也可以用来分散挤在同一 SID 下的商品**. 作者比较了两种分配方式:

    - **KNN-5.** 按末层码字与残差的距离依次尝试. 若某个完整 SID 已分配给 5 件商品, 就尝试下一个最近的码字.
    - **Random-5.** 同一前缀下的商品按进入顺序轮流领取末位码字 $0,1,2,\ldots$, 用完一轮再从头分配. 前两位保留量化得到的语义, 末位用于区分组内商品.

    在 AL-GR 第一阶段, 未处理碰撞时 HR@20 为 2.96%, KNN-5 为 4.18%, Random-5 为 4.67% (Table 7). 在这组实验中, 将同一前缀下的商品分配得更均匀, 比继续按残差相似度选择末位更有利于召回.

![20261202125835](https://raw.githubusercontent.com/MTandHJ/blog_source/master/images/20261202125835.png)

- (**SID 质量评估**) 两个指标分别对应量化前后的两个环节, 都可以在训练下游模型之前计算.

    - **Embedding HitRate.** 用量化前的商品向量做 item-to-item 检索. 例如, 历史商品 $i$ 与候选商品 $j$ 的相似度可取向量内积 $\bm h_i^\top\bm h_j$. 按单目标样本写, 设 $R_q^K$ 是根据第 $q$ 条历史序列召回的前 $K$ 件商品, $t_q$ 是该样本的目标商品, 则 $Q$ 条样本的命中率为

        $$
        \mathrm{EmbeddingHitRate}@K = \frac{1}{Q}\sum_{q=1}^{Q}\mathbf{1}\!\left[t_q\in R_q^K\right].
        $$

        目标进入前 $K$ 名就记 1, 否则记 0. 该值越高, 说明向量近邻越容易找回用户后续交互的商品.

    - **Gini 系数.** 将每个完整 SID 对应的商品数从小到大排列为 $a_{(1)},\ldots,a_{(N)}$. 商品数最少的前 $r$ 个 SID 占全部 SID 的比例为 $r/N$, 它们容纳的商品占比记为 $L(r)$. 原文式 (5)–(7) 可合写为

        $$
        L(r)=\frac{\sum_{j=1}^{r}a_{(j)}}{\sum_{j=1}^{N}a_{(j)}}, \qquad G=\frac{2}{N}\sum_{r=1}^{N}\left(\frac{r}{N}-L(r)\right).
        $$

        若各 SID 的商品数相等, 则 $L(r)=r/N$, $G=0$. 商品越集中在少数 SID 上, $G$ 越高. 论文定义中的 $N$ 包含所有可能的完整 SID, 作者公开的计算脚本只统计实际分配过商品的 SID. [Gini 计算脚本](https://github.com/selous123/al_sid/blob/main/SID_generation/scripts/gini_coefficient.md)

    Figure 3 中, 改变商品特征时, Embedding HitRate 较高的方案通常有较高的下游 HR@500. 改变碰撞处理策略时, Gini 较低的方案通常有较高的 HR@500.

## 关键洞察

- (**语义保真度**) RQ-Kmeans 比基础版 RQ-VAE 更好地保留了原始多模态特征, 但在 AL-GR 第一阶段, 两者的 HR@20 分别为 3.42% 和 3.61%. 相比特征重建质量, Embedding HitRate 更直接地考察了推荐需要的关系, 即一个商品的近邻能否召回用户感兴趣的其他商品.

- (**线上收益**) 最终方案增加了商品共现数据及类目、卖家等侧信息, 并采用 Random-5 处理碰撞. 在淘宝首页“猜你喜欢”的 7 天 A/B 实验中, 相对基础方案, 召回命中率提升 10.02%, 成交笔数提升 0.35%.

## 继往开来

- FORGE 与 [SID-Repro](/posts/sid-repro/) 考察了不同粒度的均衡性. SID-Repro 发现第一层码字使用得更均匀, 下游推荐未必改善. FORGE 固定前两层, 分散的是**完整 SID** 下的商品. 两者的区别在于, 每个粗粒度分支即使容纳了相近数量的商品, 分支内部仍可能有大量商品挤在同一个末位码字上.

## 参考文献

<ol class="reference">
  <li>
    Fu K., Zhang T., Xiao S., Wang Z., Zhang X., Zhang C., Yan Y., Zheng J., Kong X., Zhang S., Kuang K. and Jiang Y.
    <u>FORGE: Forming Semantic Identifiers for Generative Retrieval in Industrial Datasets.</u>
    <i>KDD</i>, 2026.
    <a href="https://arxiv.org/pdf/2509.20904v3" style="color: #007acc; font-weight: bold; text-decoration: none;">[PDF]</a>
    <a href="https://github.com/selous123/al_sid" style="color: #007acc; font-weight: bold; text-decoration: none;">[Code]</a>
    <a href="https://huggingface.co/AL-GR" style="color: #007acc; font-weight: bold; text-decoration: none;">[Data]</a>
  </li>
  <li>
    Lee D., Kim C., Kim S., Cho M. and Han W.
    <u>Autoregressive Image Generation using Residual Quantization.</u>
    <i>CVPR</i>, 2022.
    <a href="https://arxiv.org/pdf/2203.01941" style="color: #007acc; font-weight: bold; text-decoration: none;">[PDF]</a>
  </li>
  <li>
    Chen Y., Fu J., Zhao J., Zhao Y. and Ren Z.
    <u>What Makes a Good Semantic ID for Generative Recommendation? A Reproducibility Study.</u>
    <i>arXiv</i>, 2026.
    <a href="https://arxiv.org/pdf/2609.24430v1" style="color: #007acc; font-weight: bold; text-decoration: none;">[PDF]</a>
  </li>
</ol>
