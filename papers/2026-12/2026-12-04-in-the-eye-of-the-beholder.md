---
date: 2026-12-04
title: "In the Eye of the Beholder: Robust Prediction with Causal User Modeling"
authors: "Amir Feder, Guy Horowitz, Yoav Wald, Roi Reichart, Nir Rosenfeld"
venue: "NeurIPS 2022 Main Conference"
---

# In the Eye of the Beholder: Robust Prediction with Causal User Modeling

- [Official paper page](https://proceedings.neurips.cc/paper_files/paper/2022/hash/5cebc89b113920dbff7c79854ba765a3-Abstract-Conference.html)
- [Official PDF](https://proceedings.neurips.cc/paper_files/paper/2022/file/5cebc89b113920dbff7c79854ba765a3-Paper-Conference.pdf)
- [Local PDF](../../pdfs/2026-12/2026-12-04-in-the-eye-of-the-beholder.pdf)

## English Summary

Relevance predictors trained on historical interactions can fail when the mix of items or user tastes changes. The paper models how users *believe* item features and relevance are causally related. For example, a feature can be viewed as a cause of preference or as evidence of an underlying preference. The authors derive different invariance regularizers for these structures rather than applying the same constraint to every user.

In the RateBeer experiment, the regularizer that matches the simulated user behavior is more stable under large shifts in beer-type popularity. The fashion experiment likewise favors the matching regularizer when the engineered correlation reverses. Both experiments impose controlled shifts, so they do not establish live recommendation gains. Obtaining even partial information about users' causal beliefs is a practical limitation.

## 繁中摘要

用歷史互動訓練的相關性模型，可能在內容組成或使用者口味改變時失準。這篇論文建模的是使用者「如何理解」物品特徵與自身偏好的因果關係。例如，同一項特徵可能被視為形成偏好的原因，也可能只被當作推測既有偏好的線索。作者依不同因果結構推導相應的不變性正則化，而不是對每位使用者套用同一種約束。

在 RateBeer 實驗中，當啤酒類型的流行程度大幅變動時，與模擬使用者行為相符的正則化較穩定。服飾實驗也顯示，當人為設定的相關性反轉時，符合使用者模型的做法較穩健。兩項實驗都採用受控的分布變動，不能直接推論到真實上線成效；實務上，即使只取得部分使用者因果信念也不容易。
