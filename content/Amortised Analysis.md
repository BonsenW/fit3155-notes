---
parent:
  - "[[FIT3155 - Advanced Data Structures And Algorithms (2025S1)]]"
category:
  - 8 - Amortised Analysis
order: 1
---

In algorithms and data structures, its important to _estimate the total time or cost_ of the _sequence of operations_ performed. However, doing so accurately is challenging:

- Summing **worst-case times** for each operation leads to _overly pessimistic estimates_.
- Summing **best-case times** for each operation leads to _overly optimistic estimates_..

The issue with **average-case analysis** is that it requires a _meaningful probability distribution over operation sequences_, which is _hard to define_, and even if defined, may still produce _unrealistic estimates-.

> [!INFO] Average case analysis can work for algorithms, but fails when it comes to data structures
>
> - For **algorithms** like sorting, average-case analysis assumes a _uniform distribution over inputs_.
> - For **data structures**, it's much harder to define a _realistic distribution over operation sequences_ because _usage patterns vary widely_ and depend on the _application context_.

## Introducing Amortised Analysis

**Amortized analysis** offers a more realistic way to reason about _per-operation cost_ by _analysing the total cost over any sequence of operations_.

- It focuses on the _average performance per operation_ across a _sequence_, not in isolation.
- This often yields _tighter bounds_ than worst-case analysis.
- The key idea is to _bound the total cost_ of all operations in the sequence, providing a more accurate per-operation estimate.

There are **three techniques of amortised analysis** to find a _bound on the true cost of a sequence of operations_:

1. **Aggregate Method** – Analyses the _total cost directly_ and _divides it by the number of operation_
2. **Accounting Method** – Assign _"credits" to operations_ to pay for _future expensive ones_.
3. **Potential Method** – Uses a _potential function_ to track _stored energy (cost) across operations_.

We illustrate the three amortisation techniques using a simple data structure: a **k-bit binary counter**.

## Aggregate Method

The **aggregate method** computes the _amortised cost per operation_ by analysing the _total cost of a sequence of operations_ $T(n)$, and then _dividing it evenly across all $n$ operations_:

$$\text{Amortized cost} = \frac{T(n)}{n}$$

This method is effective when a _clear bound on the total cost_ can be derived mathematically for _any valid sequence of operations_.

## Accounting Method

The **accounting method** treats the data structure as _coin-operated_, where each operation _pays for its cost_ using a fixed number of **coins**.

- _One coin_ corresponds to a _fixed amount of computation_ (an $O(1)$ effort).
- Each operation is assigned a _fixed number of coins_, this is the **amortised cost**.

If the amortised cost _exceeds_ the actual cost, the _extra coins_ are stored as **credit**, which can then be used to pay for _future expensive operations_.

The goal is thus to _allocate an amount of coins_ to some sequence of operation, such that:

- The data structure start with _zero credit_
- It _never goes into debt_ (i.e. it always has enough credit to cover real costs),

This amount defines the **amortised cost** of that operation.

If _no debt occurs across all possible operation sequences_, then the **total actual cost** is bounded by the **sum of amortised costs**, giving a tight upper bound on performance.

## Potential Method

Define:

- $D_i$ as the **state** of some _data structure_ after an $i$-th operation that _transforms the data structure_ from $D_{i-1}$ to $D_i$.
- $\tau_i$ as the **actual time** required to perform the $i$-th operation, and
- $a_i$ as the **amortised time** required to perform the $i$-th operation

Then over $n$ operations, the state evolves as:

$$
D_0 \xrightarrow[\tau_1]{a_1} D_1 \xrightarrow[\tau_2]{a_2} D_2 \xrightarrow[\tau_3]{a_3} \ldots \xrightarrow[\tau_n]{a_n} D_n
$$

The **potential method** aims to ensure the _total amortised cost bounds the total actual cost_:

$$\sum_{i=1}^n a_i \geq \sum_{i=1}^n \tau_i$$

### Potential Function

Define a **potential function** $\Phi$ that maps a state $D_i$ of the data structure to a real number $\Phi(D_i)$, called the _states potential_.

- Interpret _one unit of potential_ as sufficient to pay for _a constant unit of actual work_.
- This allows work to be _stored_ or _released_ across operations.

Then the **amortised cost** $a_i$ of the $i$-th operation can be defined as the _actual work plus the change in potential_:

$$
a_i = \tau_i + \Phi(D_i) - \Phi(D_{i-1})
$$

Summing over all $n$ operations results in:

$$
\sum_{i=1}^{n} a_i = \sum_{i=1}^{n} \tau_i + \Phi(D_n) - \Phi(D_0)
$$

This means that the **total amortised cost** equals the **total actual cost** plus the **net change in potential**.

> [!SUMMARY]- Derivation Of Above Formula
>
> We sum both sides over all $i = 1$ to $n$:
>
> $$
> \sum_{i=1}^{n} a_i = \sum_{i=1}^{n} \left[ \tau_i + \Phi(D_i) - \Phi(D_{i-1}) \right]
> $$
>
> Distribute the summation:
>
> $$
> \sum_{i=1}^{n} a_i = \sum_{i=1}^{n} \tau_i + \sum_{i=1}^{n} \left[ \Phi(D_i) - \Phi(D_{i-1}) \right]
> $$
>
> The second sum telescopes:
>
> $$
> \sum_{i=1}^{n} \left[ \Phi(D_i) - \Phi(D_{i-1}) \right] = \Phi(D_n) - \Phi(D_0)
> $$
>
> So we get:
>
> $$
> \sum_{i=1}^{n} a_i = \sum_{i=1}^{n} \tau_i + \Phi(D_n) - \Phi(D_0)
> $$

### Choosing The Potential Function $\Phi$

If $\Phi(D_n) \geq \Phi(D_0)$, the total amortised cost _overestimates_ the actual cost. So to ensure the amortised analysis yields a valid upper bound on the actual cost, we must have:

$$
\Phi(D_n) - \Phi(D_0) \geq 0
$$

This condition guarantees:

$$
\sum_{i=1}^{n} a_i \geq \sum_{i=1}^{n} \tau_i
$$

A common choice is to define a **non-negative potential function**:

$$
\Phi(D_i) \geq 0 \quad \text{for all } i, \quad \text{with } \Phi(D_0) = 0
$$

However, the **change in potential** between _successive operations_ can be _positive or negative_:

- $\Phi(D_i) - \Phi(D_{i-1}) > 0$ is an **overcharge**, a _surplus potential_ is stored for _future use_.
- $\Phi(D_i) - \Phi(D_{i-1}) < 0$ is an **undercharge**, previously _stored potential_ is used to _cover cost_.

Different valid potential functions may _yield different amortised costs_, but all must _upper bound the total actual cost_. The goal is to choose a $\Phi$ that gives the _tightest bound_.
