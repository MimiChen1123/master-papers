---
date: 2026-12-10
title: "Off-Policy Evaluation for Large Action Spaces via Conjunct Effect Modeling"
authors: "Yuta Saito, Qingyang Ren, Thorsten Joachims"
venue: "ICML 2023"
---

# Off-Policy Evaluation for Large Action Spaces via Conjunct Effect Modeling

- [Official paper page](https://proceedings.mlr.press/v202/saito23b.html)
- [Official PDF](https://proceedings.mlr.press/v202/saito23b/saito23b.pdf)
- [Local PDF](../../pdfs/2026-12/2026-12-10-off-policy-evaluation-via-conjunct-effect-modeling.pdf)

## English Summary

When a recommender can choose among thousands of items, weighting logged rewards by item-level probability ratios can produce high variance. OffCEM separates expected rewards into a cluster-level effect and an item-specific residual. It reweights rewards at the cluster level and uses a learned model to adjust for differences within each cluster. Unbiasedness requires cluster-level logging support and local correctness: the model must recover within-cluster expected reward differences, not absolute reward levels.

In synthetic experiments, OffCEM reduces estimation error relative to conventional estimators in large action spaces, including tests with actions absent from the log. The authors also convert two extreme classification datasets, EUR-Lex 4K and Wiki10-31K, into bandit tasks. Those experiments are not live recommender tests; clustering cannot correct for a cluster missing from the log or guarantee accurate within-cluster predictions.

## 繁中摘要

當推薦系統有數千個候選物品時，逐一以物品的機率比重加權日誌回饋，可能使估計的變異很大。OffCEM 將期望回饋拆成群組層級效應與個別物品的殘差，先在群組層級重新加權，再以模型校正群組內差異。無偏估計需要日誌策略覆蓋目標策略會選到的群組，而且模型要能正確估出同群組內物品的期望回饋差值，不必估準絕對回饋。

合成實驗顯示，面對大量候選時，OffCEM 的估計誤差低於傳統方法，測試也包含部分動作在日誌中從未出現的情況。作者另將 EUR-Lex 4K 與 Wiki10-31K 兩個極端分類資料集轉成情境賭徒任務。這些結果不是線上推薦成效；分群無法補救整個群組都未被記錄的情況，也不能保證群組內的差值預測一定準確。
