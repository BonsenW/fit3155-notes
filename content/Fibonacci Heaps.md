---
parent:
  - "[[FIT3155 - Advanced Data Structures And Algorithms (2025S1)]]"
category:
  - 7 - Fibbonaci Heap
order: 3
---

Standard heap structures like [[Binary Heap Data Structure|binary heaps]] are inefficient for `merge` and `decrease-key` operations, taking _linear and logarithmic time_ respectively.

This reduces performance in algorithms with _frequent priority updates or heap merges_ like [[Dijkstra's Algorithm]], whose time complexity depends on the cost of `extract-min` and `decrease-key`:

$$ O(|V| \times \text{Time}_{\text{extract-min}} + |E| \times \text{Time}_{\text{decrease-key}}) $$

Using a **binary heap**, this becomes:

$$ O(|V| \log |V| + |E| \log |V|) \approx O(|E| \log |V|) $$

In contrast, **Fibonacci Heaps** reduce the _amortised cost_ of `decrease-key` to $O(1)$, while keeping `extract-min` at $O(\log |V|)$:

$$ O(|V| \log |V| + |E|) \approx O(|E|) $$

> [!WARNING] These notes assume a min-heap however all operations can be adapted to a max-heap.

## Fibonacci Heaps

A **Fibonacci Heap** is a _collection of heap-ordered trees_ where the **roots** are linked in a [[Circular Doubly Linked List]], and each node's **children** are connected in _their own circular doubly linked list_.

Each node stores:

- A `key` with an associated `payload`,
- Its `degree` (number of children)
- A `marked` flag (used in `decrease-key`), and
- Pointers to its `parent`, any one `child`, and its `left` and `right` siblings.

The heap is accessed via a pointer `min` referencing the _root with the minimum key_.

> [!ABSTRACT]- Node Structure Illustrations
> ![[fibonacci_heap_node_structure.png]]

> [!EXAMPLE]- Example Of Fibonacci Heaps
>
> Below is a **Fibonacci heap** with $5$ trees and $14$ elements. Each tree maintains the [[Binary Heap Data Structure#^800172|min-heap property]], and the `H.min` pointer references node `3`, the _smallest_ in the heap.
>
> ![[fibonacci_heap_example.png]]

## Design Of Fibonacci Heaps

An important invariant of Fibonacci heaps is that _no two trees in the root list can have the same degree_, however, it is only enforced during `extract-min` via the `consolidate` step.

This _lazy restructuring_ and utilisation of **circular doubly linked lists** achieves:

- _Amortised constant time_ for `insert` and `decrease-key` operations
- _Amortised logarithmic time_ for `extract-min` and `delete`
- _Constant time_ for `merge`

Though _more complex_ and _with higher overhead_, Fibonacci heaps support a _broader set of heap operations more efficiently_ than **binary** or **binomial heaps**, making them valuable for algorithms with _frequent priority updates_, like **Dijkstra's** or **Prim's**.
