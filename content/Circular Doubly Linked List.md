---
parent:
  - "[[FIT3155 - Advanced Data Structures And Algorithms (2025S1)]]"
category:
  - 7 - Fibbonaci Heap
order: 2
---

A **Circular Doubly Linked List** extends a standard **linked list** to allow efficient _insertion, deletion, and traversal_ in both directions.

Its _circular structure_ removes _edge cases at the ends_, making it ideal for complex data structures like **heaps** or **graphs**, where nodes _frequently move between lists_ or _are concatenated_.

## Structural Overview

Each node in a **Circular Doubly Linked List** contains:

- `value` — The _data_ stored in the node
- `prev` — A _pointer_ to the _previous node_ in the list
- `next` — A _pointer_ to the _next node_ in the list

The list forms a _loop_, enabling _continuous traversal without null references_, therefore, the _first nodes_ `prev` pointer, _links to the last node_, and the _last nodes_ `next` pointer, _links to the first node_.

Additionally, typically, only a `head` pointer is _maintained_ since any node is _reachable from any starting point_.

![[Circular Doubly Linked List-1.png]]

## Operations & Implementation Details

The circular, symmetric design _simplifies many operations_, often achieving $O(1)$ time via _pointer manipulation_. These operations proceed smoothly, with only slight edge cases like _empty lists_ or _updating head pointers_.

**Insertion of a Value After Any Node**

- The `new_node` bi-directionally points to the `next_node` of `ref_node`
- The `ref_node` bi-directionally points to the `new_node`
- Assign head pointers if the list was _empty before_ insertion

**Deletion Of A Node `x`**

- The node previous to `x` bi-directionally points to the node after `x`
- Reassign head pointers for when _head/tail is removed_

**Concatenation Of Two CDLLs `A` and `B`**

- Connect the tail of `A` to the head of `B` bi-directionally
- Connect the tail of `B` to the head of `A` bi-directionally.
