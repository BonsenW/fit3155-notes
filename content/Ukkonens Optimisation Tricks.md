---
parent:
  - "[[FIT3155 - Advanced Data Structures And Algorithms (2025S1)]]"
category:
  - 4 - Linear Time Suffix Tree Construction
order: 4
---

To ensure **Ukkonens Algorithm** maintains _linear-time complexity_, the general incremental procedure is optimised through **four implementation tricks**.

## Space-Efficient Representation Of Edge Labels

Explicitly storing the _substring labels of each edge_ in a suffix tree requires $O(n^2)$ space.

Such a representation _prevents the development_ of a **linear-time construction method**, as it would be _impossible to even output the resulting tree_ in $O(n)$ time.

A [[Suffix-Based Tree Data Structures#Space Efficient Representation|more efficient approach]] involves _implicitly representing edge labels_, as follows:

> Define a _tuple_ $(j, i)$ to denote the substring `str[j...i]`, where $1 \leq j \leq i \leq n$.

This approach reduces the **space complexity** to $O(n)$, assuming a fixed-size alphabet.

> [!EXAMPLE]- Example Of A Space Efficient Suffix Tree
>
> The **space efficient suffix tree** for `str[1...6] = refer$` utilises _tuples to store indices instead of explicit substrings_.
>
> ![[suffix_tree_space_efficient_example.png]]

## Skip Counting

When extending a suffix tree, a path labelled by the **remainder substring** must already _exist below the active node_. Therefore, it is unnecessary to traverse this path _character by character_.

The **skip-counting** process optimises this redundancy by following these steps:

1. At each **internal node**, check the _first character of each outgoing edge_ against the _current position in the remainder_, to determine _which edge continues the path_.
2. Use the _number of characters along each edge_ to determine _how far the traversal progresses_ through the **remainder substring**.
3. Skip to the _next internal node along the path_, rather than traversing one character at a time.
4. _Repeat_ this skip-count process, possibly _passing through multiple internal nodes_, until the **extension point** is reached.

By applying this optimisation, the _time required for traversal_ depends on the _number of nodes along the path_, rather than the _sum of the edge lengths_.

When combined with **suffix links**, skip-counting reduces the **worst-case time complexity** of the extension process to $O(n^2)$

> [!TIP]- While skip-counting down the remainder substring, the active node should be continually updated to the most recent (or deepest) internal node visited.
> This ensures that after traversal, the active node is _positioned immediately above the extension point_, as required.

> [!EXAMPLE]- Example Of Skip Counting
>
> Imagine an extension is made below a **node** `u`, and the **remainder substring** is `str[k...i] = zabcdefghy`. We first traverse the **suffix link** from `u` to `v`, and then _traverse down the remainder_ using **skip-counting** as follows:
>
> 1. From node `v`, determine _how many characters are on the edge_ beginning with `z`, continuing _until the next internal node_ is reached.
> 	- In this case, there are $2$ characters (`za`)
> 	- As the _length of the remainder_ is $10$ and $10 > 2$, traversing this edge _won't reach the end of the remainder_.
> 	- So _skip to the node_ receiving that edge
> 2. The next character from the remainder to look for is at position $2 + 1 = 3$ (`b`), thus determine the amount of characters on the edge beginning with `b`, until the next internal node is reached
> 	- Again, there are are $2$ characters (`bc`).
> 	- After traversing this edge, $2 + 2 = 4$ characters of the remainder have been traversed.
> 	- Since $10 > 4$, skip to the node receiving that edge and continue traversing down the tree.
> 3. The next character to look for is at position $2 + 2 + 1 = 5$ (`d`),
> 	- There are $3$ characters (`def`) on the edge starting with `d`.
> 	- Since $10 > 2 + 2 + 3$, it is safe to skip to the node receiving that edge.
> 4. The next character to look for is at position $2 + 2 + 3 + 1 = 8$ (`g`)
> 	- There are $4$ characters (`ghyx`) on the edge starting with `g`
> 	- Since $10 < 2 + 2 + 3 + 4$, traversing the entire edge would go beyond the end of the remainder substring
> 	- Therefore, only traverse partway down this edge, skipping over $10 - 2 + 2 + 3 = 3$ characters to reach the extension point.
> 	- The appropriate extension can then be performed.
>
> Remember to continually update the active node
>
> ![[skip_counting_example.png]]

## The Show Stopper Rule

> [!LEMMA]- **Lemma 3:** Rule 3 extensions are followed by rule 3 extensions
>
> If in any phase $i + 1$ the extension $j$ is performed via **rule 3**, then _every extension after_ ($j + 1,\ j + 2, \cdots ,\ i + 1$) for the _remainder of the phase_, will be performed using **rule 3**.
>
> - This is a consequence of [[Speeding Up Traversals With Suffix Links#Every Implicit Suffix Tree Has An Outgoing Suffix Link|Lemma 2]]
> - If a **rule 3** occurs at extension $j$, then the path `str[j...i]` must be continued by `str[i+1]`
> - Via Lemma 2, any character `x` that continues the path `str[j...i]`, must also continue the path `str[j+1...i]`
> - Thus, extension $j+1$ must also be performed using **rule 3**, and similarly, extension $j+2$ uses **rule 3**, and so on until the end of the phase $j = i + 1$

The **showstopper rule** states that if extension $j$ in phase $i + 1$ is performed using **rule 3**, the phase can be immediately _terminated_ and extension for phase $i+2$ can begin.

As **rule 3** extension _don't alter the state of the suffix tree_, it would _remain unchanged_ until the _first extension of the next phase_ (which is always **rule 1** after the base case, phase $1$).

Therefore, the _traversal of all extension points_ for $j + 1, j + 2, \dots, i + 1$ in phase $i + 1$ can be _skipped_, and the process can _move directly_ to the first extension of phase $i+2$.

> [!EXAMPLE]- Example Of The Showstopper Rule
>
> Consider phase $i + 1 = 7$ in the implicit suffix tree construction for `str[1...9] = abacabade`.
>
> Extension $j = 5$ in this phase is the first **rule 3** extension, where `str[5...7] = aba` is being inserted. This path _already exists in the tree_ as `str[5...7]` is a **proper prefix** of the longer suffix `str[1...7]`, which was added in the earlier $j = 1$ extension.
>
> ![[ukkonens_showstopper_rule_example_1.png]]
>
> Similarly, in extension $j = 6$, `str[6...7] = ba` already exists as a **proper prefix** of the longer suffix `str[2...7]`.
>
> ![[ukkonens_showstopper_rule_example_2.png]]
>
> Finally, in extension $j = 7$, `str[7] = a` also exists as a **proper prefix** of the longer suffix `str[3...7]`.
>
> ![[ukkonens_showstopper_rule_example_3.png]]
>
> As observed, after the first **rule 3** extension at $j = 5$, all _subsequent extensions_ were also performed using **rule 3**.
>
> This means that after extension $j = 5$ of phase $i +1 = 7$, the process could have _immediately moved_ to extension $j = 1$ of phase $i + 2 = 8$

## Rapid Leaf Extension

> [!LEMMA]- **Lemma 4:** Rule 1 extensions remain rule 1 extensions in the next phase
>
> If extension $j$ of phase $i$ is performed using **rule 1**, then the same extension $j$ in the next phase $i + 1$ will also be performed using **rule 1**.
>
> - A **rule 1** extension at phase $i$ implies the path `str[j...i−1]` ends at a leaf $j$, and is extended to `str[j...i]`.
> - These extension are the only ones to _alter existing leaf path_.
> - _Extensions after_ $j$ in phase $i$ _traverse shorter paths_ than `str[j...i]`, so they never reach leaf $j$.
> - _Extensions before_ $j$ in phase $i + 1$ _traverse longer paths_ than `str[j...i]`, and also cannot reach leaf $j$.
>
> Therefore, at extension $j$ in phase $i + 1$, the path `str[j...i]` still ends at leaf $j$, and is therefore extended using **rule 1**

> [!LEMMA]- **Lemma 5:** Rule 2 extensions are rule 1 extensions in the next phase
>
> If extension $j$ of phase $i$ is performed using **rule 2**, then the same extension $j$ in the next phase $i + 1$ will be performed using **rule 1**.
>
> - A **rule 2** extension at phase $i$ _creates a new leaf_ numbered $j$ whose path from the root is `str[j...i]`
> - By the same reasoning used in proof of **Lemma 4**, the path `str[j...i]` is _unaltered_ until extension $j$ of phase $i+1$
>
> Therefore, at phase $i+1$, extension $j$ traverses the path `str[j...i]` to reach leaf $j$ and extends it to `str[j...i+1]` using **rule 1**

The **regular suffix tree** for `str[1...n]` contains $n$ leaves, _one for each suffix_.

The only extensions that _create a leaf_ are **rule 2** extensions, and the only extensions that _update the path to a leaf_ are **rule 1** extensions.

Intuitively, **Lemma 5** shows that a suffix `str[j...n]` is _added to the tree_ via a **rule 2** extension $j$ in some phase $i$.

In combination with **Lemma 4**, the prefix `str[j...i]` of the full suffix is then _extended by one character_ in each subsequent phase via **rule 1** extensions, until phase $n$ where the _full suffix exists implicitly in the tree_.

In summary:

- **Rule 2** extensions _add new suffixes_ to the tree.
- **Rule 1** extensions _grow existing suffixes_ in the tree.

Once a suffix is added to the tree, it is _never added again_ and so if extension $j$ in phase $i$ is performed using **rule 2**, then any extension $j$ for subsequent phases will be performed using **rule 1**.

### Optimising This Redundancy

The goal is to _track how many extensions have already been added_ using **rule 2** before phase $i$. To do this, define:

- `last_j` as the _last extension_ $j$ that created a leaf via **rule 2**.

Such that, in each phase, all extensions $1 \leq j \leq \text{last}_j$ will be **rule 1** extensions.

Once a leaf $j$ is added, the only change to the edge involves _extending it by one character in each phase_, using **space-optimal representation**, this involves _incrementing the end index_.

As all leaf edges share the _same end index_ in each phase, simply have a **global pointer** that is _incremented in each phase_. That is define:

- `globalEnd` as a _shared end index_ for all leaves

By setting `globalEnd = i` at the start of phase $i$, all necessary **rule 1** extensions are _performed implicitly without traversal_. Therefore, the first `last_j` extensions in phase $i$ are handled in $O(1)$ time, and explicit extensions start from $j = \text{last}_j + 1$

> [!INFO] Rapid Leaf Extensions
>
> Given `str[1...n]`, in Ukkonen's algorithm, all **rule 1** extensions are handled implicitly as follows:
>
> - Initialise `last_j = 0` and `globalEnd = 0`.
> - At the start of each phase $1 \leq i+1 \leq n$, increment `globalEnd`.
> - Begin explicit extensions from $j = \text{last}_j + 1$.
> - If an explicit extension $j$ uses **rule 2**:
> 	- Create a new leaf numbered $j$ and attach it appropriately.
> 	- Set the edge's `endIndex` as a **pointer** to `globalEnd`.
> 	- Increment `last_j`.

This mechanism allows all early **rule 1** extensions to be performed in _constant time_.

## Additional Steps To Rule 3s

> [!LEMMA]- **Lemma 6:** Rule 3 extensions are rule 2 or rule 3 extensions in the next phase
>
> If extension $j$ of phase $i$ is performed using **rule 3**, then the same extension $j$ in the next phase $i+1$ will be performed using either **rule 2** or **rule 3**.
>
> - A **rule 3** extension occurs when the substring `str[j...i]` _already exists in the tree_ and the _path ends inside an edge_ (i.e. not at a leaf or internal node).
> - As **rule 3** makes _no structural changes_, the tree _remains unchanged_ in the next phase.
> - In phase $i+1$, extension $j$ attempts to extend `str[j...i]` by `i+1`. This path may:
> 	- Already exist → Another **rule 3** extension
> 	- Not exist → Since it _doesn't end_ at a leaf, it must be a **rule 2** extension.
> - Additionally, the first extension of any phase (after the base case) _always ends at a leaf_ and is therefore always a **rule 1**, never **rule 3**.

Intuitively, **Lemma 6** shows that although a **rule 3 extension** doesn't alter the tree, there is still _"work waiting to happen"_.

If extension $j$ in phase $i$ is a **rule 3 extension**:

- As _no internal node_ is created, `last_j` is _not incremented_
- By the **show stopper rule**, the next phase _immediately begins_

Therefore, the _next explicit (involves traversal) extension_ occurs at extension $j$ in phase $i+1$ (all extensions up to and including `last_j`, are **rule 1's** that don't require traversal due to `globalEnd`)

An issue with this is that:

- Extension $j$ in phase $i$ traverses the path `str[j...i-1]`, storing `str[k...i-1]` as the **remainder**
- Whereas, extension $j$ of phase $i+1$ traverses the path `str[j...i]`
- However, the remainder is _one character short_ — it lack`str[i]`.

Additionally, the remainder below the active node `u` is only traversed by **skip counting**, and as **rule 3** doesn't create an internal node, _no suffix link is followed_.

> [!INFO] Rule 3 Extensions In Ukkonen's
>
> If extension $j$ of phase $i$ is performed using **rule 3**, the following steps are taken:
>
> 1. Append `str[i]` to the _remainder_, extending it from `str[k...i−1]` to `str[k...i]`.
> 2. If a _previous extension_ created an internal node `v`, set its _outgoing suffix link_ from `v` to the current active node `u`
> 3. Terminate phase $i$ using the **showstopper rule**.

## Summarising Each Optimisation

The first two optimisations target **cost per extension**:

- The **space-efficient representation** reduces the _cost of updating_ and _storing leaf edges_, enabling **rapid leaf extension** by allowing all leaves to _share a common end index_.
- **Skip counting** reduces _traversal time_ by _limiting traversals_ to the _number of nodes visited_ rather than the total number of characters.

The next two optimisations target the **total number of extensions**

- The **show stopper rule** terminates _phases early_ when further extensions are _guaranteed to be redundant_.
- **Rapid leaf extension** eliminates the need to _explicitly handle many rule 1 extensions_,

Together, these strategies transform Ukkonen's algorithm from $O(n^3)$ to $O(n)$ by both reducing the **cost per extension** and the **total number of extensions**.
