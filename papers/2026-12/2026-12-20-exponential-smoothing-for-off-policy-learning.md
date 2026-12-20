---
date: 2026-12-20
title: "Exponential Smoothing for Off-Policy Learning"
authors: "Imad Aouali, Victor-Emmanuel Brunel, David Rohde, Anna Korba"
venue: "ICML 2023"
---

# Exponential Smoothing for Off-Policy Learning

- [Official paper page](https://proceedings.mlr.press/v202/aouali23a.html)
- [Official PDF](https://proceedings.mlr.press/v202/aouali23a/aouali23a.pdf)
- [Local PDF](../../pdfs/2026-12/2026-12-20-exponential-smoothing-for-off-policy-learning.pdf)

## English Summary

Learning a new recommendation policy from logged feedback can be unstable when the logging policy rarely chose actions the new policy favors. The paper softens inverse propensity scoring (IPS) by raising the logging probability in the denominator to an exponent between 0 and 1. Smaller exponents damp large weights but can introduce bias; an exponent of 1 recovers ordinary IPS. A two-sided PAC-Bayes risk bound guides the choice of smoothing strength and also covers ordinary IPS without requiring uniformly bounded importance weights.

In the image-classification benchmarks converted into contextual bandit tasks, moderate smoothing helped when the logging policy performed modestly, while little or no smoothing worked better when it was already strong (Figure 5). These are controlled offline experiments, not results from a live recommender.

## 繁中摘要

用歷史日誌學習新的推薦策略時，若原本的策略很少選到新策略偏好的動作，逆傾向加權（IPS）就可能產生過大的權重。作者將分母中的記錄機率取 0 到 1 之間的次方：指數越小，大權重受到的抑制越強，但可能引入偏差；指數為 1 時則回到標準 IPS。論文用雙側 PAC-Bayes 風險界來選擇平滑程度，且該界也涵蓋標準 IPS，不要求重要性權重具有一致上界。

在由影像分類轉成的情境賭徒基準中，原本的記錄策略表現一般時，適度平滑有幫助；原策略已很強時，較少或不做平滑反而較合適（圖 5）。這些是受控的離線實驗，並非推薦系統上線後的結果。
