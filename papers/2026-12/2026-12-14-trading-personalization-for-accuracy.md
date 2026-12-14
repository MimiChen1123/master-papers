---
date: 2026-12-14
title: "Trading Personalization for Accuracy: Data Debugging in Collaborative Filtering"
authors: "Long Chen, Yuan Yao, Feng Xu, Miao Xu, Hanghang Tong"
venue: "NeurIPS 2020"
---

# Trading Personalization for Accuracy: Data Debugging in Collaborative Filtering

- [Official paper page](https://proceedings.neurips.cc/paper/2020/hash/019fa4fdf1c04cf73ba25aa2223769cd-Abstract.html)
- [Official PDF](https://proceedings.neurips.cc/paper/2020/file/019fa4fdf1c04cf73ba25aa2223769cd-Paper.pdf)
- [Local PDF](../../pdfs/2026-12/2026-12-14-trading-personalization-for-accuracy.pdf)

## English Summary

CFDEBUG changes the training data rather than the collaborative filtering model. It searches for a small set of ratings to modify or delete, using a gradient-based approximation to estimate how each edit would affect validation error after fitting the model. On MovieLens, modifying 1% of ratings reduces test RMSE from 0.9134 for the original model to 0.8926 for CFDEBUG (Table 1).

Selected ratings tend to differ from the corresponding item averages, and the edits tend to move them toward those averages. Simply replacing unusual ratings with item averages is less effective in the reported comparison. Lower aggregate error does not mean the original ratings were wrong or that users with unusual tastes received better recommendations.

## 繁中摘要

CFDEBUG 調整訓練資料，而不是更換協同過濾模型。它用梯度近似估計修改或刪除評分後，重新訓練的模型在驗證集上的誤差會如何變化，再挑選少量評分進行調整。在 MovieLens 上，修改 1% 評分後，測試集 RMSE 從原模型的 0.9134 降至 CFDEBUG 的 0.8926（表 1）。

被選中的評分通常偏離對應物品的平均分，修改後則傾向接近平均。不過，實驗中直接把異常評分替換成物品平均分，效果不及 CFDEBUG。整體誤差降低，不代表原本的評分有錯，也不能證明具非主流偏好的使用者得到了更好的推薦。
