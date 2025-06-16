---
parent:
  - "[[FIT3155 - Advanced Data Structures And Algorithms (2025S1)]]"
category:
  - 9 - B-Trees
order: 1
---

Large databases that _can't fit in memory_ are often stored on _external drives like HDDs_. An issue with this is that _disk access is painfully slow_ compared to CPU and RAM. 

Since disk reads happen in _chunks_ (**pages**), the goal is to _minimise how often the disk is accessed_.

Unlike [[Binary Search Tree|binary search trees]], which can require many _small reads_, **B-trees** are _multi-way search trees_ designed to _reduce the number of disk accesses_ by _grouping data_ to fit neatly into pages, making _each read more efficient_.

## B-Trees

A **B-tree** is a _self-balancing, rooted search tree_ that generalises **binary search trees (BSTs)** by allowing each internal node to have _more than two children_.

An arbitrary node in a B-Tree stores $n$ **keys/elements** in _non-decreasing order_: $k_1 < k_2 < \dots < k_n$, and has $n + 1$ **pointers to subtrees**: $T_1,\ T_2,\ \dots,\ T_n,\ T_{n+1}$ that _divide the key space into intervals_.

![[b_tree_node.png]]

For example, a node with $3$ keys will have $4$ children, each pointing to a _range of values_ that fall _between or outside the keys_. The keys act as _decision boundaries_, guiding _searches, insertions, and deletions_ to the correct subtree.

## Properties Of B-Trees

1. Each successive triplet $(k_i,\ T_i,\ T_{i+1})$ behaves like a _node of a binary tree_ and satisfies the BST property: ${T_i} < k_i < {T_{i+1}}$

These pointers to $T_i$ and $T_{i+1}$ divide the _key space into intervals_, values in the **leftmost subtree** are _less than the first key_, values _in between keys fall into corresponding subtrees_, and values in the **rightmost subtree** are _greater than the last key_.

2. All **leaves** have the _same depth_ from the root, making the **tree strictly balanced**

A B-Tree _maintains its balance_ by ensuring that all leaf nodes _appear at the same depth_, and it maintains balance dynamically by _growing or shrinking from the root_ during insertions and deletions.

3. Internal nodes have a **minimum** and **maximum** number of keys based on the tree's order.

The bounds are determined by a fixed parameter $t \geq 2$ and $2t$, known as the **minimum and maximum degrees** of the B-Tree.

By definition of **degree**, $t$ and $2t$ are the _minimum and maximum number of children_ any _internal node (except the root)_ must have. This means each node must store _at least $t−1$ keys_ and _at most $2t−1$ keys_.

Additionally, the **root** is _exempted_ from the **lower bound**, i.e. it _may have fewer_ than $t - 1$ keys. However, it must still conform to the **upper bound**. This enables the definition of _empty B-trees_ or _B-trees with one element (or any $x < t$)_.

> [!INFO]- This design keeps B-Trees shallow, reducing the number of required node (or disk) accesses for operations like search, insert and delete.
>
> This efficiency makes them effective for managing large volumes of sorted data, especially when that data lives on slow secondary storage like hard drives or SSDs, where minimising disk accesses is critical.
>
> E.g. filesystems, database indexing, and other high-performance, disk-backed systems

## Examples Of B-Trees

![[b_tree_example.png|Example B-Tree ($t = 3$) containing consonants of the English Alphabet]]

In this example, with a minimum degree of $t=3$, every **internal non-root node** must have _at least 3 children_ and thus _at least 2 keys_. The tree is **strictly balanced**, meaning _all leaves appear at the same depth_, and for _any given key_, all _elements in the left subtrees are smaller_, and _all elements in the right subtrees are larger_, preserving the search tree property.

The simplest B-Tree occurs when $t=2$, where each internal node may have _2, 3, or 4 children_ and _1, 2, or 3 keys_. This case is known as a **2-3-4 tree**. Interestingly, every **Red-Black Tree** can be seen as a binary encoding of a 2-3-4 tree.
