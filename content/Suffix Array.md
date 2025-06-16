---
parent:
  - "[[FIT2004 - Algorithms And Data Structures (2024S1)]]"
  - "[[FIT3155 - Advanced Data Structures And Algorithms (2025S1)]]"
category:
  - 11 - Retrieval Data Structures For Strings
  - 3 - Burrows-Wheeler Transform
order: 1
---

The **suffix array** of a string is a _sorted array of all its suffixes_, however, rather than _storing each suffix explicitly_, taking $O(n^2)$ space, the array stores only the _starting indices of each suffix_ in the original string, taking $O(n)$ space.

To ensure all _suffixes are distinct_ and _the empty suffix is included_, a **terminal character** (`$`) which is _lexicographically smaller_ than all other characters, is appended to the string. This character makes the _empty suffix appear first_ in the sorted order.

Thus, a string of length $n$ has _$n + 1$ suffixes_, including the empty suffix.

> [!EXAMPLE]- Example of A Constructing A Suffix Array
>
> Let `text[1..6] = banana`. After appending the terminal character, we get `banana$`. Its suffixes are:
>
> - `text[1...7] = banana$`,
> - `text[2...7] = anana$`,
> - `text[3...7] = nana$`,
> - `text[4...7] = ana$`,
> - `text[5...7] = na$`,
> - `text[6...7] = a$`,
> - `text[7...7] = $`
>
> The suffix array for `banana$` would thus be:
>
> - `SA("banana$") = [$, a$, ana$, anana$, banana$, na$, nana$]`
>
> Or, more space efficiently:
>
> - `SA("banana$") = [7, 6, 4, 2, 1, 5, 3]`

## Naively Constructing Suffix Arrays

The **naive method** builds a _list of all starting indices_ $1 \dots n$ and _sorts them by comparing the corresponding suffixes_.

```python
def naive_suffix_build(string: str):
    # Initiliase suffix array with starting indices
    suffix_array = [i for i in range(len(string))]
    # Sort indices by comparing each suffix of the string
    suffix_array.sort(key = lambda i : string[i:])
    return suffix_array
```

This algorithm take $O(n^2\log{n})$ time due to _sorting_ taking $O(n\log{n})$ time, and _comparing suffixes_ taking up to $O(n)$ per comparison.

## Prefix Doubling Algorithm

The **Prefix Doubling Algorithm** constructs a suffix array `SA[1...n]` by _iteratively sorting suffixes_ based on the first $k$ characters, where $k$ doubles each round ($k = 1, 2, 4, 8, \dots$), until _all suffixes are uniquely ranked_.

If a suffix has fewer than $k$ characters, it's _padded_ with a **sentinel value** (e.g., an empty character) that is _lexicographically smaller_ than any valid character, e.g., `cat < cathode`.

### Core Data Structures

To efficiently maintain and update the sorted order of suffixes, two structures are used:

- **Suffix Array** (`SA`) — An array of _indices_ representing the _current order of suffixes_.
- **Rank Array** (`rank`) — For each index `i`, `rank[i]` gives the _current rank (or position) of the suffix_ starting at `i`.

Initially, _suffixes are sorted by their first character_ and _ranks are assigned accordingly_ (identical prefixes receive identical ranks).

### Fast Suffix Comparison Via Rank Pairs

To achieve fast suffix comparisons, once the ranks for prefixes of length $k$ are computed, suffixes of length $2k$ can be compared efficiently by _splitting them into two halves_:

> [!INFO] Key Idea
>
> To compare two suffixes `A` and `B` of length $2k$, split them as:
>
> - `A = A₁ + A₂`
> - `B = B₁ + B₂`
>
> Where `A₁`, `B₁` are the first $k$ characters, and `A₂`, `B₂` are the next $k$.
>
> Then compare as follows:
>
> - If `A₁ < B₁`, then `A < B`
> - If `A₁ > B₁`, then `A > B`
> - If `A₁ = B₁`, compare `A₂` and `B₂`

Since the ranks for prefixes of length $k$ are already known, to compare suffixes starting at `i` and `j`, the algorithm compares:

- The first $k$ characters using `rank[i]` and `rank[j]`, and
- The next $k$ characters using `rank[i + k]` and `rank[j + k]`

This works because `rank[i]` represents the _order of the first $k$ characters_ of the **suffix** at `i`, and `rank[i+k]` represents the _order of the next $k$ characters_. If _both rank pairs are equal_, the suffixes are considered _equal for this round_

Each iteration _doubles the prefix length_ used for comparison, allowing suffixes to be sorted using _previously computed ranks_. By comparing rank pairs `(rank[i], rank[i + k])`, suffixes of length $2k$ are compared in $O(1)$ time. After at most $\log n$ iterations, all suffixes get _unique ranks_, and the suffix array would be _fully constructed without full string comparisons_.

> [!EXAMPLE]- Example of Prefix Doubling (In 0-based Indexing)
>
> Let `text[0..5] = banana`. After appending the terminal character, this become `banana$`.
>
> **Initial Setup**
>
> - Assign initial ranks based on the first character of each suffix
>
> | Index (`i`) | Suffix (`text[i...6]`) | First char | Rank |
> |-------|------------|------------|------|
> | `0` | _banana$_ | `b` | $2$ |
> | `1` | _anana$_ | `a` | $1$ |
> | `2` | _nana$_ | `n` | $3$ |
> | `3` | _ana$_ | `a` | $1$ |
> | `4` | _na$_ | `n` | $3$ |
> | `5` | _a$_ | `a` | $1$ |
> | `6` | _\$_ | `$` | $0$ |
>
> - Thus `rank = [2, 1, 3, 1, 3, 1, 0]` and `SA = [0, 1, 2, 3, 4, 5, 6]` (default)
>
> **Iteration 1 ($k=1$)**
>
> - Sort each suffix `text[i...n]` using the rank pairs: `(rank[i], rank[i+k])`. Note that $-1$ is used when $i + k \geq n$
>
> | Index (`i`) | Suffix (`text[i...6]`) | Rank Pair |
> |-------|------------|---------------|
> | `0` | _banana$_ | $(2, 1)$ |
> | `1` | _anana$_ | $(1, 3)$ |
> | `2` | _nana$_ | $(3, 1)$ |
> | `3` | _ana$_ | $(1, 3)$ |
> | `4` | _na$_ | $(3, 1)$ |
> | `5` | _a$_ | $(1, 0)$ |
> | `6` | _$_ | $(0, -1)$ |
>
> - Sorting these tuples results in `SA = [6, 5, 1, 3, 0, 2, 4]`, using this assign new ranks:
>
> | Index (`i`) | Suffix (`text[i...6]`) | New Rank |
> | ----------- | ---------------------- | -------- |
> | `6`         | _$_                    | 0        |
> | `5`         | _a$_                   | 1        |
> | `1`         | _anana$_               | 2        |
> | `3`         | _ana$_                 | 2        |
> | `0`         | _banana$_              | 3        |
> | `2`         | _nana$_                | 4        |
> | `4`         | _na$_                  | 4        |
>
> - Thus `rank = [3, 2, 4, 2, 4, 1, 0]`
>
> **Iteration 2 ($k=2$)**
>
> - Sort each suffix `text[i...n]` using the rank pairs: `(rank[i], rank[i+k])`.
>
> | Index (`i`) | Suffix (`text[i...6]`) | Rank Pair |
> | ----------- | ---------------------- | --------- |
> | `0`         | _banana$_              | $(3, 4)$  |
> | `1`         | _anana$_               | $(2, 2)$  |
> | `2`         | _nana$_                | $(4, 4)$  |
> | `3`         | _ana$_                 | $(2, 1)$  |
> | `4`         | _na$_                  | $(4, 0)$  |
> | `5`         | _a$_                   | $(1, -1)$ |
> | `6`         | _$_                    | $(0, -1)$ |
>
> - Sorting these tuples results in `SA = [6, 5, 3, 1, 0, 4, 2]`, using this assign new ranks:
>
> | Index (`i`) | Suffix (`text[i...6]`) | New Rank |
> | ----------- | ---------------------- | -------- |
> | `6`         | _$_                    | 0        |
> | `5`         | _a$_                   | 1        |
> | `3`         | _ana$_                 | 2        |
> | `1`         | _anana$_               | 3        |
> | `0`         | _banana$_              | 4        |
> | `4`         | _na$_                  | 5        |
> | `2`         | _nana$_                | 6        |
>
> - Thus `rank = [4, 3, 6, 2, 5, 1, 0]`. Since `rank` now assigns _unique values_, sorting is complete.
>
> **Final Results**
>
> - `SA = [6, 5, 3, 1, 0, 4, 2]`

## Complexity Analysis Of Prefix Doubling

The **Prefix Doubling Algorithm** runs in $\mathcal{O}(n \log^2 n)$ time when using a _standard comparison sort_ as:

- Each iteration _compares and sorts suffixes_ based on _rank pairs_ of length $2k$, which takes $\mathcal{O}(n \log n)$ time.
- The prefix length $k$ _doubles each iteration_, so there are $\mathcal{O}(\log n)$ iterations.

Thus, the total complexity is :

$$ \mathcal{O}(n \log n) \text{ per iteration} \times \mathcal{O}(\log n) \text{ iterations} = \mathcal{O}(n \log^2 n) $$

However, if **radix sort** is used instead of comparison sort, each sorting round can be done in linear time $\mathcal{O}(n)$, resulting in an improved total time complexity of:

$$ \mathcal{O}(n \log n) $$

Additionally, the **space complexity** is $\mathcal{O}(n)$, due to arrays for the _suffix array_, _rank_, and _temporary storage_.

The algorithm is efficient in practice and relatively simple to implement compared to more advanced linear-time suffix array algorithms like **SA-IS** or **DC3**.
