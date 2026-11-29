---
date: 2026-11-29
title: "A Game-Theoretic Approach to Recommendation Systems with Strategic Content Providers"
authors: "Omer Ben-Porat, Moshe Tennenholtz"
venue: "NeurIPS 2018"
---

# A Game-Theoretic Approach to Recommendation Systems with Strategic Content Providers

- [Official paper page](https://proceedings.neurips.cc/paper/2018/hash/a9a1d5317a33ae8cef33961c34144f84-Abstract.html)
- [Official PDF](https://proceedings.neurips.cc/paper_files/paper/2018/file/a9a1d5317a33ae8cef33961c34144f84-Paper.pdf)
- [Local PDF](../../pdfs/2026-11/2026-11-29-game-theoretic-recommendation-with-strategic-content-providers.pdf)

## English Summary

Content providers can change what they submit in response to how a recommender allocates exposure. The paper models providers as players who each choose an item and seek to maximize expected exposure. For each user, the Shapley mediator assigns display probabilities according to each provider's average marginal contribution to the best satisfaction available from a coalition of providers. It can also display no provider item.

Under the paper's assumptions, the induced game has an exact potential, so unilateral payoff-improving moves converge to a pure Nash equilibrium. The mechanism is unique under the paper's fairness, stability, and economic efficiency criteria. Provider welfare at the worst equilibrium is within a factor of (2N - 1)/N of the optimum, where N is the number of providers. This does not guarantee good outcomes for users: if showing no item yields zero user utility, the user price of anarchy is unbounded. These are theoretical results for a single-slot model, not evidence from a deployed recommender.

## 繁中摘要

內容供應者可能依推薦系統分配曝光的方式，調整自己提交的內容。論文將每位供應者建模為選擇一項內容、追求最大化預期曝光的玩家。對每位使用者，Shapley 機制依供應者加入不同聯盟時，對聯盟所能提供的最高滿意度之平均邊際貢獻，分配內容的展示機率；系統也可以不展示任何供應者的內容。

在文中的假設下，此博弈具有精確勢函數，因此供應者若輪流採取能提高自身收益的單邊變更，最終會收斂至純策略納許均衡。依作者定義，這是唯一同時符合公平性、穩定性與經濟效率的機制。對 N 位供應者，最佳總收益與最差均衡總收益的比值上界為 (2N - 1)/N。但這不保證使用者效用：若不展示內容的效用為零，使用者的無政府代價沒有有限上界。這些是單一展示位置模型的理論結果，並非實際上線成效。
