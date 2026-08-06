2026-08-04

分享者：林键源

**Motivation**
Structural bias and segregation arise when groups in a network are densely connected internally but only weakly connected to one another, such as polarized communities or separated content clusters in recommender systems. Adding cross-group shortcut edges can expose users to more diverse content, but prior methods often optimize a surrogate—such as hitting-time reduction—rather than directly minimizing the final time needed to reach the other group. Direct optimization is more natural, yet computationally difficult because the average and worst-case hitting-time objectives have different mathematical structures.

**Main Content**
This paper studies how to add a limited number of shortcut edges between red and blue node groups in an undirected graph. It defines BMAH, which minimizes the average hitting time from red nodes to the blue group, and BMMH, which minimizes the maximum hitting time among red nodes. For BMAH, the authors prove that the average objective is monotone decreasing and supermodular, and use a bicriteria greedy algorithm to obtain a \((1+\epsilon)\)-approximation while allowing logarithmically more than \(k\) edges. To make the method scalable, Greedy+ estimates hitting times with bounded-length absorbing random walks and retains a \((2+\epsilon)\)-approximation guarantee. For BMMH, the maximum objective is not supermodular, so the paper develops two alternatives: transferring guarantees from average hitting time through a bound relating the two objectives, and reducing the problem to asymmetric \(k\)-center to obtain a strict-budget approximation. Experiments on five real-world networks show that Greedy+ performs comparably to RePBubLik+ and generally outperforms simpler baselines.

**Takeaways**
When mitigating network segregation, it is important to optimize the final cross-group accessibility directly rather than only maximizing its improvement relative to a baseline. The paper also shows a useful algorithmic lesson: average-case and worst-case objectives may require fundamentally different approximation strategies, even when they are defined from the same random-walk process.
