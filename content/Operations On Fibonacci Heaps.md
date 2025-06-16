---
parent:
  - "[[FIT3155 - Advanced Data Structures And Algorithms (2025S1)]]"
category:
  - 7 - Fibbonaci Heap
order: 4
---

The strength of **Fibonacci heaps** lies in their use of [[Circular Doubly Linked List|circular doubly linked lists]] and _lazy restructuring_, which enables _constant-time operations_ and _amortized complexities_.

> [!TIP]- As with binary heaps, Fibonacci heaps do not support efficient search. Therefore, operations like `decrease-key` and `delete` assume direct access to the node, not just its key.
>
> In practice, an auxiliary structure (e.g. a dictionary) is often used to map keys to nodes, allowing amortised constant-time lookup at the cost of linear additional space.

## Merge Operation

The `merge` operation _combines two Fibonacci heaps_, $H_1$ and $H_2$, by joining their **root lists**, i.e. _concatenating two circular doubly linked lists_:

1. Bi-directionally, connect the **rightmost sibling** of $H_1$ to the **leftmost sibling** of $H_2$
2. Bi-directionally, connect the **leftmost sibling** of $H_1$ to the **rightmost sibling** of $H_2$.
3. Set `H.min` as the `min(H₁.min, H₂.min)`

Since root lists are _circular_ and _accessible via their minimum nodes_, merging takes $O(1)$ time.

> [!EXAMPLE]- Example Of Merging
>
> > [!MULTI-COLUMN]
> >
> > ![[fibonacci_heap_merge_example_before.png]]
> >
> > ![[fibonacci_heap_merge_example_after.png]]
>
> Node `7` (rightmost in $H_1$) is connected to node `33` (leftmost in $H_2$), and node `4` (rightmost in $H_2$) connects back to the leftmost of $H_1$. `H.min` is updated to the smaller of the two minimums.

## Insertion Operation

The `insert` operation _adds a new node_ to a Fibonacci heap $H$ in $O(1)$ time as follows:

1. Access the heap via the `H.min` pointer
2. _Insert the new node_ into the `root_list`, typically as the left sibling of `H.min`
3. If the _new node's key is smaller_ than `H.min`, update `H.min` to point to the new node.

Insertion is done to the left for consistency, though the _position is arbitrary_ due to the unordered nature of the root list.

> [!EXAMPLE]- Example Of Insert
>
> ![[fibonacci_heap_insertion_example.png]]

## Extract-Min Operation

The `extract-min` operation _removes the node with the minimum key_ from the Fibonacci heap:

1. Identify the **minimum node** via the `H.min` pointer.
2. _Remove this node_ from the root list via `delete` operation.
3. _Promote all its children_ to the root list in $O(1)$ via pointer manipulation
	- The children, stored in a _circular doubly linked list_, are _spliced directly into the root list_.
	- This involves **reconnecting**:
		- The _leftmost child_ to the _node left of the removed node_, and
		- The _rightmost child_ to the _node right of the removed node_.
	- Each promoted child's `parent` pointer is set to `null`.
4. Set `H.min` to temporarily to the right sibling of `H.min`
5. Run the `consolidate` operation to _merge trees of the same degree_

Before **consolidation**, the root list may contain _multiple trees of the same degree_. Afterward, the heap maintains _at most one tree per degree_, restoring the Fibonacci heap properties.

> [!EXAMPLE]- Example Of Extract Min
>
> ![[fibonacci_heap_extract_min_example.png]]

## Consolidation Operation

The `consolidate` operation _merges trees of the same degree_ to ensure the heap contains _at most one tree of any given degree_, maintaining the Fibonacci heap properties. It only executes after an `extract-min` operation.

1. Initialise an **auxiliary array** `A` of size $\lfloor \log_2 n \rfloor + 1$ with `null`, where `A[d]` stores a pointer to a tree root of degree `d`.
2. Initialise `current = H.min` for _node traversal_ and `final = current.left` to _check when a full cycle is complete_.
3. Traverse _each node in the root list_, ensuring there is _at most one tree of any degree_
	- Let `x = current` and `d = current.degree`
	- If `x` is the first tree encountered with degree `d` (i.e. `A[d] = null`) then:
		- Set `A[d] = x`
		- Point `current` to the next distinct node in the root list.
		- If `current = final`, a _full cycle is complete_, and _at most one tree of any degree exists_.
	- Else if another node `y` has already been encountered with degree `d` (`A[d] != null`) then:
		- **Merge** (consolidate) the two trees together, maintaining the heap-property.
		- Set `A[d] = null`
		- Point `current` to the root of the merged tree.
4. Additionally, during traversal, keep track of the _minimum root encountered_, and update `H.min`.

The amortised **time complexity** of `consolidate` and `extract-min` is $O(\log N)$. This, along with the **space complexity** of `A`, is due to the fact that the _maximum degree of any node_ in a Fibonacci heap is $O(\log N)$ — [[Why Fibonacci Numbers Appear in Fibonacci Heaps|see proof]]

> [!EXAMPLE]- Example Of Consolidate
>
> Using the above example of `extract-min`, initialise an auxiliary array of size $\lfloor(\log_2(14))\rfloor+1 = 4$ and initialise `current = 17` and `final = current.left = 38`
>
> ![[fibonacci_heap_consolidate_example_1.png|]]
>
> The root node at `current = 17` has degree $1$, and `A[1]` is empty, thus set `A[1] = current = 17`, and point `current` to the right sibling `24`
>
> ![[fibonacci_heap_consolidate_example_2.png]]
>
> The same applies for `current = 24` and `current = 23`. After those nodes, `current = 7`
>
> ![[fibonacci_heap_consolidate_example_3.png]]
>
> The root node at `current = 7` has degree $0$, but `A[0] = 23` so merge (consolidate) these trees whilst maintaining min-heap property. As `7 < 23`, node `23` becomes the child of node `7`.
>
> Lastly set `A[0]` to empty, and point `current` to the root of the merged tree i.e. `current = 7`
>
> ![[fibonacci_heap_consolidate_example_4.png]]
>
> The same applies for the next two iterations as `current = 7` has degree $1$ (`A[1] = 17`), and then when merged would have degree $2$ (`A[2] = 24`), resulting in a merged tree of degree $3$ (`A[3] = null`).
>
> ![[fibonacci_heap_consolidate_example_5.png]]
>
> Continue this process until all nodes have been checked, i.e. `current = final`
>
> ![[fibonacci_heap_consolidate_example_6.png]]^239081

## Decrease-Key Operation

The `decrease-key` operation in a Fibonacci heap _reduces the key of a given node_ to a _new, smaller value_:

**Case 1:** When `decrease-key(x -> y)` does _not violate the heap property_ i.e. `parent < y`

 1. Simply _decrease the key on this node_. No restructuring is required.

**Case 2:** When `decrease-key(x -> y)` does _violate the heap property_ i.e. `parent > y`

1. _Promote the subtree_ rooted at `y` (previously `x`) to the `root_list`
2. Update `H.min` if necessary
3. If `y` was marked before, _unmark it after promoting_.
4. If the `parent` was originally unmarked (i.e. hasn't yet lost a child) _mark it_ to indicate that _it has lost a child_.
5. Else if the `parent` was marked, _repeat this promotion process_ with the `parent` node.

The amortised complexity of `decrease-key` is $O(1)$

> [!NOTE]- Note that if the parent at the root lost a child, there is no need to mark it
>
> However, due to `extract-min`/`consolidate`, there could _appear a node in the root list that is marked_.
>
> It is important that during `extract-min`/`consolidate`, the mark is never altered as it impacts the amortised analysis.

> [!EXAMPLE]- Example of Decrease-Key (Case 1)
>
> For the resultant tree of the consolidate example, if node `17` were to be reduced to `9` (i.e. `decrease-key(17, 9)`), the parent of this node `7` is still less than `9`, so the min-heap property is maintained and no restructuring is required.

> [!EXAMPLE]- Example Of Decrease-Key (Case 2)
>
> For the resultant tree of the consolidate example:
>
> **2A —** If `46` were to be reduced to `15`, then the min-heap property is violated as its parent `24 > 15`. To address this violation:
>
> - Promote the subtree rooted at `15` to the `root_list`, no need to update `H.min`
> - Since parent `24` was originally unmarked (i.e., hasn't yet lost a child), mark it.
>
> ![[fibonacci_heap_decrease_key_example_2a.png]]
>
> **2B —** If `35` were to be reduced to `5`, then the min-heap property is violated as its parent `26 > 5`. Additionally, the parent has already been marked, to address this:
>
> - Promote the subtree rooted at `5` to the `root_list` and update `H.min` since `5 > 7`
> - Since parent `26` was originally marked (i.e., has lost a child), then repeat this process with `26`.
>
> ![[fibonacci_heap_decrease_key_example_2b_1.png]]
>
>
> - Promote the subtree rooted at `26` to the `root_list` and unmark it.
> - Since the parent `24` was originally marked repeat this process with it.
>
> ![[fibonacci_heap_decrease_key_example_2b_2.png]]
>
> - Promote the subtree rooted at `24` to the `root_list` and unmark it
> - Since its parent `7` was originally unmarked, we would normally mark it, but as its in the root, we can let it be.
>
> ![[fibonacci_heap_decrease_key_example_2b_3.png]]

## Delete Operation

The `delete` operation _deletes some specified node_ from the Fibonacci Heap. It can be done simply by:

1. `decrease-key` the node to $-\infty$
2. `extract-min`

This removes the node in amortised $O(\log N)$ time
