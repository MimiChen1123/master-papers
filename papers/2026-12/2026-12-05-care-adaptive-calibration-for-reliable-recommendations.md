---
date: 2026-12-05
title: "CARE: Adaptive Calibration for Reliable Recommendations"
authors: "Nitin Bisht, Huan Huo, Xiuwen Gong, Guandong Xu"
venue: "ICML 2026"
---

# CARE: Adaptive Calibration for Reliable Recommendations

- [Official paper page](https://proceedings.mlr.press/v306/bisht26b.html)
- [Official PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/bisht26b/bisht26b.pdf)
- [Local PDF](../../pdfs/2026-12/2026-12-05-care-adaptive-calibration-for-reliable-recommendations.pdf)

## English Summary

CARE adapts recommendations as user behavior changes without retraining the underlying scoring models. It uses feedback to recalibrate thresholds for variable-size recommendation sets, detects changes to select the interaction window used for calibration, and updates the weights of the base models. The paper bounds utility-based risk under assumptions that include bounded, exchangeable losses within detected segments. That guarantee does not apply to arbitrary shifts.

On Book-Crossing with a target error rate of 0.10, FMLP-Rec with CARE achieves 0.910 empirical coverage with an average set size of 42; online conformal calibration achieves 0.901 with an average size of 45 (Table 2). This is a benchmark comparison, not evidence that the same coverage and set size will hold in production.

## 繁中摘要

CARE 在使用者行為改變時調整推薦，不必重新訓練底層的評分模型。它依回饋校正推薦門檻，讓清單長度可變，並用變點偵測選擇校正所用的互動時間窗，同時更新各基礎模型的權重。論文對以效用衡量的風險給出上界，但需要偵測區段內的損失有界且可交換等假設，因此不能把保證套用到任意分布變動。

在 Book-Crossing 上，目標錯誤率設為 0.10 時，FMLP-Rec 搭配 CARE 的實測覆蓋率為 0.910，清單平均 42 項；線上共形校正則為 0.901、平均 45 項（表 2）。這是基準資料集的比較，不代表實際部署後仍會有相同的覆蓋率或清單大小。
