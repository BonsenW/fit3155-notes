---
parent:
  - "[[FIT2004 - Algorithms And Data Structures (2024S1)]]"
  - "[[FIT3155 - Advanced Data Structures And Algorithms (2025S1)]]"
category:
  - 11 - Retrieval Data Structures For Strings
  - 4 - Linear Time Suffix Tree Construction
order: 1
---

The **substring matching problems** asks to _pre-process_ a `text[1...n]`, so that any pattern `pat[1...m]` can be searched in $O(m)$ time. Unlike **exact pattern matching**, where the _pattern is known upfront_, substring matching requires _building a structure from the text_ to support efficient _multiple-pattern queries_.

**Suffix-Based Tree Data Structures** can be constructed from the text to _support pattern matching_ in $O(m)$ time.

> [!TIP] In string processing, a unique terminal symbol `$`, chosen as the lexicographically smallest character, is often appended to mark the end of the string and ensure all suffixes are distinct.

## Suffix Tries

A **Suffix Trie** is a _rooted tree_ where each **edge** is _labelled with a character_, and each **root-to-leaf path** represents a _suffix of the input string_.

It stores _all suffixes of a given string_ in a _compact, prefix-sharing structure_.

> [!EXAMPLE]- Example Of A Suffix Trie
>
> > [!MULTI-COLUMN]
> > The suffix trie for `str[1...6] = refer$` stores a root-to-leaf path for each suffix of `str`: `refer$`, `efer$`, `fer$`, `er$`, `r$`, and `$`.
> >
> > ![[example_suffix_trie.png]]

## Suffix Trees

A **suffix tree** for a string `str[1...n]` is a _path compressed suffix trie_, with the following properties:

1. It has _exactly $n$ leaves_ numbered $1$ through $n$, representing the _suffix start index_
2. every **internal node**, except for the root, has _at least two children_
3. Each **edge** is labelled with a _non-empty substring_ of `str`
4. Every node has _at most one edge_ beginning with any _given character of the alphabet_.
5. The _string label_ of the **path** from _root to leaf $i$_ is the suffix `str[i...n]` for $1 \leq i \leq n$

> [!EXAMPLE]- Example Of A Suffix Tree
>
> > [!MULTI-COLUMN]
> >
> > > [!BLANK]
> > > The suffix tree for `str[1...6] = refer$` is a _path compressed suffix trie_. Note that it satisfies the above properties:
> > >
> > > 1. $6$ leaves numbered $1$ through $6$
> > > 2. Every internal node has at least _two children_
> > > 3. Each edge is labelled with a substring of `str`
> > > 4. At every node _no two edges start_ with the same character,
> > > 5. Any path from the root to a leaf node will yield a _suffix_ of `str`.
> >
> > ![[example_suffix_tree.png]]

```python title="Naive Construction Of Suffix Trees (Pseudocode)"
def naive_suffix_tree(str[1...n]):
    initialise root node
    for i from [1...n]:
        suffix = str[i...n]
        current = root
        j = 0
        while j < length(suffix):
            if there is an edge from current starting with suffix[j]:
                follow the edge and match characters
                if mismatch occurs mid edge:
                    split the edge, insert a new node and create a new leaf
                    break
                else:
                    advance to next node
            else:
                create a new edge labeled suffix[j...end] from current
                break
```

The **naive suffix tree construction** has a time complexity of $O(n^2)$. It generates $n$ suffixes, and for each suffix `str[i...n]`, it may require _traversing the tree from the root_, potentially examining up to $n - i + 1$ characters. The total comparisons across all suffixes thus sum to $O(n^2)$.

**Ukkonen's algorithm** offers a more efficient, _linear-time approach to building suffix trees_.

## Implicit Suffix Trees

An **implicit suffix tree** for a `str[1...n]` is the _suffix tree_ constructed for `str`, _without appending a terminal character_ (`$`).

- The terminal symbol ensures all _suffixes are distinct_, resulting in $n$ leaves (one for each suffix).
- By omitting `$`, only _unique paths are represented_ as _suffixes with matching prefixes share branches_.

> [!EXAMPLE]- Example Of An Implicit Suffix Trie
>
> The implicit suffix tree for `str[1...6] = refer$` is simply the suffix tree for `str[1...5] = refer` (without considering the `$`).
>
> ![[example_implicit_suffix_tree.png]]

Additionally, A full suffix tree is obtained by appending `$` to _each suffix contained within the tree_.

## Space Efficient Representation

Explicitly storing the _substring labels of each edge_ in a suffix tree requires $O(n^2)$ space. A more efficient representation is implicitly using a _tuple_ $(j, i)$ to denote the substring `str[j...i]`, where $1 \leq (j \leq i) \leq n$.

This reduces the **space complexity** to $O(n)$, assuming a fixed size alphabet.

> [!EXAMPLE]- Example Of A Space Efficient Suffix Tree
>
> The space efficient suffix tree for `str[1...6] = refer$` utilises tuples to store indices instead of substrings
>
> ![[suffix_tree_space_efficient_example.png]]
