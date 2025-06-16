---
parent:
  - "[[FIT3155 - Advanced Data Structures And Algorithms (2025S1)]]"
category:
  - 4 - Linear Time Suffix Tree Construction
order: 2
---

**Ukkonen's Algorithm** is an [[Analysing Algorithms#Algorithms' Properties|online method]] for _constructing suffix trees in linear time_. It relies on three core ideas:

- **Suffix Links**
- **Four Optimisation Tricks**

The algorithm _incrementally_ builds an **implicit suffix tree** for each _prefix of `str[1...n]`_, and then _extends all suffixes_ with `$` to produce the **regular suffix tree**.

The **suffix links** are introduced to _speed up traversal_, and the **optimisation tricks** to _eliminate redundant computations_. Without them, the algorithm can degrade to $O(n^3)$ — worse than the _naive approach_.

## Incremental Construction Of Implicit Suffix Trees

Given a string `str[1...n]`, **Ukkonen's Algorithm** proceeds over $n$ phases:

- In **phase** $i$, the algorithm constructs the _implicit suffix tree_ for the prefix `str[1...i]` ($\mathcal{I}_{i}$)
- In **phase** $i+1$, it constructs $\mathcal{I}_{i+1}$ incrementally from $\mathcal{I}_{i}$ via **suffix extension**

A **suffix extensions** involves _extending each suffix_ `str[j...i]` ($1 \leq j \leq i + 1$) from the implicit suffix tree, to _include the new character_ `str[i+1]`. Specifically, it:

- **Locates** the _end of the path_ corresponding to the suffix `str[j...i]` in $\mathcal{I}_{i}$, then
- **Extends** this path by _appending_ `str[i+1]`, modifying the tree structure based on a **set of extension rules**.

After $n$ phases, $\mathcal{I}_n$ is converted to the **regular suffix tree** by appending the terminal symbol `$` and running one final phase ($n+1$). In practice, it's simpler to append `$` to `str[1...n]` at the start and run all $n+1$ phases directly.

## Suffix Extension Rules

**Suffix extension rules** determine how each suffix `str[j...i]` is _extended to incorporate the next character_ `str[i+1]`.

### Rule 1 — Leaf Extension

![[ukkonens_extension_rule_1_str.png]]

At suffix extension $j$ in phase $i+1$, if the substring `α = str[j...i]` has _not appeared_ prior to $j$, then, as _suffixes with common prefixes share the same path_, its path _must end_ at a **leaf**.

Thus, to accommodate the new character `str[i+1]`, a simple **leaf extension** is employed

%%
then _its path doesn't exist_ in $\mathcal{I}_{i}$.

- As _suffixes with common prefixes share the same paths_, the path for `str[j...i]` must end at a **leaf**
- Thus, to accommodate the new character `str[i+1]`, a simple **leaf extension** is employed. %%

> [!INFO] Rule 1 — Leaf Extension
>
> At suffix extension $j$ in phase $i+1$, if the path `str[j...i]` in $\mathcal{I}_{i}$ _ends at a leaf_, then extend that leaf by _adjusting the label of the edge_ to account for the added character `str[i+1]`.
>
> ![[ukkonens_extension_rule_1_tree.png]]

### Rule 2 Regular — Internal Split

![[ukkonens_extension_rule_2_regular_str.png]]

At suffix extension $j$ in phase $i+1$, if the substring `α` _has appeared_ prior to $j$, and the prior `a`'s were followed by the _same character_ `x`, then $\mathcal{I}_{i}$ contains a **root-to-leaf path** representing `α` followed by `x` (and any subsequent characters)

Thus, to accommodate the new character `str[i+1]`, the path for `α` must **split**.

> [!INFO] Rule 2 Regular — Internal Split
>
> At suffix extension $j$ in phase $i+1$, if:
>
> - The path `str[j...i]` in $\mathcal{I}_{i}$ _doesn't end at a leaf_ and,
> - The _next character_ in the path is some `x != str[i+1]`
>
> Then _split the edge_ after `str[j...i]` by inserting a new **internal node** `u` followed by a **leaf** numbered $j$, and _assigning the character_ `str[i+1]` as the _edge label_ between `u` and `j`
>
> ![[ukkonens_extension_rule_2_regular_tree.png]]

### Rule 2 Alternate — Internal Append

![[ukkonens_extension_rule_2_alternate_str.png]]

At suffix extension $j$ in phase $i+1$, if the substring `α` _has appeared_ prior to $j$, and the prior `a`'s were followed by _different characters_ `x` and `y`, then $\mathcal{I}_{i}$ contains a **root-to-leaf path** representing `α` ending at an **internal node**, which _branches out_ to both `x` and `y` (followed by any subsequent characters)

Thus, to accommodate the new character `str[i+1]`, another branch _is appended to the internal node_ after `α`

> [!INFO] Rule 2 Alternate — Internal Append
>
> At suffix extension $j$ in phase $i+1$, if:
>
> - The path `str[j...i]` in $\mathcal{I}_{i}$ _doesn't end at a leaf_ and,
> - The _next characters_ in the path are some `x, y != str[i+1]` and,
> - An _internal node already exists_ at the end of `str[j...i]`
>
> Then create a new **leaf** numbered $j$ _branching_ from the **internal node** `u`, and _assign the character_ `str[i+1]` as the _edge label_ between `u` and `j`
>
> ![[ukkonens_extension_rule_2_alternate_tree.png]]

### Rule 3 — Do Nothing

![[ukkonens_extension_rule_3_str.png]]

At suffix extension $j$ in phase $i+1$, if the substring `α` _has appeared_ prior to $j$, and the prior `a`'s were followed by _same characters_ `z = str[i+1]`, then $\mathcal{I}_{i}$ already contains a **root-to-leaf path** representing `α` followed by `str[i+1] = z`.

In this case, _no changes are required_ since the path `str[j...i+1]` is already present.

> [!INFO] Rule 3 — Do Nothing
>
> At suffix extension $j$ in phase $i+1$, if:
>
> - The path `str[j...i]` in $\mathcal{I}_{i}$ _doesn't end at a leaf_ and,
> - The _next characters_ in the path is `str[i+1]`,
>
> Then `str[i+1]` is already in the tree, and no further action is needed
>
> ![[ukkonens_extension_rule_3_tree.png]]

## Naive Implicit Suffix Tree Construction

The following presents a _base implementation_ of **Ukkonen's algorithm**, without any _optimisation_.

```python
def implicit_suffix_tree(str):
	n = len(str)
	Construct I₁
	for i from [1...n-1]:
	    # Begin PHASE i + 1
	    for j from [1...i+1]
		    # Begin EXTENSION j
		    Follow the path str[j...i] from the root in the current state of the implicit suffix tree
		    Extend this path by appending str[i+1] using the suffix extension rules
	    # str[j...i+1] is now in the tree
		# end of phase i+1 (I_{i+1} computed)
```

In each phase, the algorithm makes up to $i+1$ _extensions_, and _finding the end of each path_ `str[j...i]` takes up to $O(i - j + 1)$ time. Summing all _character traversals_ across $n + 1$ phases gives a **worst case time complexity** of $O(n^3)$.

Although this implementation is inefficient, its structure mirrors Ukkonen's algorithm, which is derived by _refining this approach to achieve linear time_.

> [!EXAMPLE]- Example Of Constructing An Implicit Suffix Tree
>
> Given a string `str[1...7] = abaaba$`, constructing an implicit suffix tree (using [[Suffix-Based Tree Data Structures#Space Efficient Representation|space-efficient]] representation) goes as follows:
>
> > [!CHECK]- Phase $i+1 = 0$ | Prefix `ε`
> >
> > Initially at phase $0$, the implicit suffix tree $\mathcal{I}_{0}$ contains no edges or suffixes, only the root node.
> >
> > ![[base_ukkonen_example_0.png]]
>
> > [!CHECK]- Phase $i+1 = 1$ | Prefix `a`
> >
> > At phase $1$, each suffix `str[j...i]` is extended by character `str[i+1] = str[1] = a`.
> >
> > The first extension $j = 1$, extends the path `str[1...0] = ""` by `a`. This can be considered a "base case", as $\mathcal{I}_{0}$ only contains the root, so `str[1]` is never present in the tree.
> >
> > As the path ends at an internal node (the root), **rule 2 alternate** applies: a new leaf labelled $j=1$ is added directly to the root, with the edge label being `str[i+1] = a`
> >
> > ![[base_ukkonen_example_1.png]]
>
> > [!CHECK]- Phase $i+1 = 2$ | Prefix `ab`
> >
> > At phase $2$, each suffix `str[j...i]` is extended by `str[2] = b`.
> >
> > Extension $j = 1$ extends the path `str[1...1] = a` by `b`, forming `str[j...i+1] = str[1...2] = ab`. As the path ends at a leaf, **rule 1** applies: the leaf is extended by adjusting the edge endpoint to $i + 1 = 2$.
> >
> > ![[base_ukkonen_example_2_1.png]]
> >
> > Extension $j = 2$ extends the path `str[2...1] = ""` by `b`. As this path is non-existent in the tree, **rule 2 alternate** applies.
> >
> > ![[base_ukkonen_example_2_2.png]]
>
> > [!CHECK]- Phase $i+1 = 3$ | Prefix `aba`
> >
> > At phase $3$, each suffix `str[j...i]` is extended by `str[3] = a`.
> >
> > Extension $j = 1$ extends the path `str[1...2] = ab` by `a`, forming `aba`. As the path ends at a leaf, **rule 1** applies.
> >
> > ![[base_ukkonen_example_3_1.png]]
> >
> > Extension $j = 2$ extends the path `str[2...2] = b` by `a`, forming `ba`. As this path, ends at a leaf, **rule 1** applies.
> >
> > ![[base_ukkonen_example_3_2.png]]
> >
> > Extension $j = 3$ extends the path `str[3...2] = ""` by `a`, forming `a`. As the path `str[j...i+1] = str[3...3] = a` already exists in the tree, **rule 3** applies: no changes are needed.
>
> > [!CHECK]- Phase $i+1 = 4$ | Prefix `abaa`
> >
> > At phase $4$, each suffix `str[j...i]` is extended by `str[4] = a`.
> >
> > Extension $j = 1$ extends the path `str[1...3] = aba` by `a`, forming `abaa`. As the path ends at a leaf, **rule 1** applies.
> >
> > ![[base_ukkonen_example_4_1.png]]
> >
> > Extension $j = 2$ extends the existing path `str[2...3] = ba` by `a`, forming `baa`. As this path, ends at a leaf, **rule 1** applies.
> >
> > ![[base_ukkonen_example_4_2.png]]
> >
> > Extension $j = 3$ extends the path `str[3...3] = a` by `a`, forming `aa`. The path `a` exists implicitly (ends in the middle of an edge, not at a leaf, nor an internal node), therefore **rule 2 regular** applies: an internal node is created after `a`, and two edges are appended one for the previous`baa`, and a new edge for `a`.
> >
> > ![[base_ukkonen_example_4_3.png]]
> >
> > Extension $j = 4$ extends the path `str[4...3] = ""` by `a`, forming `a`. As the path `str[4...4] = a` already exist, **rule 3** applies.
>
> > [!CHECK]- Phase $i+1 = 5$ | Prefix `abaab`
> >
> > At phase $5$, each suffix `str[j...i]` is extended by `str[5] = b`.
> >
> > Extension $j = 1$ extends the path `str[1...4] = abaa` by `b`, forming `abaab`. As the path ends at a leaf, **rule 1** applies.
> >
> > ![[base_ukkonen_example_5_1.png]]
> >
> > Extension $j = 2$ extends the path `str[2...4] = baa` by `b`, forming `baab`. As this path, ends at a leaf, **rule 1** applies.
> >
> > ![[base_ukkonen_example_5_2.png]]
> >
> > Extension $j = 3$ extends the path `str[3...4] = aa` by `b`, forming `aab`. As this path, ends at a leaf, **rule 1** applies.
> >
> > ![[base_ukkonen_example_5_3.png]]
> >
> > Extension $j = 4$ extends the path `str[4...4] = a` by `b`, forming `ab`. As the path `ab` already exists, **rule 3** applies.
> >
> > Extension $j = 5$ extends the path `str[5...4] = ""` by `b`, forming `b`. As the path `b` already exists, **rule 3** applies.
>
> > [!CHECK]- Phase $i+1 = 6$ | Prefix `abaaba`
> >
> > At phase $6$, each suffix `str[j...i]` is extended by `str[6] = a`.
> >
> > Extension $j = 1$ extends the path `str[1...5] = abaab` by `a`, forming `abaaba`. As the path ends at a leaf, **rule 1** applies.
> >
> > ![[base_ukkonen_example_6_1.png]]
> >
> > Extension $j = 2$ extends the path `str[2...5] = baab` by `a`, forming `baaba`. As this path, ends at a leaf, **rule 1** applies.
> >
> > ![[base_ukkonen_example_6_2.png]]
> >
> > Extension $j = 3$ extends the path `str[3...5] = aab` by `a`, forming `aaba`. As this path, ends at a leaf, **rule 1** applies.
> >
> > ![[base_ukkonen_example_6_3.png]]
> >
> > Extension $j = 4$ extends the path `str[4...5] = ab` by `a`, forming `aba`. As the path `aba` already exists, **rule 3** applies.
> >
> > Extension $j = 5$ extends the path `str[5...5] = b` by `a`, forming `ba`. As the path `ba` already exists, **rule 3** applies.
> >
> > Extension $j = 6$ extends the path `str[5...5] = ""` by `a`, forming `a`. As the path `a` already exists, **rule 3** applies.
>
> > [!CHECK]- Phase $i+1 = 7$ | Prefix `abaaba$`
> >
> > At phase $7$, each suffix `str[j...i]` is extended by `str[7] = $`.
> >
> > Extension $j = 1$ extends the path `str[1...6] = abaaba` by `$`, forming `abaaba$`. As the path ends at a leaf, **rule 1** applies.
> >
> > ![[base_ukkonen_example_7_1.png]]
> >
> > Extension $j = 2$ extends the path `str[2...6] = baaba` by `$`, forming `baaba$`. As this path, ends at a leaf, **rule 1** applies.
> >
> > ![[base_ukkonen_example_7_2.png]]
> >
> > Extension $j = 3$ extends the path `str[3...6] = aaba` by `$`, forming `aaba$`. As this path, ends at a leaf, **rule 1** applies.
> >
> > ![[base_ukkonen_example_7_3.png]]
> >
> > Extension $j = 4$ extends the path `str[4...6] = aba` by `$`, forming `aba$`. As the path exists implicitly, **rule 2 regular** applies.
> >
> > ![[base_ukkonen_example_7_4.png]]
> >
> > Extension $j = 5$ extends the path `str[5...6] = ba` by `$`, forming `ba$`. As the path exists implicitly, **rule 2 regular** applies.
> >
> > ![[base_ukkonen_example_7_5.png]]
> >
> > Extension $j = 6$ extends the path `str[5...6] = a` by `$`, forming `a$`. As the path ends at an internal node, **rule 2 alternate** applies.
> >
> > ![[base_ukkonen_example_7_6.png]]
> >
> > Extension $j = 7$ extends the path `str[6...6] = ""` by `$`, forming `$`. As the path ends at an internal node, **rule 2 alternate** applies.
> >
> > ![[base_ukkonen_example_7_7.png]]
>
> The additional phase $i+1 = 7$ is no different to any other phase, and constructs the **explicit suffix tree** for `str[1...7 = abaaba$`.
