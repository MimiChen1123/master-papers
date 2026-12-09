---
date: 2026-12-09
title: "Improving offline evaluation of contextual bandit algorithms via bootstrapping techniques"
authors: "Jeremie Mary, Philippe Preux, Olivier Nicol"
venue: "ICML 2014"
---

# Improving offline evaluation of contextual bandit algorithms via bootstrapping techniques

- [Official paper page](https://proceedings.mlr.press/v32/mary14.html)
- [Official PDF](https://proceedings.mlr.press/v32/mary14.pdf)
- [Local PDF](../../pdfs/2026-12/2026-12-09-offline-evaluation-of-contextual-bandits-via-bootstrapping.pdf)

## English Summary

Offline replay evaluates an adaptive recommender by updating it only when its chosen action matches the one in a randomized log. When matches are rare, the policy gets far fewer learning steps than the log length suggests. Bootstrapped Replay on Expanded Data (BRED) samples larger logs with replacement, replays the policy separately on each sample, and uses the resulting reward estimates to quantify uncertainty. Optional jitter perturbs repeated contexts to reduce overfitting to exact duplicates.

The paper compares click-through-rate estimation on synthetic data and examines Yahoo! R6B news logs in segments with fixed article pools. Resampling does not create new action-reward observations, and the method assumes a stable environment within each segment. Short windows are noisier; long windows can blur shifts that matter to the recommender.

## 繁中摘要

離線回放只有在待評估策略選出的動作與隨機日誌中的動作一致時，才用該筆回饋更新策略。若匹配事件很少，策略實際獲得的學習步數就遠少於日誌筆數。BRED 以有放回抽樣建立較長的日誌，分別回放並以多次所得的獎勵估計衡量不確定性。方法還可對重複抽中的情境加入小幅擾動，減少對完全相同樣本的過度擬合。

論文用合成資料比較點擊率估計，並將 Yahoo! R6B 新聞日誌依候選文章池固定的區段切開分析。重抽樣不會增加原本沒觀測到的動作與回饋，而且每個區段內需近似穩定。區段太短會讓估計更不穩；太長則可能掩蓋推薦環境的變化。
