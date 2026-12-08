---
date: 2026-12-08
title: "CCLRec: Consensus-driven Contrastive Learning for LLM-enhanced Graph Recommendation"
authors: "Ting Guo, Dongyu Pei, Litiao Qiu, Xiaoying Liao, Ke Liang, Peng Song, Pinle Qin"
venue: "ICML 2026"
---

# CCLRec: Consensus-driven Contrastive Learning for LLM-enhanced Graph Recommendation

- [Official paper page](https://proceedings.mlr.press/v306/guo26p.html)
- [Official PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/guo26p/guo26p.pdf)
- [Local PDF](../../pdfs/2026-12/2026-12-08-cclrec-consensus-driven-contrastive-learning.pdf)

## English Summary

CCLRec uses agreement between an interaction graph and LLM-derived item embeddings to select positive pairs for contrastive learning. Rather than treating semantic similarity alone as evidence of shared preference, it looks for items that are both structural neighbors and semantically similar. A weighted contrastive objective gives these jointly supported pairs more influence during training.

In Table 1, Recall@20 rises from 0.0938 to 0.1154 on Netflix and from 0.2565 to 0.2639 on MovieLens-1M relative to CORONA. Removing the consensus component brings Netflix Recall@20 down to 0.1062 (Table 2). These results support the design on two offline movie datasets; they do not establish gains in other domains or in a live recommender.

## 繁中摘要

CCLRec 用互動圖與大型語言模型產生的物品嵌入共同篩選對比學習的正樣本。它不把語意相似直接當作偏好相近的證據，而是找出既是圖上的鄰居、語意又相似的物品。訓練時再用加權的對比學習目標，提高這些同時得到兩種訊號支持的樣本配對的影響力。

表 1 中，與 CORONA 相比，CCLRec 的 Recall@20 在 Netflix 由 0.0938 升至 0.1154，在 MovieLens-1M 則由 0.2565 升至 0.2639。移除共識機制後，Netflix 的 Recall@20 降至 0.1062（表 2）。這些結果來自兩個電影資料集的離線評估，尚不能推論到其他領域或實際上線情境。
