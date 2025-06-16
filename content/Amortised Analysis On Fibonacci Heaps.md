---
parent:
  - "[[FIT3155 - Advanced Data Structures And Algorithms (2025S1)]]"
  - "[[Fibonacci Heaps]]"
category:
  - 8 - Amortised Analysis
order: 3
---

## Potential Method For Fibonacci Heap

We define a **potential function** $\Phi(H)$ for a Fibonacci heap $H$ as:

$$
\Phi(H) = \text{nTrees}(H) + 2 \cdot \text{nMarked}(H)
$$

Where:

- $\text{nTrees}(H)$: Number of trees in the root list of $H$
- $\text{nMarked}(H)$: Number of marked nodes in $H$

This potential function captures deferred work:

- Each tree in the root list may need to be consolidated (hence cost).
- Each marked node may trigger a cascading cut (costly), so it's weighted more heavily (×2).

> **Example**: For a Fibonacci heap with 5 trees and 3 marked nodes:

$$
\Phi(H) = 5 + 2(3) = 11
$$

## Amortised Cost Of `insert`

Let's analyse the `insert()` operation using the potential method. Recall the general formula:

$$
a_i = \tau_i + \Phi(H_i) - \Phi(H_{i-1})
$$

Where:

- $\tau_i$: Actual cost of operation (clearly $O(1)$ for `insert`).
$O(1)$ for `insert()`)
- $\Phi(H_i)$: Potential after the $i$-th insert
- $\Phi(H_{i-1})$: Potential before the $i$-th insert

Inserting an element into $H$ increases the number of trees in the root list by 1 but does **not** change the number of marked nodes:

1. $\text{nTrees}(H_i) = \text{nTrees}(H_{i-1}) + 1$
2. $\text{nMarked}(H_i) = \text{nMarked}(H_{i-1})$

So, the change in potential is:

$$
\begin{aligned}
\Phi(H_i) - \Phi(H_{i-1}) 
&= \left[\text{nTrees}(H_i) + 2 \cdot \text{nMarked}(H_i)\right] 
   - \left[\text{nTrees}(H_{i-1}) + 2 \cdot \text{nMarked}(H_{i-1})\right] \\
&= \left[(\text{nTrees}(H_{i-1}) + 1) + 2 \cdot \text{nMarked}(H_{i-1})\right] 
   - \left[\text{nTrees}(H_{i-1}) + 2 \cdot \text{nMarked}(H_{i-1})\right] \\
&= \text{nTrees}(H_{i-1}) - \text{nTrees}(H_{i-1}) + 1 + 2 \cdot \text{nMarked}(H_{i-1}) 
    - 2 \cdot \text{nMarked}(H_{i-1}) \\
&= 0 + 1 + 0 \\
&= 1
\end{aligned}
$$

Hence, the amortised cost per insert operation is:

$$
\begin{aligned}
a_i &= \tau_i + \Phi(H_i) - \Phi(H_{i-1}) \\ 
	&= 1 + 1 \\
	&= 2 \\
\end{aligned}
$$

This gives an amortised cost of $O(1)$ for each insert. Additionally, since $\Phi(H_0) = 0$, it can be shown that the _sum of amortized costs_ is $O(n)$ and provides an _upper bound_ on the _true cost_ of any _sequence of $n$ inserts_.

## Amortised Cost Of `extract-min`

For `extract-min`, the **true cost** is bounded by:

$$
\tau_i \leq \text{degree}_{\max}(H_{i-1}) + \text{nTrees}(H_{i-1})
$$

This is because _extracting the minimum root_ involves:

- _Removing_ that node,
- _Promoting_ its children to the root list, and
- _Consolidating_ the heap to ensure there is at most _one tree of any given degree_.

Before extraction, the potential is

$$
\Phi(H_{i-1}) = \text{nTrees}(H_{i-1}) + 2 \cdot \text{nMarked}(H_{i-1})
$$

After extraction and consolidation:

- The number of trees is at most **$\text{degreemax}(H_i) + 1$** because consolidation _merges trees of equal degree_,
- _No new nodes become marked_ during this operation;
- The extracted node might have been marked, so **$\text{nMarked}(H_i) \leq \text{nMarked}(H_{i-1})$**.

The potential after is thus:

$$
\begin{aligned}
\Phi(H_i) &= \text{nTrees}(H_i) + 2 \cdot \text{nMarked}(H_i) \\
&\leq \text{degreemax}(H_i) + 1 + 2 \cdot \text{nMarked}(H_{i-1})
\end{aligned}
$$

The change in potential is therefore

$$
\begin{aligned}
\Phi(H_i) - \Phi(H_{i-1}) 
&\leq \left(\text{degreemax}(H_i) + 1 + 2 \cdot \text{nMarked}(H_{i-1})\right) - \left(\text{nTrees}(H_{i-1}) + 2 \cdot \text{nMarked}(H_{i-1})\right) \\
&= \text{degreemax}(H_i) + 1 - \text{nTrees}(H_{i-1})
\end{aligned}
$$

Substituting into the amortised cost formula results in:

$$
\begin{aligned}
a_i &\leq \underbrace{\text{degreemax}(H_{i-1}) + \text{nTrees}(H_{i-1})}_{\tau_i} + \underbrace{\text{degreemax}(H_i) + 1 - \text{nTrees}(H_{i-1})}_{\Phi(H_i) - \Phi(H_{i-1})} \\
a_i &= \text{degreemax}(H_i) + \text{degreemax}(H_{i-1}) + 1.
\end{aligned}
$$

Since the maximum degree **$\text{degree}_{\max}(H)$** grows asymptotically as **$O(\log |H|)$**, where $|H|$ is the number of elements in the heap, the amortised cost of **`extract-min`** is therefore

$$
a_i = O(\log |H|).
$$

## Amortised Cost Of `decrease-key`

For **`decrease-key`**, suppose the operation on the heap state $H_{i-1}$ results in $m \geq 0$ nodes being promoted to the root level through cascading cuts. The true cost is

$$
\tau_i = O(m),
$$

because each cascading cut to promote a node to the root takes _constant time_ $O(1)$.

Before the operation, the potential is

$$
\Phi(H_{i-1}) = \text{nTrees}(H_{i-1}) + 2 \cdot \text{nMarked}(H_{i-1}).
$$

After decreasing the key and promoting $m$ nodes, the potential satisfies

$$
\begin{aligned}
\Phi(H_i) &= \text{nTrees}(H_i) + 2 \cdot \text{nMarked}(H_i) \\
&\leq \text{nTrees}(H_{i-1}) + m + 2 \left(\text{nMarked}(H_{i-1}) - (m - 1) + 1\right).
\end{aligned}
$$

This inequality holds because:

- At least $m-1$ and at most $m$ previously _marked_ nodes are promoted to the root and thus become _unmarked_, reducing the marked count,
- The final cascading cut might _mark_ its previously unmarked parent, increasing the marked count by 1.

Therefore, the change in potential is

$$
\begin{aligned}
\Phi(H_i) - \Phi(H_{i-1}) 
&\leq \left(\text{nTrees}(H_{i-1}) + m + 2 \cdot \text{nMarked}(H_{i-1}) - 2(m - 1) + 2 \right) \\
&\quad - \left(\text{nTrees}(H_{i-1}) + 2 \cdot \text{nMarked}(H_{i-1})\right) \\
&= m - 2m + 2 + 2 \\
&= -m + 4.
\end{aligned}
$$

Substituting into the amortised cost formula yields

$$
\begin{aligned}
a_i &= \tau_i + \Phi(H_i) - \Phi(H_{i-1}) \\
&\leq m + (-m + 4) \\
&= 4.
\end{aligned}
$$

Thus, the amortised cost of `decrease-key` is $O(1)$.

## Intuition Behind The Chosen Potential

To understand the **intuition** behind the chosen potential function for Fibonacci heaps, recall that all operations can affect:

- the **number of trees** in the root list, and
- the **number of marked nodes** in the heap (particularly during `decrease-key`).

It is therefore _natural_ to define a potential function based on these two quantities. The standard potential used is:

$$
\Phi(H) = \text{nTrees}(H) + 2 \cdot \text{nMarked}(H)
$$

However, this still leaves the question: _why exactly the constants 1 and 2?_

To explore this, assume a **generalised potential** function:

$$
\Phi(H) = \lambda_1 \cdot \text{nTrees}(H) + \lambda_2 \cdot \text{nMarked}(H)
$$

Let's revisit the amortised analysis of **`decrease-key`** using this form.

Before the operation:

$$
\Phi(H_{i-1}) = \lambda_1 \cdot \text{nTrees}(H_{i-1}) + \lambda_2 \cdot \text{nMarked}(H_{i-1})
$$

After decreasing the key and promoting $m$ nodes:

- The number of trees increases by $m$,
- The number of marked nodes decreases by at least $m - 1$, but _can_ increase by 1 due to the final cascading cut.

So the potential becomes:

$$
\Phi(H_i) \leq \lambda_1 (\text{nTrees}(H_{i-1}) + m) + \lambda_2 (\text{nMarked}(H_{i-1}) - (m - 1) + 1)
$$

Now compute the amortised cost:

$$
\begin{aligned}
a_i &= \tau_i + \Phi(H_i) - \Phi(H_{i-1}) \\
&\leq m + \lambda_1 (\text{nTrees}(H_{i-1}) + m) + \lambda_2 (\text{nMarked}(H_{i-1}) - (m - 1) + 1) \\
&\quad - \lambda_1 \cdot \text{nTrees}(H_{i-1}) - \lambda_2 \cdot \text{nMarked}(H_{i-1}) \\
&= m + \lambda_1 m + \lambda_2 ( -m + 2 ) \\
&= (1 + \lambda_1 - \lambda_2)m + 2\lambda_2
\end{aligned}
$$

This result is _not useful_ as an amortised bound, because the right-hand side still depends on $m$, which varies per operation.

To eliminate this dependency, we want the coefficient of $m$ to vanish:

$$
1 + \lambda_1 - \lambda_2 = 0
$$

Solving this gives the natural choice:

$$
\lambda_1 = 1, \quad \lambda_2 = 2
$$

So, defining the potential as

$$
\Phi(H) = \text{nTrees}(H) + 2 \cdot \text{nMarked}(H)
$$

makes the amortised cost of **`decrease-key`** independent of $m$, yielding a clean **$O(1)$** bound.
