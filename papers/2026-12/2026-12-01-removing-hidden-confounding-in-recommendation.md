---
date: 2026-12-01
title: "Removing Hidden Confounding in Recommendation: A Unified Multi-Task Learning Approach"
authors: "Haoxuan Li, Kunhan Wu, Chunyuan Zheng, Yanghao Xiao, Hao Wang, Zhi Geng, Fuli Feng, Xiangnan He, Peng Wu"
venue: "NeurIPS 2023 Main Conference"
---

# Removing Hidden Confounding in Recommendation: A Unified Multi-Task Learning Approach

- [Official paper page](https://proceedings.neurips.cc/paper_files/paper/2023/hash/ab3f114401f0523ca1cc09de0621f400-Abstract-Conference.html)
- [Official PDF](https://proceedings.neurips.cc/paper_files/paper/2023/file/ab3f114401f0523ca1cc09de0621f400-Paper-Conference.pdf)
- [Local PDF](../../pdfs/2026-12/2026-12-01-removing-hidden-confounding-in-recommendation.pdf)

## English Summary

When unmeasured factors affect both which ratings are observed and what users would rate, correcting selection bias using only observed features can leave residual bias. The authors train initial observation-propensity and prediction-error imputation models using biased logs, then use a small unbiased sample to learn residual corrections. Res-IPS uses the corrected propensities for inverse-propensity weighting; Res-DR also uses the corrected error estimates in a doubly robust loss. This lets the recommender learn from the larger log without treating its observation process as unbiased.

The offline benchmarks are Coat, Yahoo! R3, and KuaiRec. On Yahoo! R3, Table 1 reports AUC, NDCG@5, and Recall@5 of 0.750, 0.654, and 0.803 for Res-DR, versus 0.735, 0.632, and 0.785 for AutoDebias. The approach depends on access to a small unbiased sample; these benchmark results do not show that hidden confounding can be removed from biased logs alone.

## 繁中摘要

若未觀測因素同時影響「哪些評分會被記錄」與「使用者會給幾分」，只靠已觀測特徵修正選擇偏差，仍可能留下偏誤。作者先用有偏日誌估計評分被觀測到的機率，並建立預測誤差的插補模型，再用少量無偏樣本學習殘差來校正這兩項估計。Res-IPS 用校正後的機率做反機率加權；Res-DR 則在雙重穩健損失中同時使用校正後的誤差估計。如此一來，推薦模型仍能利用大量日誌，而不必假定評分的觀測過程沒有偏差。

離線實驗使用 Coat、Yahoo! R3 和 KuaiRec。表 1 中，Res-DR 在 Yahoo! R3 的 AUC、NDCG@5 與 Recall@5 分別為 0.750、0.654、0.803；AutoDebias 則為 0.735、0.632、0.785。此方法仍仰賴少量無偏樣本；這些結果並不代表只靠有偏日誌就能消除隱藏混雜。
