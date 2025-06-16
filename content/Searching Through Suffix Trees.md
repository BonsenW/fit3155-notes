---
parent:
  - "[[FIT3155 - Advanced Data Structures And Algorithms (2025S1)]]"
category:
  - 4 - Linear Time Suffix Tree Construction
order: 5
---

Given a string `str[1...n]`, a pattern `pat[1...m]`, and a suffix tree constructed for `str`, the occurrences of `pat` in `str` can be found by traversing the suffix tree as follows:

1. Begin at the _root node_ and _iteratively consume characters_ from`pat` by _matching them against edge labels_ in the tree.
2. If all characters of `pat` are _successfully matched_, proceed to the node at which the _pattern ends_ and traverse the subtree _rooted at that node_ to _collect all leaf nodes_.
3. Each leaf node represents a _suffix_ of `str` and stores the _starting index of that suffix_; the _set of these indices_ corresponds to all _positions_ in `str` where `pat` occurs.
