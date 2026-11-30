---
date: 2026-11-30
title: "Mitigating the Popularity Bias of Graph Collaborative Filtering: A Dimensional Collapse Perspective"
authors: "Yifei Zhang, Hao Zhu, Yankai Chen, Zixing Song, Piotr Koniusz, Irwin King"
venue: "NeurIPS 2023 Main Conference"
---

# Mitigating the Popularity Bias of Graph Collaborative Filtering: A Dimensional Collapse Perspective

- [Official paper page](https://proceedings.neurips.cc/paper_files/paper/2023/hash/d5753be6f71fbfefaf47aa27ec41279c-Abstract-Conference.html)
- [Official PDF](https://proceedings.neurips.cc/paper_files/paper/2023/file/d5753be6f71fbfefaf47aa27ec41279c-Paper-Conference.pdf)
- [Local PDF](../../pdfs/2026-11/2026-11-30-mitigating-popularity-bias-in-graph-collaborative-filtering.pdf)

## English Summary

Repeated graph propagation can concentrate collaborative-filtering embeddings in a few dominant directions. The paper links that loss of effective dimensionality to popularity bias: popular items dominate the embedding space, making less popular items harder to distinguish. The authors add a log-determinant divergence penalty that moves user and item embedding covariance matrices toward the identity and penalizes near-singular solutions. This discourages redundant dimensions without enforcing exact decorrelation.

In Table 3, the method achieves Recall@20 of 0.0725, 0.2151, and 0.1210 on Yelp2018, Amazon-Kindle, and Alibaba-iFashion, compared with 0.0721, 0.2104, and 0.1151 for SimGCL. The popularity-group analysis also finds that less popular items contribute more to offline recall than under LightGCN. The experiments do not establish that the method changes exposure or user behavior after deployment.

## 繁中摘要

圖協同過濾反覆傳播鄰居訊息時，嵌入可能集中在少數主導方向。論文將這種有效維度下降與熱門偏差連結起來：熱門物品主導嵌入空間，冷門物品因而更難區分。作者加入對數行列式散度作為懲罰項，讓使用者與物品嵌入的共變異數矩陣靠近單位矩陣，並懲罰接近奇異的解。這樣能減少維度間的冗餘，但不強制各維度完全不相關。

表 3 中，該方法在 Yelp2018、Amazon-Kindle 和 Alibaba-iFashion 的 Recall@20 分別為 0.0725、0.2151、0.1210，SimGCL 則為 0.0721、0.2104、0.1151。按熱門程度分組後，冷門物品對離線召回的貢獻也高於 LightGCN。這些實驗並未驗證上線後的實際曝光分配或使用者行為會如何改變。
