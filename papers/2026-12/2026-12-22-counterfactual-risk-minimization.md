---
date: 2026-12-22
title: "Counterfactual Risk Minimization: Learning from Logged Bandit Feedback"
authors: "Adith Swaminathan, Thorsten Joachims"
venue: "ICML 2015"
---

# Counterfactual Risk Minimization: Learning from Logged Bandit Feedback

- [Official paper page](https://proceedings.mlr.press/v37/swaminathan15.html)
- [Official PDF](https://proceedings.mlr.press/v37/swaminathan15.pdf)
- [Local PDF](../../pdfs/2026-12/2026-12-22-counterfactual-risk-minimization.pdf)

## English Summary

A recommender's log records feedback only for outputs selected by its logging policy. Counterfactual risk minimization (CRM) uses clipped importance weights to estimate a new stochastic policy's risk from those records. It adds a penalty based on the estimated variance of the weighted losses, so learning does not favor a policy solely because a noisy estimate makes it look good. The authors implement the principle in POEM, an optimizer for stochastic structured prediction.

The experiments simulate bandit logs from four multi-label classification datasets. On TMC, batch POEM lowers mean test Hamming loss from 2.808 to 2.197 compared with batch inverse propensity scoring (Table 3). This is evidence from a controlled offline benchmark, not a live recommendation test. Reweighting cannot recover feedback for outputs the logging policy never selected.

## 繁中摘要

推薦日誌只記錄原策略實際選擇的輸出及其回饋。反事實風險最小化（CRM）先用截斷的重要性權重，從這些紀錄估計新隨機策略的風險，再依加權損失的估計變異加入懲罰，避免策略只因估計噪音而顯得較好。作者將此原則實作為 POEM，用來最佳化隨機式結構化預測模型。

實驗用四個多標籤分類資料集模擬賭徒回饋日誌。在 TMC 上，批次 POEM 的平均測試漢明損失為 2.197，批次逆傾向加權則為 2.808（表 3）。這是受控的離線比較，不是實際上線的推薦成效。重新加權也不能補回原策略從未選過的輸出所對應的回饋。
