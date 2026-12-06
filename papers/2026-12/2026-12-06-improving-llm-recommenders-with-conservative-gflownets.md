---
date: 2026-12-06
title: "Improving LLM-Based Recommenders with Conservative Generative Flow Networks"
authors: "Xuan Yu, Feng Niu, Rui Zhu, Yudong Zhang, Xu Wang, Yang Wang"
venue: "ICML 2026"
---

# Improving LLM-Based Recommenders with Conservative Generative Flow Networks

- [Official paper page](https://proceedings.mlr.press/v306/yu26am.html)
- [Official PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/yu26am/yu26am.pdf)
- [Local PDF](../../pdfs/2026-12/2026-12-06-improving-llm-recommenders-with-conservative-gflownets.pdf)

## English Summary

In offline generative recommendation, logged item sequences cover only part of the possible token transitions. A standard Sub-Trajectory Balance objective can fit observed paths without constraining how much probability leaks to unobserved transitions. CFlower penalizes unsupported forward flow and samples from the current policy within the token-prefix graph built from the dataset. This keeps training on paths backed by the log.

The paper evaluates three Amazon datasets. On CDs and Vinyl, CFlower improves NDCG from Flower's 0.0702 to 0.0737 and raises the reported tail-coverage metric from 0.013 to 0.015 (Table 2). D3 achieves higher NDCG (0.0810) but a larger disparity in discounted exposure across popularity groups. These offline results show a trade-off, not a guarantee of fair exposure or relevance for items absent from the logs.

## 繁中摘要

離線生成式推薦只能利用固定的互動日誌，其中只涵蓋部分可能的 token 轉移。標準子軌跡平衡目標即使能擬合已觀測路徑，也未必能限制流向未觀測轉移的機率。CFlower 對缺乏資料支持的前向機率流加上懲罰，並讓當前策略只在資料建立的 token 前綴圖內取樣，使訓練集中在日誌支持的路徑。

作者使用三個 Amazon 資料集評估。在 CDs and Vinyl 上，CFlower 將 NDCG 從 Flower 的 0.0702 提升到 0.0737，長尾覆蓋指標也從 0.013 升至 0.015（表 2）。D3 的 NDCG 更高（0.0810），但不同熱門程度群組之間的折扣曝光差異更大。這些離線結果呈現了取捨，並不保證實際曝光公平，也未驗證對日誌中未出現物品的推薦品質。
