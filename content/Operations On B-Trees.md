---
parent:
  - "[[FIT3155 - Advanced Data Structures And Algorithms (2025S1)]]"
category:
  - 9 - B-Trees
order: 2
---

## Retrieval (Search)

**Searching** in a **B-Tree** follows the same principles as in a [[Binary Search Tree]], but with **multi-way branching** due to each node having $t \geq 2$ children.

The algorithm _recursively descends the tree_ based on comparisons:

- As each node contains _multiple keys sorted_, a **binary search** within the node is used to _locate the appropriate interval_ for the target key.
- If the key _matches one in the node_, the search **terminates successfully**.
- If not, the key must _lie between two existing keys_ or _fall outside the key range_ and the algorithm follows the _child pointer that covers that range_.
- If the correct child _does not exist_ (i.e. the current node is a **leaf**), the search **terminates unsuccessfully**.

This structure enables _fast lookups_ with minimal disk reads, as each node access potentially narrows the _search range significantly_.

> [!EXAMPLE]- Example Of Search
> ![[search_b_trees_example.png]]

## Inserting Into A B-Tree

**Insertion** in a **B-Tree** involves _traversing_ to the **appropriate leaf node** and _placing the new key_, while preserving all **B-tree properties**, particularly:

1. No node exceeds its _maximum key capacity_ and,
2. All leaves remain at the _same depth_ (i.e., the tree stays _balanced_).

Therefore, the algorithm cannot _insert into a full node_ or _create arbitrary new leaves_. Instead, it follows a **proactive strategy**:

1. _Traverse_ from the **root** to the **appropriate leaf**, making _comparisons as in a standard search_.
2. _Before descending_ into any child node, check if it is **full** (i.e., contains $2t - 1$ keys).
3. If a node is full, do not step on it, _split it before descending_:
	1. _Divide_ the node into two around its **median key**.
	2. _Promote_ the median key to the **parent node**, which is _guaranteed to have space_ due to this proactive strategy.
4. After all necessary splits, _descend_ to the correct **non-full leaf** and _insert the new key_ in sorted order (using **binary search** to find the _insertion point_).

This algorithm never _descend into a full node_, allowing insertion _without violating_ the B-tree's degree constraints. Additionally, as the tree's height increases from the **root** (when it splits), the leaves are _always at the same depth_.

> [!NOTE]- Splitting Preserves B-Tree Bounds
>
> - A full node has $2t−1$ keys. When split, one key is promoted to the parent, and the remaining $2t−2$ keys are divided evenly into two nodes with $t−1$ keys each, satisfying the lower and upper bounds. This will always be a clean split.
> - When a _new root_ is created during a split, it starts with just _one key_. This is valid, as the **root is exempt** from the minimum key constraint.

## Deletion

**Deletion** in a **B-Tree** is analogous to insertion but must _avoid descending into nodes_ with the _minimum number of keys_ ($t - 1$), to prevent _underflow_. The **root** is once again, _exempt from this restriction_.

Deletion is handled through **three main cases**:

### Case 1: `x` Is At A Leaf Node With $>t-1$ Keys

If the element to delete, `x`, is at a **leaf node** that is _not at minimum capacity_ ($>t - 1$), then simply _delete `x`_. This is the _only case where deletion occurs_, all other cases eventually _transform_ into this one.

### Case 2: `x` Is In An Internal Node

If `x` is in an **internal node**, then replace `x` with a suitable _in-order replacement_:

- **Case 2a:** If the _left child_ of `x` has $> t - 1$ keys (more than the lower bound):
    - Find the _predecessor_ `w` in the left subtree, replace `x` with `w`, and _recursively delete_ `w`.
- **Case 2b:** If the _right child_ of `x` has $> t - 1$ keys (more than the lower bound):
    - Find the _successor_ `y` in the right subtree, replace `x` with `y`, and _recursively delete_ `y`.
- **Case 2c:** If both children have exactly $t - 1$ keys:
    - _Merge_ `x` and its two children into a _single node_, then _recursively delete_ `x`.

When both children exceed the lower bound, either **Case 2a** or **2b** may be chosen.

### Case 3: Descending Into A Subtree With $t−1$ Keys

If the _recursive deletion path_ reaches a subtree containing a _child node with exactly $t - 1$ keys_ (the lower bound), the algorithm must first _ensure the node has sufficient keys_ to _avoid underflow_ before descending further.

- **Case 3a:** If the subtrees immediate sibling has $> t - 1$ keys (i.e. more than the lower bound):
	- Let $T_k$ be the deficient child (with $t - 1$ keys), and $T_{k+1}$ or $T_{k-1}$ be the richer sibling (with $> t - 1$ keys).
	- Perform a **rotation** among the triple $(T_k,\ \text{parent key},\ T_{k+1})$ as follows:
		1. Move the _appropriate parent key_ down into $T_k$ to restore capacity.
		2. Promote the _leftmost key_ from $T_{k+1}$ (or _rightmost_ from $T_{k-1}$) into the parent to _preserve key order_.
		3. _Reassign child pointers_ accordingly: the _leftmost/rightmost subtree_ associated with the _promoted key_ must be transferred to the _rotated key_ in $T_k$.
- **Case 3b:** If the subtrees immediate sibling has $t - 1$ keys
	- _Merge_ the _node_ with its _immediate sibling_ and the _separating parent key_ into a _single node_.
		- This new merged node will have $2t - 1$ keys, satisfying all constraints
	- If the _parent was the root_ and _becomes empty_, the _merged node becomes the root_ (the _trees height decreases_).

> [!NOTE] A "sibling" refers to the adjacent subtree of a shared parent key.

## Complexity Analysis

Let $n$ be the total number of keys in the B-tree, and $t$ the minimum degree.

**Height**

The height of a B-tree is $O(\log_t n)$ because each node has at least $t$ children (except possibly the root), leading to _exponential growth in capacity as the depth increases_.

**Time Complexity**

Searching requires $O(\log_t n)$ node accesses, with each node searched using **binary search** in $O(\log t)$ time. The combined complexity is $O(\log_t n + \log t) = O(\log n)$.

Insertion involves _traversing from root to leaf_ over $O(\log_t n)$ levels. At most _one split occurs per level_, each costing $O(t)$. Thus, the total insertion complexity is $O(t \log_t n)$.

Deletion also descends $O(\log_t n)$ levels and may perform _merges or rotations_ costing $O(t)$ per level. This results in an overall complexity of $O(t \log_t n)$.

**Space Complexity**

A B-tree stores all $n$ keys distributed across its nodes, each containing between $t-1$ and $2t-1$ keys, resulting in $O(n)$ space overall. The _node structure_ and _child pointers_ add only _constant overhead per key_, so the total space used _scales linearly_ with the number of stored keys.

> [!NOTE] Although node splits and merges cost $O(t)$, when $t$ is fixed, both insertion and deletion run in $O(\log n)$ time overall.

> [!TIP] In practice, $t$ is chosen large (e.g., $t = 100$) to keep tree height small and optimise cache and disk performance.
