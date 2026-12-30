---
date: 2026-12-30
title: "Adaptively Learning to Select-Rank in Online Platforms"
authors: "Jingyuan Wang, Perry Dong, Ying Jin, Ruohan Zhan, Zhengyuan Zhou"
venue: "ICML 2024"
---

# Adaptively Learning to Select-Rank in Online Platforms

- [Official paper page](https://proceedings.mlr.press/v235/wang24l.html)
- [Official PDF](https://raw.githubusercontent.com/mlresearch/v235/main/assets/wang24l/wang24l.pdf)
- [Local PDF](../../pdfs/2026-12/2026-12-30-adaptively-learning-to-select-rank.pdf)

## English Summary

The paper studies how to select and order K items from N candidates for each arriving user. Its contextual bandit models responses using both user context and display position. Upper Confidence Ranking (UCR) adds an exploration bonus to each predicted item-position response, then uses maximum-weight matching to construct the slate without enumerating possible rankings. Under the paper's generalized linear response and regularity assumptions, Theorem 4.1 gives a cumulative regret bound scaling as d times the square root of NKT, up to logarithmic factors, for d context features and T rounds.

In simulations and an evaluation using an e-commerce dataset, UCR generally achieved lower regret than greedy maximum likelihood (G-MLE). Figure 2 shows that a small exploration bonus can make UCR perform similarly to G-MLE. The reported gains are relative to that baseline and do not establish a live deployment lift.

## 繁中摘要

這篇論文探討如何為每位到訪的使用者從 N 個候選物品中挑出 K 個並排序。方法以情境式多臂吃角子老虎機建模，同時考慮使用者特徵與物品的展示位置。Upper Confidence Ranking（UCR）為每個物品與位置配對的預測回饋加上探索獎勵，再透過最大權重匹配產生推薦清單，不必列舉所有可能的排序。在廣義線性回饋模型與論文的正則條件下，定理 4.1 給出的累積遺憾值上界，略去對數因子後，隨 d 乘以 NKT 的平方根成長，其中 d 是特徵維度，T 是互動輪數。

在模擬與使用電商資料的評估中，UCR 的遺憾值通常低於貪婪最大概似估計法（G-MLE）。圖 2 顯示，探索獎勵過小時，UCR 的表現可能與 G-MLE 接近。結果反映的是相對於該基準的改善，不能直接推論實際上線後的成效。
