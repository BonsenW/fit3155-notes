---
parent: "[[FIT3155 - Advanced Data Structures And Algorithms (2025S1)]]"
category: 2 - The Boyer-Moore Algorithm
order: 1
---

The **Boyer-Moore** algorithm is a _pattern matching algorithm_ with a worst-case complexity of $O(mn)$, but runs in _sublinear time_ on average, making it highly efficient for many applications.

Although slower in the worst case than the [[Gusfield's Z-Algorithm|Z-algorithm]], Boyer-Moore is generally faster due to its _skipping mechanisms_.

## Overview Of The Boyer-Moore Algorithm

The Boyer-Moore algorithm _aligns the pattern with the text_ and checks for a _complete match at each alignment_. After a _complete match, or a mismatch_, the pattern is _shifted to the right with respect to the text_, generating a new alignment.

To improve upon the naive exact pattern matching method, Boyer-Moore incorporates **three key techniques**:

- **Right-To-Left Scanning**
- **[[The Bad Character Shift Rule]]**
- **[[The Good Suffix Shift Rule]]**

## Right-To-Left Scanning

![[boyer_moore_rtl_scanning_diagram.png]]

Given an alignment of `pat[1...m]` with `txt[j...j+m-1]`, the Boyer-Moore algorithm compares characters in a **right-to-left scan**. The comparison starts with `pat[m]` against `txt[j+m-1]`, followed by `pat[m-1]` with `txt[j+m-2]`, and continues moving leftward until a _mismatch_ or a _complete match_ is found.

This **backward scanning** does not, by itself, provide a performance advantage over the left-to-right scanning used in naive methods. However, it is crucial because it enables the **Bad Character Rule** and **Good Suffix Rule**, which are responsible for the algorithm's efficiency.

> [!EXAMPLE]- Example Of Left-To-Right Scanning
> ![[boyer_moore_algorithm_rtl_scan_example.png]]
