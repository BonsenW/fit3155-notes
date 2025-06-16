---
parent:
  - "[[FIT3155 - Advanced Data Structures And Algorithms (2025S1)]]"
category:
  - 4 - Linear Time Suffix Tree Construction
order: 3
---

In phase $i+1$, the **naive method** traverses $O(i^2)$ characters, since each extension $j$ follows the path`str[j...i] `from the root. The next extension $j+1$ follows `str[j+1...i]`, which _overlaps entirely with the previous path_ except for `str[j]`.

This _redundancy_ can be avoided using **shortcuts** that exploit the _shared structure between successive extensions_ to _avoid repeated traversal_.

## Suffix Links

A **suffix link** is a _pointer from one internal node_ `u` to _another internal node_ `v` in an implicit suffix tree, where:

- The path to `u` is labelled by `str[j...k−1]`
- The path to `v` is labelled by `str[j+1...k−1]`

If the path `str[j...k−1]` is _decomposed_ into `x = str[j]` and `β = str[j+1...k−1]`, so that `str[j...k−1] = xβ`. Then if an _internal node's path_ corresponds to `xβ`, its **suffix link** points to the node whose path is `β`.

These links serve as **shortcuts** that _speed up traversal_ by _removing the need to re-traverse shared substrings_.

![[suffix_link_tree_diagram.png]]

> [!INFO]- Corner Cases To Consider
>
> - If the path from `r` to `u` yields a single character substring, the path from `r` to `v` will yield an empty substring (i.e. `r = v`)
> - If `u = r` then the substring traverse is empty, and so `v = r` as well, therefore the root always links to itself.

> [!EXAMPLE]- Example Of A Suffix Link
>
> In the implicit suffix tree for `str[1...8] = abacabad`, examining each internal node reveals the suffix links:
>
> - The path from `r` to `u` represents the substring _"a"_ (`x = a`, `β = ε`) and has a **suffix link** pointing back to the root `r`, as it follows the initial path.
> - The path from `r` to `w` represents the substring _"ba"_ (`x = b`, `β = a`) and has a **suffix link** pointing back to `u`, which corresponds to the path `β = a`.
> - The path from `r` to `v` represents the substring _"aba"_ (`x = a`, `β = ba`) and has a **suffix link** pointing back to `w`, which corresponds to the path `β = ba`.
>
> ![[example_suffix_link_tree.png]]

### Active Node & Remainder

In any given extension:

- The **active node** is the _internal node at the end of the path `str[j...k-1]`_ under whose _direct edge_ the _suﬃx extension rules are applied_.
- The **remainder** is the substring `str[k...i]` _remaining below the active node_, and _before the extended character_ `str[i+1]`.

These variables are used to keep track of the **extension point**—the _point in the tree_ where the _next extension rule is applied_ (i.e. the _end of the path_ labelled `str[j...i]`).

> [!NOTE]- If the active node is the root, the remainder is updated by removing the first character of the current substring
>
> - The **remainder** is the _portion of the string that remains to be extended_.
> - When the **active node** is the **root**, its **suffix link** points to _itself_.
> - The suffix link points to a node with _one less character_ (the first character) in its path
> - This leads to the _removal of the first character_ from the remainder
> - E.g. if the active node is `r` and the remainder is `str[k...i] = cabad`, following the suffix link updates the remainder to `str[k+1...i] = abad`, discarding `c`.

## Using Suffix Links

Starting at extension $j = 1$ of phase $i+1$, there _isn't enough information_ to use **suffix links**, the algorithm must first _naively locate_ the initial **extension point** by _traversing the tree from the root_.

### First Extension Of A Phase

> [!INFO] The First Extension of a Phase is Always Rule 1
>
> At the start of any phase $i + 1$, the **first extension** ($j = 1$) always follows **Rule 1**.
>
> This is because the _longest existing path in the tree at this point_ is `str[1...i]`, which ends at a **leaf** and has not yet been extended.
>
> Therefore, the next character `str[i+1]` is simply appended to this leaf.
>
> This behaviour follows from a more _general structural property of suffix trees_—see **Lemma 2**.

This provides a _guaranteed, well-structured starting point_ for the phase as, since the path ends at a **leaf**:

- The **active node** is the _parent of this leaf_, and
- The **remainder** is the _substring remaining below the parent_ (excluding `str[i+1]`).

After this first extension, the tree has _sufficient structure_, and the algorithm has _enough information_ to support **suffix link traversal** in _subsequent extensions_.

> [!EXAMPLE] Extension $j = 1$ of phase $i + 1 = 9$
>
> ![[example_suffix_link_extension_1.png]]
>
> The extension `j = 1` in phase `i + 1 = 9` of the implicit suffix tree construction for `str[1...9] =  abacabade` requires traversing `str[1...8] = abacabad`, which leads to leaf $1$ where a **rule 1 extension** is performed to add `str[9] = e`.
>
> Here the **active node** would be `v` and the **remainder** is `str[4...8] = cabad`

The **active node** and **remainder** for extension $j = 1$ are then used for the next extension $j = 2$

### Subsequent Extensions

> [!EXAMPLE] Extension $j = 2$ of phase $i + 1 = 9$
>
> To find the end of `str[2...i]` and extend it by `str[i + 1]`:
>
> 1. From the **active node** `v`, follow its **suffix link** to `w`
> 2. From `w`, traverse down along the **remainder** substring `str[k...i] = str[4...8] = cabad`
> 3. Apply the pertinent **suffix extension rule**
>
> ![[example_suffix_link_extension_2.png]]

The path to `v` is the substring `str[1...3] = aba`, and the remainder substring is `str[4...8] = cabad`, which is the _remaining portion of the path_ to the $j = 1$ **extension point** (the _end of the path_ labelled `str[1...8]`)

By following the suffix link to `w`, the algorithm _avoids re-traversing_ the path `str[2...3] = ba`, allowing it to _directly traverse down the remainder_ substring `str[4...8]` to reach the $j = 2$ **extension point** (the _end of the path_ labelled `str[2...8]`)

After the $j = 2$ extension, the new **active node** is `w`, while the **remainder** remains as `str[4...8] = cabad`

> [!EXAMPLE] Extension $j = 3$ of phase $i + 1 = 9$
>
> To find the end of `str[3...i]` and extend it by `str[i + 1]`:
>
> 1. From the **active node** `w`, follow its **suffix link** to `u`
> 2. From `u`, traverse down along the **remainder** substring `str[4...8] = cabad`
> 3. Apply the pertinent **suffix extension rule**
>
> ![[example_suffix_link_extension_3.png]]

Once again, note that if the _active node is the root `r`_, then the _suffix link points to itself_. Due to this, the _first character_ of the **remainder substring** needs to be _removed_, to update the **extension point** from the _end of the path `str[1...i]`_ to the _end of the path `str[2...i]`_.

### General Extension Procedure Using Suffix Links

For any extension $j$ of phase $i + 1$, where $1 \leq j \leq i + 1$:

1. **Base Case:** At extension $j = 1$, suffix links are not used. Instead:
	- _Naively locate_ the initial **extension point** by _traversing the tree from the root_.
	- Determine the **active node** `u` and the **remainder** `str[k...i]`.
	- Apply a **rule 1** extension (always the case for the first extension).
2. For extensions $j > 1$,
	 - Given the **active node** `u` and the **remainder** `str[k...i]` (which may be empty) from the previous extension $j - 1$:
    - Follow the **suffix link** from `u` to the receiving node `v`, and traverse from `v` to the _end of the remainder_.
    - Note that, If `u = r`, then `v = r`, and the _first character must be removed from the remainder_ before traversing.
3. Once the **remainder** is _fully traversed_, the **extension point** is reached, and the appropriate **suffix extension rule** is applied.
4. After each extension, the **active node** and **remainder** are updated, and the algorithm moves to the next extension $j + 1$.

This procedure enables _efficient traversal between extension points_ by removing the need to traverse the entire path `str[j...i]` for each extension.

## Every Implicit Suffix Tree Has An Outgoing Suffix Link

The **general extension procedure using suffix links** assumes that _every internal node in the implicit suffix tree has an outgoing suffix link_. To prove this, there are some important lemmas to consider:

> [!LEMMA]- **Lemma 1:** Rule 2 extensions are never followed by rule 1 extensons
>
> If extension $j$ of phase $i + 1$ is performed using **rule 2**, then extension $j+1$ will not be performed using **rule 1**
>
> - If **rule 2** applies at extension $j$, the path `str[j...i]` _doesn't end at a leaf_ and is followed by other characters
> - Since `str[j...i]` was _not a leaf_ and is a _prefix of some longer string_, in the next extension $j+1$, the path `str[j+1...i]` must be the same
> - **Rule 1** only applies if the _path ends at a leaf_, so it cannot apply here.
>
> Therefore, a **rule 2** extension is always followed by either **rule 2** or **rule 3** in the next extension of the same phase, never **rule 1**.
>
> > [!MULTI-COLUMN]
> > **Rule 2 Regular:** ![[ukkonens_extension_rule_2_regular_tree.png]]
> >
> > **Rule 2 Alternate:** ![[ukkonens_extension_rule_2_alternate_tree.png]]
>
> This lemma is actually a corollary of **Lemma 2**

> [!LEMMA]- **Lemma 2**: There's more structure below the shorter path
>
> The _subtree below some path_ `str[j...i]` in the $\mathcal{I}_{i}$ is a _subtree_ of the _subtree below the path_ `str[j+1...i]`.
>
> > **"Subtree below some path `str[j...i]`"** → Follow the path `str[j...i]` in the tree, the subtree referenced is the _subtree formed by any subsequent characters after that path_.
>
> - If `str[j...i]` is _added to the tree_ at extension $j$ of phase $i$,
> 	- Then `str[j+1...i]` is _added in the next extension_ $j+1$.
> - If in a later phase, `str[j...i]x` is _inserted_ (where $x$ is non-empty),
> 	- Then in the _next extension_ `str[j+1...i]x` will _also be inserted_.
> - Thus, by the _end_ of any later phase: _Every extension under `str[j...i]` also exists under `str[j+1...i]`_.
> - However, not all instances of `str[j+1...i]` are extensions of `str[j...i]` as `str[j+1...i]` may include _additional branches_ in its subtree that `str[j...i]` does not.
>
> ![[ukkonens_lemma_2_example.png]]
>
> - The subtree below `str[1...3] = aba` has _two branches_: one to `d`, another to `cabad`.
> 	- It is identical to the subtree below `str[2...3] = ba` because every extension of `aba` is followed by an extension of `ba`.
> - In contrast, `str[3] = a` also contains the subtree for `ba`, but has _extra structures_.
> 	- That's because `a` appears in other places (e.g., `str[1]`, `str[5]`) where it's not part of `ba`, and those branches (like one beginning with `b`) are present _only_ under `a`, not `ba`.
> - This additional structure is what allows **rule 3** to follow **rule 2** — even if `str[j...i]` isn't followed by the next character, `str[j+1...i]` might be, due to these additional branches

> [!THEOREM]- **Theorem 1:** Every internal node in the implicit suffix tree $\mathcal{I}_{i}$ has an outgoing suffix link.
>
> Let $P(k)$ be the statement that _every internal node in the implicit suffix tree $\mathcal{I}_i$ has an outgoing suffix link_, we will prove this statement by mathematical induction on $k$.
>
> ### Base Case:
>
> Let $k = 1$ and consider $\mathcal{I}_{1}$, which contains a _single internal node_, the **root**. By definition the root has an _outgoing suffix link that points to itself_ and so $P(1)$ is true.
>
> ### Inductive Hypothesis
>
> Assume that $P(i)$ is true, where $i ≥ 1$. That is, assume that _every internal node in _$\mathcal{I}_{i}$ _has an outgoing suffix link_.
>
> ### Inductive Step
>
> In phase `i + 1` the implicit suffix tree $\mathcal{I}_{i+1}$ is constructed from $\mathcal{I}_{i}$.
>
> By the inductive hypothesis _every internal node in_ $\mathcal{I}_{i}$ _has an outgoing suffix link_ at the beginning of the phase and _no suffix links are ever removed_ from the tree.
>
> Thus, all that remains is to prove that _every new internal node created_ in phase $i + 1$ has an _outgoing suffix link_ by the conclusion of the phase.
>
> At some extension $j$, a new _internal node_ `v` is only added to the tree via **Rule 2 Regular** extension that _splits an existing edge_. For this to occur the path labelled `str[j...i]` must have been continued by a character `x`, such that `x != str[i+1]`.
>
> ![[Speeding Up Traversals With Suffix Links.png|An example of a **Rule 2** extension adding a new internal node `v` to the implicit suffix tree]]
>
> By **Lemmas 1 and 2** we know that extension $j + 1$ can only be performed using a **rule 2**, or a **rule 3**, thus there are only two cases to consider:
>
> #### Case 1
>
> The path labelled `str[j+1...i]` continues _only via_ `x != str[i+1]` and so extension `j + 1` will also be performed via **rule 2 regular** and a _new internal node_ `w` will be created.
>
> The path to this new internal node is `str[j+1...i]` and so _by definition_ the **outgoing suffix link** from `v` points to `w`
>
> ![[suffix_link_existence_2.png|If a new internal node `v` is created in extension `j` and a new internal node `w` is created in extension `j + 1`, then the outgoing suffix link from `v` points to `w`]]
>
> #### Case 2
>
> The path labelled `str[j+1...i]` ends in an _existing internal node_ `u`, with one branch extending below via `x != str[i+1]` and other branches via other characters, i.e. the subtree under `str[j+1...i]` is larger than the subtree under `str[j...i]`.
>
> If _none of these characters_ are `str[i + 1]`, then the `j + 1` extension is performed using **rule 2 alternate**. Otherwise, if _one of the characters_ is `str[i + 1]`, then the extension is performed using **rule 3**.
>
> In both cases the outgoing suffix link from `w` points to `u` by definition.
>
> ![[suffix_link_existence_3.png|If a new internal node `w` is created in extension $j$ and the path `str[j+1...i]` ends in an existing node `u` directly below which either a **rule 2 alternate**, or **rule 3** is performed, then the outgoing suffix link from `w` points to `u` by definition]]
>
> Thus, whenever a _new internal node is created_, its suffix link is _resolved_ in the _very next extension of the phase_. This however relies on the fact a _new node is never created_ in the _last extension of a phase_.
>
> - Note the last extension in any phase $i+1$ traverses the path `str[i+i...i] = ""` so the extension is made directly from the root.
> - The suffix `str[i+1]` is either added via a **rule 2 alternate** extension, or via a **rule 3 extension**, and so no new internal node is created.
>
> With this we have shown that by the end of phase $i + 1$, _every internal node in_ $\mathcal{I}_{i+1}$ _will have an outgoing suffix link_ and so $P(i + 1)$ is true.
>
> Therefore, by the principle of mathematical induction $P(k)$ is true for all $k ≥ 1$.

**Theorem 1** proves that the **general extension process** is sound as the _active node is never a newly created internal node_ and so _its outgoing suffix link is always defined_.

However, even when using suffix links, the method still requires $O(n^3)$-time as it _naively traverse the remainder substring character by character_ in every iteration.

There are **four optimisation tricks** to ensure the algorithm performs more efficiently.
