---
date: 2026-12-07
title: "Can Recommender Systems Teach Themselves? A Recursive Self-Improving Framework with Fidelity Control"
authors: "Luankang Zhang, Hao Wang, Zhongzhou Liu, Mingjia Yin, Yonghao Huang, Jiaqi Li, Wei Guo, Yong Liu, Huifeng Guo, Defu Lian, Enhong Chen"
venue: "ICML 2026"
---

# Can Recommender Systems Teach Themselves? A Recursive Self-Improving Framework with Fidelity Control

- [Official paper page](https://proceedings.mlr.press/v306/zhang26gf.html)
- [Official PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zhang26gf/zhang26gf.pdf)
- [Local PDF](../../pdfs/2026-12/2026-12-07-recursive-self-improving-recommendation.pdf)

## English Summary

RSIR addresses sparse interaction histories by using the current recommender to generate synthetic sequences. It filters those sequences for consistency with estimated user preferences, then retrains or fine-tunes a successor model on the augmented data. The successor can generate candidates for the next round. The filter is meant to allow exploration without repeatedly training on the model's own errors.

On Amazon Toys, adding the retraining variant of RSIR to SASRec increases Recall@10 from 0.0795 to 0.0872 and NDCG@10 from 0.0477 to 0.0508 (Table 2). In the same comparison, the best prior augmentation baselines reach 0.0834 and 0.0499, respectively. These offline results do not establish that another round always helps or that synthetic sequences match actual future behavior.

## 繁中摘要

RSIR 用現有推薦模型生成合成互動序列，以補充稀疏的互動紀錄。它先篩掉與估計使用者偏好不符的序列，再用擴充後的資料重新訓練或微調下一個模型，由下一個模型產生下一輪候選。篩選的目的，是在允許探索新序列的同時，減少模型反覆學習自身錯誤的風險。

在 Amazon Toys 上，SASRec 加入重新訓練版 RSIR 後，Recall@10 從 0.0795 升至 0.0872，NDCG@10 從 0.0477 升至 0.0508（表 2）；既有資料增強方法在這兩項指標上的最佳值分別為 0.0834 與 0.0499。這些離線結果不代表每多執行一輪都會改善，也不能證明合成序列符合使用者未來的真實行為。
