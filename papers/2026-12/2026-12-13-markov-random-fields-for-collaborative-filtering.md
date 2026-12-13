---
date: 2026-12-13
title: "Markov Random Fields for Collaborative Filtering"
authors: "Harald Steck"
venue: "NeurIPS 2019"
---

# Markov Random Fields for Collaborative Filtering

- [Official paper page](https://proceedings.neurips.cc/paper_files/paper/2019/hash/9087b0efc7c7acd1ef7e153678809c77-Abstract.html)
- [Official PDF](https://proceedings.neurips.cc/paper/2019/file/9087b0efc7c7acd1ef7e153678809c77-Paper.pdf)
- [Local PDF](../../pdfs/2026-12/2026-12-13-markov-random-fields-for-collaborative-filtering.pdf)

## English Summary

The paper models item dependencies with a Gaussian Markov random field. It scores a candidate item using its conditional expectation given the user's interactions with other items. The dense model has a closed-form solution based on regularized inverse covariance. For larger catalogs, a sparse approximation selects candidate item connections and estimates parameters in smaller blocks, trading some ranking accuracy for shorter training time.

On the Million Song Dataset, the dense model reaches nDCG@100 of 0.391, versus 0.316 for Mult-VAE (Table 1). The 0.5%-sparse configuration with r = 0.1 reaches 0.387 and trains in 3 min 27 sec, compared with 15 min 45 sec for the dense model (Table 2). The dense model does not beat Mult-VAE on MovieLens-20M, and the reported runtimes are specific to the experimental setup.

## 繁中摘要

論文用高斯馬可夫隨機場建模物品間的相依關係，根據使用者與其他物品的互動，計算候選物品的條件期望作為推薦分數。稠密模型可透過正則化的逆共變異數求得閉式解。物品目錄較大時，稀疏近似先篩選可能相關的物品，再分成較小的區塊估計參數，以部分排序表現換取較短的訓練時間。

在 Million Song Dataset 上，稠密模型的 nDCG@100 為 0.391，Mult-VAE 為 0.316（表 1）。使用 0.5% 稀疏配置、r = 0.1 時，nDCG@100 為 0.387，訓練時間從稠密模型的 15 分 45 秒降至 3 分 27 秒（表 2）。稠密模型在 MovieLens-20M 上沒有超過 Mult-VAE，實測時間也只適用於文中的實驗環境。
