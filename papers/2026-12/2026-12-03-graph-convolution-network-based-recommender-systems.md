---
date: 2026-12-03
title: "Graph Convolution Network based Recommender Systems: Learning Guarantee and Item Mixture Powered Strategy"
authors: "Leyan Deng, Defu Lian, Chenwang Wu, Enhong Chen"
venue: "NeurIPS 2022 Main Conference"
---

# Graph Convolution Network based Recommender Systems: Learning Guarantee and Item Mixture Powered Strategy

- [Official paper page](https://proceedings.neurips.cc/paper_files/paper/2022/hash/18fd48d9cbbf9a20e434c9d3db6973c5-Abstract-Conference.html)
- [Official PDF](https://proceedings.neurips.cc/paper_files/paper/2022/file/18fd48d9cbbf9a20e434c9d3db6973c5-Paper-Conference.pdf)
- [Local PDF](../../pdfs/2026-12/2026-12-03-graph-convolution-network-based-recommender-systems.pdf)

## English Summary

The paper uses covering numbers to bound the generalization error of graph convolutional recommenders under inductive and transductive sampling assumptions. The analysis connects model complexity to graph normalization and the choice of activation function. The authors also introduce Item Mixture (IMix), which interpolates positive and negative item embeddings during training rather than learning only from discrete item pairs. Under the paper's assumptions, a second-order approximation connects the resulting loss to a data-dependent regularizer.

In Table 1, adding IMix to three-layer LightGCN raises Recall@20 from 0.1759 to 0.1793 on Gowalla and from 0.0602 to 0.0644 on Yelp2018. The table also reports gains for NGCF. These are offline ranking results; the theoretical bounds do not guarantee the same improvement on other datasets.

## 繁中摘要

論文用覆蓋數分析圖卷積推薦模型的複雜度，並在歸納式與直推式抽樣假設下推導泛化誤差上界，說明圖正規化與活化函數如何影響這些界限。作者也提出物品混合（IMix）：訓練時在正、負物品的嵌入之間插值，不再只使用離散的物品配對。在文中的假設下，混合損失的二階近似可解讀為加入一個取決於資料的正則化項。

表 1 中，三層 LightGCN 加入 IMix 後，Gowalla 的 Recall@20 由 0.1759 升至 0.1793，Yelp2018 則由 0.0602 升至 0.0644；NGCF 也有改善。這些是離線排序結果，理論上界並不保證換到其他資料集仍有相同增幅。
