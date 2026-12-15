---
date: 2026-12-15
title: "Regret in Online Recommendation Systems"
authors: "Kaito Ariu, Narae Ryu, Se-Young Yun, Alexandre Proutière"
venue: "NeurIPS 2020"
---

# Regret in Online Recommendation Systems

- [Official paper page](https://proceedings.neurips.cc/paper_files/paper/2020/hash/f1daf122cde863010844459363cd31db-Abstract.html)
- [Official PDF](https://proceedings.neurips.cc/paper/2020/file/f1daf122cde863010844459363cd31db-Paper.pdf)
- [Local PDF](../../pdfs/2026-12/2026-12-15-regret-in-online-recommendation-systems.pdf)

## English Summary

This paper studies online recommendation when an item cannot be shown to the same user twice. In each round, a randomly arriving user receives one item, and the system observes whether the recommendation succeeds. The authors derive regret bounds under three models: clustered items with statistically identical users, unclustered items with item-specific success rates, and clusters of both users and items.

The analysis separates the cost of not repeating items from the cost of learning which items and users belong together and which recommendations are likely to succeed. It gives algorithms that approach the lower bounds under the stated regimes. The unclustered model benchmarks against a top fraction of items rather than requiring the algorithm to find the single best item. These are theoretical results under specified arrival and reward assumptions, not measurements from a deployed recommender.

## 繁中摘要

論文研究「同一物品不能向同一位使用者推薦兩次」的線上推薦問題。每一輪由隨機到訪的使用者收到一項推薦，系統再觀察推薦是否成功。作者分析三種模型的遺憾值：物品分群但使用者在統計上相同、物品不分群且各有成功機率，以及使用者與物品皆分群。

分析將不能重複推薦的成本，與辨識分群、估計成功機率所需的學習成本分開，並提出在特定條件下接近遺憾值下界的演算法。在物品不分群的模型中，基準是找到排名落在前一小部分的物品，而不是一定要找出唯一最佳物品。這些結論依賴特定的到訪與回饋假設，並非推薦系統的上線成效。
