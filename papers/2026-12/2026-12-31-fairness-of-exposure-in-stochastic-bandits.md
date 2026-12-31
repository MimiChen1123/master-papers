---
date: 2026-12-31
title: "Fairness of Exposure in Stochastic Bandits"
authors: "Lequn Wang, Yiwei Bai, Wen Sun, Thorsten Joachims"
venue: "ICML 2021"
---

# Fairness of Exposure in Stochastic Bandits

- [Official paper page](https://proceedings.mlr.press/v139/wang21b.html)
- [Official PDF](https://proceedings.mlr.press/v139/wang21b/wang21b.pdf)
- [Local PDF](../../pdfs/2026-12/2026-12-31-fairness-of-exposure-in-stochastic-bandits.pdf)

## English Summary

A bandit that only maximizes reward can end up showing nearly all users the same item. The paper defines a different target: each item's selection probability should be proportional to its merit, a positive value computed from its expected reward. FairX adapts upper confidence bounds and Thompson sampling to learn this policy in both stochastic multi-armed and linear bandits. The authors prove sublinear fairness regret and reward regret under their model assumptions. Fairness regret measures the cumulative distance from the target exposure distribution; reward regret is measured against the fair policy, not the unconstrained reward maximizer.

In experiments based on multilabel data and Yahoo! news recommendation logs, FairX generally approximated the target exposure better than conventional bandits. The Yahoo! evaluation was offline, and reward distributions shifted over time. The guarantee is also specific to the chosen merit function: it does not establish that a reward proxy such as clicks is fair to content providers.

## 繁中摘要

若線上推薦只追求回饋最大化，多臂吃角子老虎機最後可能把幾乎所有曝光集中在同一個物品。作者改以「曝光機率與物品的價值成正比」為目標，其中價值是透過應用情境指定的函數，由預期回饋轉換成正值。FairX 將信賴上界與湯普森抽樣改寫成能學習這種策略的方法，涵蓋隨機多臂與線性 bandit。論文在模型假設下證明，公平性遺憾值與回饋遺憾值皆為次線性；前者衡量實際策略與目標曝光分布的累積差距，後者則以公平策略為比較基準，而非不受公平限制的最高回饋策略。

在多標籤資料與 Yahoo! 新聞推薦日誌的實驗中，FairX 的曝光分布通常比傳統 bandit 更接近目標。Yahoo! 的評估是離線進行，且回饋分布會隨時間改變。理論保證也取決於所選的價值函數，不能據此認定點擊等代理指標對內容提供者本身就是公平的。
