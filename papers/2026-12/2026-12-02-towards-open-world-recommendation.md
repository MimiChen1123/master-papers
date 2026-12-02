---
date: 2026-12-02
title: "Towards Open-World Recommendation: An Inductive Model-based Collaborative Filtering Approach"
authors: "Qitian Wu, Hengrui Zhang, Xiaofeng Gao, Junchi Yan, Hongyuan Zha"
venue: "ICML 2021"
---

# Towards Open-World Recommendation: An Inductive Model-based Collaborative Filtering Approach

- [Official paper page](https://proceedings.mlr.press/v139/wu21j.html)
- [Official PDF](https://proceedings.mlr.press/v139/wu21j/wu21j.pdf)
- [Local PDF](../../pdfs/2026-12/2026-12-02-towards-open-world-recommendation.pdf)

## English Summary

Conventional matrix factorization learns a separate embedding for each training user, so it cannot directly score items for a new user. IDCF first learns reusable latent factors from a set of key users. For a query user, it uses observed interactions to estimate links to those key users and aggregates their factors through attention-based message passing. This produces an embedding for an unseen user without fitting a new user-specific parameter or retraining the model.

The paper evaluates both explicit ratings and implicit feedback. For unseen users on Amazon-Books, Table 3 reports AUC of 0.946 and NDCG of 0.791 for IDCF-GC, versus 0.752 and 0.613 for FISM. The setup addresses new users with some observed interactions on an existing catalog; the reported results do not establish performance for users with no interaction history.

## 繁中摘要

傳統矩陣分解為每位訓練使用者學習獨立的嵌入向量，因此無法直接替新使用者評分。IDCF 先從一組關鍵使用者學習可重用的潛在因子。遇到待推薦的使用者時，模型以其已觀測的互動推估與關鍵使用者的關聯，再透過注意力機制聚合這些因子。即使訓練時沒見過該使用者，也能產生嵌入，無須重新估計專屬參數或重新訓練模型。

論文同時評估顯式評分與隱式回饋。表 3 中，在 Amazon-Books 的新使用者測試，IDCF-GC 的 AUC 與 NDCG 分別為 0.946 與 0.791，FISM 則為 0.752 與 0.613。此設定是在既有物品目錄中，為已有部分互動的新使用者推薦；結果不能推論到完全沒有互動紀錄的使用者。
