---
date: 2027-01-01
title: "CRAMER: Control via Request-Aware Masking for Editing Recommenders"
authors: "Zhiyuan Su, Naihe Feng, Luther Qin, Ga Wu"
venue: "ICML 2026"
---

# CRAMER: Control via Request-Aware Masking for Editing Recommenders

- [Official paper page](https://proceedings.mlr.press/v306/su26f.html)
- [Official PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/su26f/su26f.pdf)
- [Local PDF](../../pdfs/2027-01/2027-01-01-cramer-request-aware-masking.pdf)

## English Summary

CRAMER lets a sequential recommender respond to a natural-language request while still using the user's interaction history. A pretrained text encoder embeds the request, and a learned projection turns it into a fixed-budget set of binary row and column gates. These gates mask selected feed-forward or attention output matrices in a frozen Transformer recommender. Training fits the request-to-mask module with a next-item loss and a sparsity regularizer, using Gumbel top-k and a straight-through estimator to learn the discrete gates.

The authors evaluated SASRec and BERT4Rec on ReDial, KuaiSAR, Amazon Beauty, and CDs & Vinyl. On KuaiSAR with SASRec, CRAMER raised NDCG@10 to 0.436 from 0.409 for the strongest request-aware baseline on that metric. In the reported SASRec setup, it added 18 ms per request to the 33 ms backbone runtime. A 100-user ReDial analysis also found that explicit requests for and against romance shifted its share in the top 10 in the expected direction. These offline results measure ranking and directional control. They leave open how reliably the model follows hard constraints in production.

## 繁中摘要

CRAMER 讓序列推薦模型在利用使用者互動歷史的同時，也能回應當下的自然語言需求。方法先用預訓練文字編碼器表示需求，再經由可學習的投影產生數量受限的二元列與欄閘門，對凍結的 Transformer 推薦模型中的前饋網路或注意力輸出矩陣施加遮罩。訓練時，以預測下一個物品的損失和稀疏正則項更新需求轉遮罩模組，並透過 Gumbel top-k 與直通估計器學習離散閘門。

作者以 SASRec 和 BERT4Rec 為基礎模型，在 ReDial、KuaiSAR、Amazon Beauty 與 CDs & Vinyl 上評估。以 KuaiSAR 的 SASRec 實驗為例，CRAMER 的 NDCG@10 達到 0.436，該指標上最佳的需求感知基線為 0.409。在論文的 SASRec 測試環境中，原始每筆推論耗時 33 毫秒，加入 CRAMER 後增加 18 毫秒。ReDial 的 100 人分析亦發現，明確要求增加或避開浪漫電影時，前十名中的類型占比會朝預期方向變動。這些離線結果驗證了排序與方向控制，實際服務能否穩定滿足硬性限制仍待驗證。
