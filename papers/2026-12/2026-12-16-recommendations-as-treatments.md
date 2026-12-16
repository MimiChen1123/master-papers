---
date: 2026-12-16
title: "Recommendations as Treatments: Debiasing Learning and Evaluation"
authors: "Tobias Schnabel, Adith Swaminathan, Ashudeep Singh, Navin Chandak, Thorsten Joachims"
venue: "ICML 2016"
---

# Recommendations as Treatments: Debiasing Learning and Evaluation

- [Official paper page](https://proceedings.mlr.press/v48/schnabel16.html)
- [Official PDF](https://proceedings.mlr.press/v48/schnabel16.pdf)
- [Local PDF](../../pdfs/2026-12/2026-12-16-recommendations-as-treatments.pdf)

## English Summary

Users choose which items to rate, so observed ratings need not represent all user-item pairs. The paper treats exposure as an intervention and uses inverse propensity scoring to weight each observed error by the inverse of its observation probability. The same principle yields a weighted matrix-factorization objective. Unbiased evaluation requires correct, positive observation probabilities for the pairs being evaluated; very small probabilities can make the estimate noisy.

On Yahoo! R3, the weighted factorization reduces test MAE from 1.154 to 0.810 and MSE from 1.891 to 0.989 relative to naive factorization (Table 2). The study uses a small subset of randomly solicited ratings to help estimate propensities, so this result does not show that self-selected ratings alone are sufficient.

## 繁中摘要

使用者會自行選擇要評分的物品，因此已觀測的評分未必能代表所有使用者與物品的配對。論文將曝光視為介入，在評估時用評分被觀測到的機率倒數加權每筆誤差，也用同樣原理訓練加權矩陣分解模型。無偏評估要求納入評估的配對具有正且正確的觀測機率；機率很小時，估計可能不穩定。

在 Yahoo! R3 上，相較於未加權的矩陣分解，加權模型將測試集 MAE 從 1.154 降至 0.810，MSE 從 1.891 降至 0.989（表 2）。實驗使用少量隨機抽取物品所取得的評分來協助估計觀測機率，因此不能據此認定只靠使用者自行選擇的評分就足夠。
