---
parent:
  - "[[FIT3155 - Advanced Data Structures And Algorithms (2025S1)]]"
category:
  - 11 - Matching Algorithms On Bipartite Graphs
order: 1
---

A **bipartite graph** $G = (V, E)$ is a graph whose vertex set $V$ can be _divided into two disjoint sets $L$ and $R$_, such that _every edge connects a vertex in $L$ to one in $R$_, with _no edges within the same set_.

![[Matching Algorithms On Bipartite Graphs.png]]

A **matching** in a bipartite graph is _subgraph_ $M = (V' \subseteq V, E' \subseteq E)$ whereby _no two edges share a common vertex_. The **cardinality** of any matching is $|M| = \frac{|V'|}{2}$.

![[Matching Algorithms On Bipartite Graphs-1.png]]

A **maximum-cardinality matching** is a matching that _results in the largest cardinality_ (i.e. set size) of the _matched edges $E'$_.

![[Matching Algorithms On Bipartite Graphs-3.png]]

A **perfect matching** is a matching that _covers every vertex of $G$_. That is, $V' = V$ and $|E'| = \frac{|V|}{2}$ (each edge connects two vertices).

![[Matching Algorithms On Bipartite Graphs-2.png]]
