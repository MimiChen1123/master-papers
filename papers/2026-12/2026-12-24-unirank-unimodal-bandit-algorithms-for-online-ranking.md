---
date: 2026-12-24
title: "UniRank: Unimodal Bandit Algorithms for Online Ranking"
authors: "Camille-Sovanneary Gauthier, Romaric Gaudel, Elisa Fromont"
venue: "ICML 2022"
---

# UniRank: Unimodal Bandit Algorithms for Online Ranking

- [Official paper page](https://proceedings.mlr.press/v162/gauthier22a.html)
- [Official PDF](https://proceedings.mlr.press/v162/gauthier22a/gauthier22a.pdf)
- [Local PDF](../../pdfs/2026-12/2026-12-24-unirank-unimodal-bandit-algorithms-for-online-ranking.pdf)

## English Summary

UniRank learns to place K of L items in a ranked list from click feedback, where an unclicked item may simply have gone unseen. It groups items whose relative order is unresolved into an ordered partition and uses pairwise click comparisons to explore nearby partitions. The paper shows that a suboptimal partition admits a local comparison that can improve the ranking under its click-model assumptions. When the top K items are strictly ordered and all outrank the remaining candidates, Theorem 5.1 gives cumulative regret of order O((L/Δ) log T), where Δ is a problem-dependent gap. If the best items can tie, the authors discuss a weaker bound with an extra factor of K.

The authors simulate position-based and cascade click behavior using parameters fitted to KDD Cup 2012 and Yandex logs, alongside a synthetic setting. UniRank attains lower regret than TopRank and GRAB in some settings, but the study does not establish a live click-through improvement. The algorithm also does not use user or item context.

## 繁中摘要

UniRank 根據點擊回饋，從 L 個候選物品中選出 K 個並排序；物品未被點擊，可能只是使用者沒有看到。演算法將相對順序尚未確定的物品放入同一群組，維護有順序的分組，並透過兩兩點擊比較探索相鄰分組。在論文的點擊模型假設下，若目前分組並非最佳，便可藉由局部比較找出改善排序的方向。當前 K 名有嚴格順序，且都優於其餘候選時，定理 5.1 給出的累積遺憾值上界為 O((L/Δ) log T)，其中 Δ 是依問題而定的差距；若最佳物品間可能並列，作者討論的較弱上界會多出一個 K 因子。

作者使用 KDD Cup 2012 與 Yandex 日誌估計點擊模型參數，再以位置模型、級聯模型與人工設定模擬使用者互動。UniRank 在部分設定下的累積遺憾值低於 TopRank 和 GRAB，但這些結果並不代表實際上線後的點擊率會提升。演算法也未使用使用者或物品的情境資訊。
