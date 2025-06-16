---
parent:
  - "[[FIT3155 - Advanced Data Structures And Algorithms (2025S1)]]"
category:
  - 3 - Burrows-Wheeler Transform
order: 2
---

The **Burrows-Wheeler Transform (BWT)** of a string, is a _transformation formed by the characters in the last column_ of the **Sorted Cyclic Permutation Matrix** of the string. It is widely used in **pattern matching** and **lossless compression**.

## Sorted Cyclic Permutation Matrix

A **Cyclic Permutation Matrix** is a set of _all cyclic rotations (permutations)_ of a string, with each _rotation forming a row_ in the matrix. Sorting the rows _lexicographically_ yields the **Sorted Cyclic Permutation Matrix**


> [!EXAMPLE]- Sorted Cyclic Permutation Matrix Of `googol$`.
>
> The set of cyclic permutations of `googol$` are:
>
> - `googol$`
> - `oogol$g`
> - `ogol$go`
> - `gol$goo`
> - `ol$goog`
> - `l$googo`
> - `$googol`
>
> After sorting, these rotations form the **Sorted Cyclic Permutation Matrix** $M$
>
> ![[sorted_cyclic_permutation_matrix_example.png]]

As usual to mark the _end of the string_ and _ensure uniqueness_, a unique symbol `$`, which is _lexicographically smallest_, is appended to the string. Since _each row is a rotation_, characters beyond `$` are _redundant_. Thus, the matrix can be simplified by _truncating rows_ after `$`.

> [!EXAMPLE]- Simplifying The Sorted Cyclic Permutation Matrix Of `googol$`.
>
> ![[sorted_cyclic_permutation_matrix_example_2.png]]

The resulting matrix represents the _sorted suffixes_ of the original string. Each row is a suffix `text[i...n]`, therefore a **suffix array** can capture this by recording only the _starting indices of these suffixes_ relative to the original string.

Therefore, a **suffix array** can be constructed in place of the **Sorted Cyclic Permutation Matrix** without any loss of information.

> [!EXAMPLE]- The suffix array of `googol$` is `[7, 4, 1, 6, 3, 5, 2]`

## Properties Of The Sorted Cyclic Permutation Matrix

The manipulations made above are supported by the _structural properties_ of the matrix $M$:

> [!LEMMA] _Property 1:_ Each _column_ of the matrix is a _permutation_ of the original string
>
> This is because _every character_ appears _exactly once_ in each _rotation_, and the matrix contains _all such rotations_.

> [!LEMMA] _Property 2:_ Any $k$ consecutive columns of the matrix represent all possible substrings (in lexicographic order) of length $k$ (i.e., all $k$-mers)
> This follows from the fact that each row is a _rotated version of the text_, so each $k$-mer appears exactly once across the rows.

A corollary of Property 2 is that, as $M$ consists of _sorted cyclic permutations_, the _last column always precedes the first column_ in the original text.

![[properties_of_sorted_cyclic_permutation_matrix.png]]

## Extracting The Burrows-Wheeler Transform

The **BWT** of a string, is the _string formed by the letters_ in the _last column_ of its **Sorted Cyclic Permutation Matrix**.

> [!EXAMPLE]- From the last column of the sorted matrix, the BWT of `googol$` is `lo$oogg`

Since a **suffix array** is often used instead of constructing the full matrix, the _last column must be computed indirectly_.

Due to the _cyclic nature of the rotations_, the characters in the **last column** are the _ones preceding_ the characters in the **first column**. Thus, the _index of the characters in the first column_ is calculated as follows:

> `bwt[i] = text[suffix_array[i] - 1]`, where $1 \leq i \leq n$

This provides an **alternate definition** of the BWT as the _string formed_ by the _characters immediately preceding_ the _start positions indicated_ in the suffix array.

> [!EXAMPLE]- The Burrows-Wheeler Transform Of `googol$` Using Suffix Arrays
>
> The **suffix array** of `googol$` is `[7, 4, 1, 6, 3, 5, 2]`
>
> The **BWT indices** of `googol$` are `[6, 3, 7, 5, 2, 4, 1]`. Note that, when `suffix_array[i] - 1 = 0`, simply cycle back to `n = 7`.
>
> The **BWT** of `googol$` is thus `lo$oogg`

## Time Complexity Of BWT Construction

The time complexity of generating the burrow wheelers transform of a string depends on the suffix array construction:

- **Naive Method:** $O(n^2)$
- **Prefix doubling:** $O(n \log^2 n)$