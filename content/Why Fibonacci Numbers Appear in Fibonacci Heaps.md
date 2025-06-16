---
parent:
  - "[[FIT3155 - Advanced Data Structures And Algorithms (2025S1)]]"
category:
  - 7 - Fibbonaci Heap
order: 5
---

The reason **Fibonacci numbers** appear in the analysis of **Fibonacci heaps** is due to the _structure of the trees within the heap_.

Specifically, the _maximum degree_ $D(n)$ of any node in a Fibonacci heap with $n$ nodes is $O(\log n)$. Specifically:

$$D(n) \leq \log_{\phi} n \approx 1.44 \log_2 n$$

Where $\phi = \frac{1 + \sqrt{5}}{2} \approx 1.618$ is the **golden ratio**.

This bound follows from an **important invariant** maintained by Fibonacci heaps:

> A node of degree $d$ must have _at least_ $F_{d+2}$ _descendants_, where $F_k$ is the $k$-th Fibonacci number.

As a result, to support $n$ nodes, no node can have degree above $O(\log n)$. Therefore the `consolidate` operation uses an auxiliary array $A$ of size $\lfloor \log_2 n \rfloor + 1$, sufficient to index all possible degrees.

## The Relationship Between Size & Degree

For a Fibonacci Heap, for any node $x$, define:

- `size(x)`: The _total number of nodes_ in the subtree rooted at node $x$ (including $x$)
- `degree(x)`: The _number of children_ of node $x$
- $F_k$: The $k$-th Fibonacci number

Using the **identity**:

$$\sum_{i=0}^k F_i = F_{k+2} - 1$$

We will prove, by **induction**, that:

$$
\text{size}(x) \geq F_{\text{degree}(x) + 2}
$$

To establish that the **invariant** — _"a node of degree $d$ has at least_ $F_{d+2}$ _descendants"_, hold true.

## Base Case

If the subtree rooted at $x$ has no children (i.e., $\text{degree}(x) = 0$), then it consists of only one node. Hence:

- $\text{size}(x) = 1$ and,
- $F_{\text{degree}(x) + 2} = F_2 = 1$

Therefore $\text{size}(x) \geq F_2$ and so the _inequality holds_ in the **base case**.

## Inductive Step

Let $x$ have $d$ children ($\text{degree}(x) = d$) and let its children be $c_1, c_2, \dots, c_d$, in the _order they were added_.

Then, the _size of the subtree rooted_ at $x$ is:

$$\text{size}(x) = 1 + \text{size}(c_1) + \text{size}(c_2) + \dots + \text{size}(c_d) = 1 + \sum_{i=1}^{d} \text{size}(c_i)$$

Then by the **inductive hypothesis**, each child satisfies:

$$
\text{size}(c_i) \geq F_{\text{degree}(c_i) + 2}
$$

Therefore

$$\text{size}(x) \geq 1 + \sum_{i=1}^{d} F_{\text{degree}(c_i) + 2}$$

To derive a meaningful lower bound, we must now find a _lower bound_ on each $\text{degree}(c_i)$.

## Bounding The Degree & Size

Each child $c_i$ became a child of $x$ during a `consolidate` operation, which only _merges trees of equal degree_.

- Suppose $c_i$ was the $i$-th child added, i.e. $x$ already had $i - 1$ children
- Therefore, just before merging with $c_i$, $\text{degree}(x) = i - 1$.
- At the time of merging, $\text{degree}(x) = \text{degree}(c_i) = i - 1$

However, due to `decrease-key`, $c_i$ might have _lost at most one child_ (any more would cause it to be _cut and moved to the root list_). So we conservatively say:

$$\text{degree}(c_i) \geq i - 2$$

This bound can be substituted back to _bound the size of_ $x$

$$
\begin{aligned}
\text{size}(x)
&\geq 1 + \sum_{i=1}^{d} F_{\text{degree}(c_i) + 2} \\
&\geq 1 + \sum_{i=1}^{d} F_{(i - 2) + 2} \\
&\geq 1 + 0 + \sum_{i=1}^{d} F_i \\
&\geq 1 + F_0 + \sum_{i=1}^{d} F_i \\
&\geq 1 + \sum_{i=0}^{d} F_i
\end{aligned}
$$

We now use the identity:

$$\sum_{i=0}^{k} F_i = F_{k+2} - 1$$

So:

$$\text{size}(x) \geq 1 + (F_{d+2} - 1) \geq F_{d+2}$$

Thus, the subtree rooted at any node $x$ with degree $d$ contains at least $F_{d+2}$ nodes.

## Maximum Degree And Efficiency

From above, for any node in a Fibonacci heap with degree $d$,

$$ \text{size}(x) \geq F_{d+2} $$

We also know that Fibonacci numbers grow exponentially with the golden ratio $\varphi = \frac{1 + \sqrt{5}}{2}$:

$$ F_{d+2} \geq \varphi^d $$

Now, suppose the Fibonacci heap has $n$ nodes total. Since $\text{size}(x) \leq n$, we get:

$$ n \geq \text{size}(x) \geq F_{d+2} \geq \varphi^d $$

Taking logs:

$$ d \leq \log_\varphi n $$

This proves the **maximum degree** $D(n)$ of any node in a Fibonacci heap is bounded by $\log_{\varphi} n$. This $O(\log n)$ bound directly ensures efficient `extract-min` and `consolidate` operations by _limiting the number of distinct degrees in the root list_.
