---
date: 2027-01-02
title: "GCIB: Graph Contrastive Information Bottleneck for Multi-Behavior Recommendation"
authors: "Likang Wu, Zihao Chen, Jianxin Zhang, Sangqi Zhu, Yuanyuan Ge, Haipeng Yang, Lei Zhang"
venue: "ICML 2026"
---

# GCIB: Graph Contrastive Information Bottleneck for Multi-Behavior Recommendation

- [Official paper page](https://proceedings.mlr.press/v306/wu26h.html)
- [Official PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wu26h/wu26h.pdf)
- [Local PDF](../../pdfs/2027-01/2027-01-02-gcib-multi-behavior-recommendation.pdf)

## English Summary

Clicks and cart additions can help predict purchases when purchase histories are sparse, but some are weak signals of purchase intent. GCIB learns shared user and item embeddings from a graph of multiple behaviors, then uses a graph information bottleneck to prune edges in each auxiliary graph. The ranking loss preserves information useful for the target behavior. A contrastive loss aligns representations of the same user or item across an augmented target graph and the denoised auxiliary graphs.

GCIB led the reported HR and NDCG comparisons at cutoffs 10 and 20 on Tmall, Taobao, Yelp, and MovieLens-10M. On Taobao, NDCG@10 was 0.1199 versus 0.1004 for the best baseline on that metric (Table 2). With synthetic auxiliary edges added on Yelp, HR@10 fell by 3.62% for GCIB and 19.21% for MBLFE (Table 5). This noise test covers a single dataset and perturbation, leaving robustness to behavior changes in live systems open.

## 繁中摘要

購買紀錄稀少時，點擊與加入購物車可補充推薦訊號，但部分互動與購買意圖關聯不大。GCIB 先從多種行為組成的互動圖學習共用的使用者與物品嵌入，再以圖資訊瓶頸篩選各輔助圖中的邊，並透過排序損失保留有助於預測目標行為的資訊。對比損失則將同一使用者或物品在增強後的目標行為圖與去噪後的輔助行為圖中的表示對齊。

在 Tmall、Taobao、Yelp 和 MovieLens-10M 的離線比較中，GCIB 在前 10 與前 20 名的 HR 和 NDCG 均取得最佳結果。以 Taobao 為例，GCIB 的 NDCG@10 為 0.1199，該指標最佳基線為 0.1004（表 2）。在 Yelp 加入合成的輔助互動邊後，GCIB 的 HR@10 下降 3.62%，MBLFE 則下降 19.21%（表 5）。這項雜訊測試只涵蓋單一資料集與一種擾動，實際服務中的行為變化仍待評估。
