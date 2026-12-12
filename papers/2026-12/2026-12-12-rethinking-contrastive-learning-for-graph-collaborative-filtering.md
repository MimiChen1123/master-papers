---
date: 2026-12-12
title: "Rethinking Contrastive Learning for Graph Collaborative Filtering: Limitations and a Simple Remedy"
authors: "Geon Lee, Sunwoo Kim, Kyungho Kim, Kijung Shin"
venue: "ICML 2026"
---

# Rethinking Contrastive Learning for Graph Collaborative Filtering: Limitations and a Simple Remedy

- [Official paper page](https://proceedings.mlr.press/v306/lee26w.html)
- [Official PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/lee26w/lee26w.pdf)
- [Local PDF](../../pdfs/2026-12/2026-12-12-rethinking-contrastive-learning-for-graph-collaborative-filtering.pdf)

## English Summary

The paper shows how a graph collaborative filtering score combines contributions from pairs of multi-hop neighbors of the target user and item. Its analysis of sampled softmax finds that the loss can favor structural similarity on the item side while underemphasizing it on the user side. The authors propose neighbor-type-aware variants of sampled softmax (NT-SSM) and Bayesian Personalized Ranking (NT-BPR). These objectives emphasize selected structurally similar neighbors while distinguishing whether each neighbor is a user or an item.

In Table 1, replacing SSM with NT-SSM in LightGCN raises MovieLens Recall@20 from 0.2134 to 0.2544 and NDCG@20 from 0.2648 to 0.3216. On Amazon-Book the Recall@20 gain is smaller, from 0.0533 to 0.0542. These are offline ranking comparisons, not evidence of better outcomes in a live recommender.

## 繁中摘要

論文將圖協同過濾的預測分數拆成多跳鄰居配對的貢獻：每組配對分別來自目標使用者與目標物品的鄰居。作者發現，抽樣 softmax 可能偏重物品側鄰居的結構相似度，卻較少考慮使用者側。為此，作者提出依鄰居類型調整的抽樣 softmax（NT-SSM）與貝氏個人化排序（NT-BPR）：訓練會強調選出的結構相似鄰居，並區分配對中的節點是使用者還是物品。

表 1 中，LightGCN 將 SSM 換成 NT-SSM 後，MovieLens 的 Recall@20 從 0.2134 升至 0.2544，NDCG@20 從 0.2648 升至 0.3216；Amazon-Book 的 Recall@20 增幅較小，從 0.0533 升至 0.0542。這些結果來自離線排序評估，不能直接推論到實際上線成效。
