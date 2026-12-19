---
date: 2026-12-19
title: "Fine-Grained Dynamic Framework for Bias-Variance Joint Optimization on Data Missing Not at Random"
authors: "Mingming Ha, Xuewen Tao, Wenfang Lin, Qiongxu Ma, Wujiang Xu, Linxun Chen"
venue: "NeurIPS 2024 Main Conference"
---

# Fine-Grained Dynamic Framework for Bias-Variance Joint Optimization on Data Missing Not at Random

- [Official paper page](https://proceedings.neurips.cc/paper_files/paper/2024/hash/bc75254bc4b8b42f401d0ab5d6e9aa4b-Abstract-Conference.html)
- [Official PDF](https://proceedings.neurips.cc/paper_files/paper/2024/file/bc75254bc4b8b42f401d0ab5d6e9aa4b-Paper-Conference.pdf)
- [Local PDF](../../pdfs/2026-12/2026-12-19-fine-grained-bias-variance-optimization.pdf)

## English Summary

When ratings are missing not at random, inverse propensity weighting can correct selection bias but becomes unstable for user-item pairs that are rarely observed. The paper analyzes how variance can grow without bound as observation probabilities approach zero. Its framework selects an estimator for each user-item pair from a family of propensity adjustments, using an objective that weighs bias against variance. It applies this design to inverse propensity scoring and doubly robust training.

Table 2 reports offline results on Coat, Yahoo! R3, and KuaiRec. On Coat, D-IPS raises NDCG@5 from 0.6496 to 0.6584 relative to IPS, but D-SNIPS slightly lowers it relative to SNIPS (0.6096 versus 0.6110). The results do not imply that every estimator benefits from the adjustment or that the same gains would hold in production.

## 繁中摘要

當評分不是隨機缺失時，逆傾向加權可以校正選擇偏差，但很少被觀測到的使用者與物品配對會得到很大的權重，使估計不穩定。論文分析觀測機率趨近零時，變異數為何可能無界，並提出逐配對選擇估計量的框架：依兼顧偏差與變異數的目標，從一組傾向調整方式中選擇適合的估計量。作者將此設計用於逆傾向加權與雙重穩健訓練。

表 2 報告 Coat、Yahoo! R3 與 KuaiRec 的離線結果。在 Coat 上，D-IPS 相較於 IPS 將 NDCG@5 從 0.6496 提高至 0.6584；但 D-SNIPS 則略低於原版 SNIPS（0.6096 對 0.6110）。因此，不能據此認定所有估計量都會改善，或上線後會有相同增幅。
