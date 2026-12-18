---
date: 2026-12-18
title: "Propensity Matters: Measuring and Enhancing Balancing for Recommendation"
authors: "Haoxuan Li, Yanghao Xiao, Chunyuan Zheng, Peng Wu, Peng Cui"
venue: "ICML 2023"
---

# Propensity Matters: Measuring and Enhancing Balancing for Recommendation

- [Official paper page](https://proceedings.mlr.press/v202/li23ah.html)
- [Official PDF](https://proceedings.mlr.press/v202/li23ah/li23ah.pdf)
- [Local PDF](../../pdfs/2026-12/2026-12-18-propensity-matters.pdf)

## English Summary

A propensity model can predict which interactions are observed without making the reweighted sample representative of the target population. The paper proposes balanced mean squared error (BMSE) to measure discrepancies between feature means in the inverse-propensity-weighted observations and the full set of user-item pairs. It adds a BMSE term to inverse propensity scoring and doubly robust losses (IPS-V2 and DR-V2), and jointly learns representations for balancing and prediction.

On the PRODUCT benchmark, IPS-V2 increases Recall@50 from 0.849 to 0.895 and NDCG@50 from 0.574 to 0.607 relative to standard IPS (Table 2). These are offline results. Balancing the measured representations does not establish balance on unobserved factors.

## 繁中摘要

傾向模型即使能預測哪些互動會被記錄，也不代表加權後的樣本能代表目標母體。論文提出平衡均方誤差（BMSE），衡量以觀測機率倒數加權後的樣本特徵平均值，與全體使用者－物品配對的特徵平均值有多接近。作者將 BMSE 加入逆傾向加權與雙重穩健損失，形成 IPS-V2 與 DR-V2，並共同學習有助於平衡與預測的表徵。

在 PRODUCT 資料集上，相較於標準 IPS，IPS-V2 的 Recall@50 由 0.849 升至 0.895，NDCG@50 由 0.574 升至 0.607（表 2）。這是離線評估；已衡量的表徵較平衡，不代表未觀測因素也達到平衡。
