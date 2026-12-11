---
date: 2026-12-11
title: "Off-policy evaluation for slate recommendation"
authors: "Adith Swaminathan, Akshay Krishnamurthy, Alekh Agarwal, Miroslav Dudik, John Langford, Damien Jose, Imed Zitouni"
venue: "NeurIPS 2017"
---

# Off-policy evaluation for slate recommendation

- [Official paper page](https://proceedings.neurips.cc/paper/2017/hash/5352696a9ca3397beb79f116f3a33991-Abstract.html)
- [Official PDF](https://proceedings.neurips.cc/paper/2017/file/5352696a9ca3397beb79f116f3a33991-Paper.pdf)
- [Local PDF](../../pdfs/2026-12/2026-12-11-off-policy-evaluation-for-slate-recommendation.pdf)

## English Summary

Evaluating a new ranking policy by weighting entire logged lists can have high variance because the number of possible lists grows rapidly. The paper's pseudoinverse estimator represents a list by item-position indicators and uses their second moments under the logging policy to reweight the observed list-level reward. It does not require separate rewards for each item. The unbiasedness result assumes that the expected reward is additive across positions for a given context and that the logging policy covers lists selected by the target policy.

On proprietary search logs, the estimator showed lower error than full-list inverse propensity scoring and direct reward modeling at moderate sample sizes. The authors also tested a nonadditive metric, expected reciprocal rank, using MSLR-WEB30K. Performance there is empirical evidence, not an unbiasedness guarantee when items interact.

## 繁中摘要

推薦清單的排列方式非常多，若以整份清單的出現機率重新加權日誌回饋，估計的變異可能很大。論文提出偽逆估計量：用「哪個物品出現在哪個位置」的指標表示清單，再利用這些指標在日誌策略下的二階矩，重新加權整份清單的回饋。方法不需要逐項回饋。無偏保證要求在給定情境下，期望回饋可按位置加總，且日誌策略涵蓋目標策略可能選到的清單。

在非公開的搜尋日誌上，樣本量適中時，此方法的估計誤差低於整份清單的逆傾向加權與直接回饋建模。作者也以 MSLR-WEB30K 測試不具可加性的期望倒數排名（ERR）。該結果屬於實驗觀察，不能視為物品間存在交互作用時的無偏保證。
