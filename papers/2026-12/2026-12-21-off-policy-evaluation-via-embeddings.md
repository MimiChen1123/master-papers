---
date: 2026-12-21
title: "Off-Policy Evaluation for Large Action Spaces via Embeddings"
authors: "Yuta Saito, Thorsten Joachims"
venue: "ICML 2022"
---

# Off-Policy Evaluation for Large Action Spaces via Embeddings

- [Official paper page](https://proceedings.mlr.press/v162/saito22a.html)
- [PDF source (arXiv author version)](https://arxiv.org/pdf/2202.06317)
- [Local PDF](../../pdfs/2026-12/2026-12-21-off-policy-evaluation-via-embeddings.pdf)

## English Summary

Inverse propensity scoring can be noisy when a recommendation policy chooses among many items and the logging policy rarely chose the same ones. Marginalized inverse propensity scoring (MIPS) reweights observed rewards by the ratio of target and logging probabilities for action embeddings rather than individual items. This can reduce variance by pooling evidence across items. The unbiasedness result requires support at the embedding level and assumes that, given the context and embedding, item identity has no further effect on reward.

Synthetic experiments show lower estimation error than ordinary IPS and doubly robust estimators as the action space grows. The authors also test the method on logged clicks for 240 fashion items in the Open Bandit Dataset. Dropping embedding features can improve the bias-variance trade-off, but it can also remove information needed for unbiased estimation.

## 繁中摘要

當推薦策略要從大量物品中挑選，而原本的記錄策略很少選到相同物品時，逆傾向加權的估計可能不穩。邊際化逆傾向加權（MIPS）改用目標策略與記錄策略在物品嵌入上的機率比，而非逐項計算機率比。這能彙整不同物品的資訊以降低變異。無偏性要求日誌涵蓋目標策略會產生的嵌入，且在給定情境與嵌入後，物品身分不再額外影響回饋。

合成實驗顯示，候選數增大時，MIPS 的估計誤差低於標準逆傾向加權與雙重穩健估計。作者也以 Open Bandit Dataset 中 240 項服飾商品的點擊日誌測試。捨棄部分嵌入特徵可能改善偏差與變異的取捨，但也可能移除維持無偏性所需的資訊。
