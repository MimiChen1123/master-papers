---
date: 2026-12-29
title: "Two-sided fairness in rankings via Lorenz dominance"
authors: "Virginie Do, Sam Corbett-Davies, Jamal Atif, Nicolas Usunier"
venue: "NeurIPS 2021"
---

# Two-sided fairness in rankings via Lorenz dominance

- [Official paper page](https://proceedings.neurips.cc/paper/2021/hash/48259990138bc03361556fb3f94c5d45-Abstract.html)
- [Official PDF](https://proceedings.neurips.cc/paper_files/paper/2021/file/48259990138bc03361556fb3f94c5d45-Paper.pdf)
- [Local PDF](../../pdfs/2026-12/2026-12-29-two-sided-fairness-in-rankings-via-lorenz-dominance.pdf)

## English Summary

The paper asks how a recommender can improve outcomes for both underserved users and underexposed items. Instead of comparing rankings by a single inequality score, it plots the cumulative utility of the lowest-utility fraction of each side. A ranking is Lorenz-efficient when no alternative improves at least one of these cumulative totals without worsening another. The authors optimize a tunable concave welfare objective with Frank-Wolfe, producing a mixture of deterministic rankings.

On Lastfm-2k, one welfare setting gives similar utility to the bottom 10% and 25% of users as the Patro et al. baseline at comparable item inequality, while retaining more total utility. In the reciprocal recommendation experiment based on Higgs Twitter, giving more weight to the worst-off users can substantially reduce total utility. The evaluation uses estimated preferences or match probabilities, so the conclusions depend on how well those estimates represent real and comparable user utility.

## 繁中摘要

這篇論文探討推薦系統如何同時改善較不受照顧的使用者與曝光不足的物品。作者不只看單一不平等指標，而是分別繪出兩側效用由低到高的累積曲線。若不存在另一種排序能改善至少一個累積效用、同時不讓其他累積效用下降，該排序就具備 Lorenz 效率。研究以 Frank-Wolfe 法最大化可調整的凹福利函數，得到由多個確定性排序組成的隨機排序策略。

在 Lastfm-2k 實驗中，物品曝光不平等程度相近時，其中一組福利參數讓效用最低的 10% 與 25% 使用者獲得與 Patro 等人方法相近的累積效用，同時保留較高的總效用。在以 Higgs Twitter 資料建立的雙向推薦實驗中，提高對效用最低者的重視程度，可能明顯降低總效用。由於評估採用估計的偏好或配對機率，結論取決於這些估計能否反映真實且可跨使用者比較的效用。
