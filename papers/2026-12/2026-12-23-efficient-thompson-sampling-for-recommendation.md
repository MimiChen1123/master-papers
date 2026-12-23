---
date: 2026-12-23
title: "Efficient Thompson Sampling for Online Matrix-Factorization Recommendation"
authors: "Jaya Kawale, Hung H Bui, Branislav Kveton, Long Tran-Thanh, Sanjay Chawla"
venue: "NeurIPS 2015"
---

# Efficient Thompson Sampling for Online Matrix-Factorization Recommendation

- [Official paper page](https://proceedings.neurips.cc/paper_files/paper/2015/hash/846c260d715e5b854ffad5f70a516c88-Abstract.html)
- [Official PDF](https://proceedings.neurips.cc/paper_files/paper/2015/file/846c260d715e5b854ffad5f70a516c88-Paper.pdf)
- [Local PDF](../../pdfs/2026-12/2026-12-23-efficient-thompson-sampling-for-recommendation.pdf)

## English Summary

Particle Thompson Sampling (PTS) combines probabilistic matrix factorization with online exploration. For each recommendation, it draws plausible latent factors from an approximate posterior and chooses the item with the highest predicted reward under that draw. As feedback arrives, a Rao-Blackwellized particle filter updates uncertainty about user and item factors incrementally, rather than refitting the entire model.

The paper simulates cold start on five existing rating datasets, including MovieLens 100K and Yahoo Music. Figure 3 reports lower cumulative regret for the Bayesian variant PTS-B than for the compared baselines. The simulation starts with no ratings and restricts candidate items to those each user rated in the dataset, so it does not measure live recommendation performance over an unrestricted catalog.

## 繁中摘要

粒子湯普森抽樣（PTS）將機率式矩陣分解與線上探索結合。每次推薦時，模型從近似後驗分布抽取一組潛在因子，再選出在該組因子下預測回饋最高的物品。收到新回饋後，系統以 Rao–Blackwell 化粒子濾波逐步更新使用者與物品潛在因子的不確定性，不必重訓整個模型。

作者以五個既有評分資料集模擬冷啟動，包括 MovieLens 100K 與 Yahoo Music。圖 3 顯示，貝氏變體 PTS-B 的累積遺憾值低於比較基準。模擬從沒有評分的狀態開始，候選物品限於該使用者曾在資料集中評分的物品，因此不能直接推論到完整目錄上的實際上線成效。
