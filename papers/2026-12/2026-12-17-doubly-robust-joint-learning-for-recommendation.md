---
date: 2026-12-17
title: "Doubly Robust Joint Learning for Recommendation on Data Missing Not at Random"
authors: "Xiaojie Wang, Rui Zhang, Yu Sun, Jianzhong Qi"
venue: "ICML 2019"
---

# Doubly Robust Joint Learning for Recommendation on Data Missing Not at Random

- [Official paper page](https://proceedings.mlr.press/v97/wang19n.html)
- [Official PDF](https://proceedings.mlr.press/v97/wang19n/wang19n.pdf)
- [Local PDF](../../pdfs/2026-12/2026-12-17-doubly-robust-joint-learning-for-recommendation.pdf)

## English Summary

When users selectively rate items, prediction errors on observed ratings can misrepresent errors across all user-item pairs. The paper estimates the error for every pair, then corrects those estimates on observed ratings using inverse observation probabilities. Under the paper's assumptions, this estimator is unbiased if either the imputed errors or the observation probabilities are correct. The training algorithm alternates between fitting an error imputer and updating the rating predictor with the doubly robust loss.

On Coat, MF-DR-JL achieves a test MAE of 0.778, compared with 0.860 for matrix factorization using inverse propensity scoring alone (Table 2). The result is an offline comparison; double robustness does not mean the estimator is unbiased when both components are wrong.

## 繁中摘要

使用者會選擇要評分的物品，因此只看已觀測評分的預測誤差，可能無法代表所有使用者與物品配對的誤差。論文先為每組配對估計誤差，再用觀測機率的倒數加權已觀測評分上的誤差差值，校正原本的估計。在文中的假設下，插補誤差與觀測機率只要有一項估對，估計量就具無偏性。訓練時交替更新誤差插補模型與評分預測模型，後者使用雙重穩健損失。

在 Coat 資料集上，MF-DR-JL 的測試 MAE 為 0.778，只用逆傾向加權的矩陣分解則為 0.860（表 2）。這是離線比較；雙重穩健並不表示兩項估計都錯時仍能得到無偏結果。
