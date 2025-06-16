---
parent: "[[FIT3155 - Advanced Data Structures And Algorithms (2025S1)]]"
category: 2 - The Boyer-Moore Algorithm
order: 3
---

The **Good Suffix Rule** shifts the pattern after a _mismatch_ by focusing on the _portion of the pattern that matched the text_, i.e. the **good suffix**, aligning it with _another occurrence_ of the _same or a similar suffix earlier in the pattern_.

It's especially useful when the **Bad Character Rule** offers no advantages, such as _after a full match_ or a _mismatch near the pattern's start_.

> [!EXAMPLE]- Example of the Good Suffix Rule
>
> Suppose we are matching the pattern `pat = acababacaba` against some text, via right-to-left scan, and a mismatch occurs at `txt[8] = b` with `pat[8] = c`, while the suffix `pat[9...11] = aba` has matched.
>
> ![[boyer_moore_good_suffix_example_1.png]]
>
> To apply the **Good Suffix Rule**, we look for another occurrence of the suffix `aba` in the pattern to the left of the mismatch. In this case, two ranges match:
>
> - `pat[3...5]` and,
> - `pat[5...7]`
>
> We select the _rightmost occurrence_ (`pat[5...7]`) and check if its preceding character `pat[4] = b` differs from the mismatched character `pat[8] = c`, which it does. This allows us to shift the pattern by $4$ positions.
>
> - If `pat[3...5]` were the rightmost occurrence, its preceding character `pat[2] = c` would match the mismatched character, making it less effective for shifting
> - Additionally, using the **Bad Character Rule** instead would only allow a shift of $2$ positions.
>
> ![[boyer_moore_good_suffix_example_2.png]]
>
> If no other occurrence of the full good suffix (`aba`) existed, we would instead look for a _suffix of the good suffix_ (e.g., `ba` or `a`) elsewhere in the pattern to determine the shift

## Formalising The Good Suffix Rule

![[boyer_moore_rtl_scanning_diagram.png]]

Consider a general iteration where `pat[1...m]` is aligned with `text[j...j+m-1]` and a _right-to-left scan_ is performed. If a _mismatch_ occurs at some position $k$ in `pat`, then the **good suffix** is the suffix `pat[k+1...m]` that matches with `text[j+k...j+m-1]`.

To apply the **Good Suffix Rule**, check if there exists a position $p < m$ in `pat` such that:

- It is the _endpoint_ of the _rightmost occurrence_ of a substring that _exactly matches_ the good suffix
	- `pat[p-(m-k)+1...p] == pat[k+1...m]`
- The _preceding character_ of that substring is _different_ from the mismatched character in `pat`
	- `pat[p-(m-k)] != pat[k]`

If such a position $p$ exists, the pattern can be _shifted right by $m - p$ positions_, allowing a new iteration to begin.

![[good_suffix_shift_diagram.png]]

> [!NOTE] This is actually known as the Strong Good Suffix Rule, as the standard Good Suffix Rule does not require the preceding character to be different from the mismatched character in the pattern.

## Implementing The Good Suffix Rule

To efficiently implement the **Good Suffix Rule**, a pre-processing step, inspired by the computation of **Z-values**, is used to define **Z-suffix values**. These values are then used to construct the **Good Suffix Table**.

### Z-Suffix Values

For a given pattern `pat[1...m]`, let $Z^{\text{suffix}}_i$, for $1 \leq i \lt m$, be the _length of the longest substring ending at position $i$_ that matches its suffix. Formally:

$$ \text{pat}[i - Z_{\text{suffix}}[i] + 1 \dots i] = \text{pat}[m - Z_{\text{suffix}}[i] + 1 \dots m]$$

To compute these values efficiently:

1. _Reverse_ the pattern
2. Compute _Z-values_ for the reversed pattern
3. _Reverse_ the resulting $Z$-values to obtain $Z^{\text{suffix}}_i$

Since the $Z$-algorithm runs in $O(m)$ time, this pre-processing step is also $O(m)$.

> [!EXAMPLE]- Example of Computing Z-Suffix Values
>
> For `pat = acababacaba` (length of `11`), the Z-suffix values are computed as so:
>
> 1. Reverse the pattern
>
> This gives `reverse(pat) = abacababaca`
>
> 2. Compute Z-values for the reversed pattern
>
> Doing this gives the Z-values `Z = [-, 0, 1, 0, 3, 0, 5, 0, 1, 0, 1]`
>
> 3. Reverse the resulting Z-values to obtain Z-suffix values
>
> This gives `Z_suffix = reverse(Z) = [1, 0, 1, 0, 5, 0, 3, 0, 1, 0, -]`

### The Good Suffix Table

The **Good Suffix Table** determines the _amount to shift the pattern by_ when a mismatch occurs. It identifies the _rightmost position_ in the pattern where another **good suffix** occurs, whilst ensuring that the _character preceding differs_ from the _mismatched character_.

If _no exact match_ for the **good suffix** is found, the table helps determine the _next best shift_ by considering _smaller suffixes of the current match_.

#### Computing The Good Suffix Table

The **Z-suffix** values are used to construct the **Good Suffix Table**. For each _starting position of a suffix in the pattern_, `j`, the table stores `good_suffix[j] = p`, where `p` is the _rightmost position in the pattern_ such that:

- The substring `pat[p - Z_suffix[p] + 1...p]` matches the suffix `pat[j...m]`, and
- The preceding character `pat[p - Z_suffix[p]]` is _not equal_ to `pat[j-1]`.

```python title="Note, this uses 0-based indexing"
# Compute Z-suffix values by applying the Z-algorithm to the reversed pattern.
z_suffix = reverse(z_algorithm(reverse(pattern)))
z_suffix[-1] = 0

# Initialise the Good Suffix table with default values (0).
m = len(pat)
good_suffix = [0] * (m+1)

# Populate the Good Suffix table using Z-suffix values.
for p in range(m-1): # m - 1 because z_suffix[-1] provides no valuable information
	# `z_suffix[p]` is the length of the longest suffix of `pattern[0:p]` 
	# that matches the suffix of `pattern`.

	# Compute `j`, the starting index of this suffix in the original pattern.
	j = m - z_suffix[p] # +1 for 1 base indexing

	# `good_suffix[j]` now stores the rightmost position in the pattern 
	# where `pattern[j...m]` appears in `pattern[0:p]`.
	good_suffix[j] = p
```

> [!NOTE]- The Good Suffix Table is of length $m+1$ instead of $m$ because an extra position is needed to handle the case where the entire pattern is a good suffix.
>
> - The table `good_suffix[j]` stores the _rightmost endpoint_ of a suffix `pat[j...m]` elsewhere in the pattern.
> - When `j = 1`, the suffix is `pat[1...m]`, which is the _entire pattern_ itself.
> - There must be a way to define a shift when _no other valid suffix occurrence exists_ in the pattern.
> - By extending the table to `m+1`, a shift can be assigned for cases where the _entire pattern needs to be moved forward_, ensuring correctness in the algorithm.

> [!EXAMPLE]- Example Of Computing The Good Suffix Table
> For `pat = acababacaba` (`m = 11`), the `Z_suffix` values (computed in the previous example) and the initial `good_suffix` array is displayed in the table as:
>
> | `j`           | 1   | 2   | 3   | 4   | 5   | 6   | 7   | 8   | 9   | 10  | 11  | 12  |
> | ------------- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
> | `pat`         | a   | c   | a   | b   | a   | b   | a   | c   | a   | b   | a   |     |
> | `Z_suffix`    | 1   | 0   | 1   | 0   | 5   | 0   | 3   | 0   | 1   | 0   | -   | -   |
> | `good_suffix` | 0   | 0   | 0   | 0   | 0   | 0   | 0   | 0   | 0   | 0   | 0   | 0   |
>
> To populate the table, iterate over each position `p` from `1` to `m-1` and calculate the _starting position—`j`—of a suffix in the pattern_, using:
>
> $$ j = m - Z_{\text{suffix}}[p] + 1 $$
>
> After this, set `good_suffix[j] = p`, giving the _rightmost endpoint_ of a suffix `pat[j...m]` elsewhere in the pattern.
>
> 1. **When `p = 1`:**
>     - `Z_suffix[1] = 1`
>     - `j = m - Z_suffix[1] + 1 = 11 - 1 + 1 = 11`
>     - We set `good_suffix[11] = 1`.
> 1. **When `p = 2`:**
>     - `Z_suffix[2] = 0`
>     - `j = m - Z_suffix[2] + 1 = 11 - 0 + 1 = 12`
>     - We set `good_suffix[12] = 2`.
> 1. **When `p = 3`:**
>     - `Z_suffix[3] = 1`
>     - `j = m - Z_suffix[3] + 1 = 11 - 1 + 1 = 11`
>     - We set `good_suffix[11] = 3` (overwrites the previous value).
> 1. **When `p = 4`:**
>     - `Z_suffix[4] = 0`
>     - `j = m - Z_suffix[4] + 1 = 11 - 0 + 1 = 12`
>     - We set `good_suffix[12] = 4` (overwrites the previous value).
> 1. **When `p = 5`:**
>     - `Z_suffix[5] = 5`
>     - `j = m - Z_suffix[5] + 1 = 11 - 5 + 1 = 7`
>     - We set `good_suffix[7] = 5`.
> 1. **When `p = 6`:**
>     - `Z_suffix[6] = 0`
>     - `j = m - Z_suffix[6] + 1 = 11 - 0 + 1 = 12`
>     - We set `good_suffix[12] = 6` (overwrites the previous value).
> 1. **When `p = 7`:**
>     - `Z_suffix[7] = 3`
>     - `j = m - Z_suffix[7] + 1 = 11 - 3 + 1 = 9`
>     - We set `good_suffix[9] = 7`.
> 1. **When `p = 8`:**
>     - `Z_suffix[8] = 0`
>     - `j = m - Z_suffix[8] + 1 = 11 - 0 + 1 = 12`
>     - We set `good_suffix[12] = 8` (overwrites the previous value).
> 1. **When `p = 9`:**
>     - `Z_suffix[9] = 1`
>     - `j = m - Z_suffix[9] + 1 = 11 - 1 + 1 = 11`
>     - We set `good_suffix[11] = 9`.
> 1. **When `p = 10`**
>     - `Z_suffix[10] = 0`
>     - `j = m - Z_suffix[9] + 1 = 11 - 0 + 1 = 12`
>     - We set `good_suffix[12] = 10`.
>
> After completing all the iterations, the final **Good Suffix Table** (`good_suffix`) for `pat = acababacaba` is:
>
> | `j`           | 1   | 2   | 3   | 4   | 5   | 6   | 7   | 8   | 9   | 10  | 11  | 12  |
> | ------------- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
> | `pat`         | a   | c   | a   | b   | a   | b   | a   | c   | a   | b   | a   |     |
> | `Z_suffix`    | 1   | 0   | 1   | 0   | 5   | 0   | 3   | 0   | 1   | 0   | -   | -   |
> | `good_suffix` | 0   | 0   | 0   | 0   | 0   | 0   | 5   | 0   | 7   | 0   | 9   | 10  |
>
> The resulting **Good Suffix Table** tells us how far to shift the pattern when a mismatch occurs.

## Using The Good Suffix Rule

To apply the **Good Suffix Rule**, the following cases must be handled, based on whether a _suffix of the pattern has a valid alignment elsewhere_.

### Case 1a: Good Suffix Found Elsewhere

If a _mismatch_ occurs at position $k$ in the pattern, and `good_suffix[k+1] > 0`, then the pattern can be shifted by `m - good_suffix[k+1]` places to align the **matched good suffix** withs its _rightmost occurrence elsewhere_ in the pattern.

> [!TIP] As  `good_suffix[k+1]` is an index, in 0-based indexing, we must use `m - good_suffix[k+1] - 1`

### Case 1b: Good Suffix Not Found Elsewhere

If a _mismatch_ occurs at position $k$ in the pattern, and `good_suffix[k+1] = 0`, then _no proper alignment exists_ for the **good suffix** in the pattern. Instead, a shift based on the **matched prefix** is required.

> [!FAIL] Naively shifting by `m` may skip valid matches, as a suffix of the good suffix might still occur elsewhere in the pattern.

#### Matched Prefix

![[matched_prefix_diagram.png]]

The **matched prefix** value `matched_prefix[k+1]` is the _length of the longest suffix_ of the _good suffix_ `pat[k+1...m]` that matches a _prefix of the pattern_ `pat[1...m−k]`.

When `good_suffix[k+1] = 0`, this allows a safe shift of `m − matched_prefix[k+1]` positions.

These values can be precomputed in `O(m)` time using the **Z-algorithm**.

```python
def matched_prefix_table(pattern: str):
    m = len(pattern)
    # Step 1: Compute the Z-array for the pattern.
    # Z[i] gives the length of the longest substring starting at i 
    # that matches the prefix of pattern.
    Z = z_algorithm(pattern)

    # Step 2: Initialize the matched_prefix array.
    # matched_prefix[i] will eventually store the length of the longest prefix of pattern
    # that matches the suffix starting at position i.
    matched_prefix = [0] * m

    # Step 3: Scan Z-array from right to left.
    # We maintain `max_l`, which tracks the maximum length of a matching prefix found so far 
    # that aligns with a suffix starting at or after position i.
    max_l = 0
    for i in range(m - 1, -1, -1):
        # If Z[i] == m - i, then the substring from i to the end is a suffix
        # that exactly matches a prefix of the pattern.
        if Z[i] == m - i:
            max_l = Z[i]

        # Regardless of whether the current Z[i] is a full suffix or not, 
        # we store the maximum length we've seen so far.
        # This ensures matched_prefix[i] always has the longest matching prefix
        # that can be found among any suffix starting at or after i.
        matched_prefix[i] = max_l

    return matched_prefix
```

> [!EXAMPLE]- Example of Calculating Matched Prefix Values
>
> Once again consider `pat[1...11] = a c a b a b a c a b a`:
>
> | `i`              | 1   | 2   | 3   | 4   | 5   | 6   | 7   | 8   | 9   | 10  | 11  | 12  |     |
> | ---------------- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
> | `pat`            | a   | c   | a   | b   | a   | b   | a   | c   | a   | b   | a   |     |     |
> | `Z_suffix`       | 1   | 0   | 1   | 0   | 5   | 0   | 3   | 0   | 1   | 0   | -   | -   |     |
> | `good_suffix`    | 0   | 0   | 0   | 0   | 0   | 0   | 5   | 0   | 7   | 0   | 9   | 10  |     |
> | `matched_prefix` |     |     |     |     |     |     |     |     |     |     |     |     |     |
>
> The corresponding matched prefix values are calculated as:
>
> - For each `i = k+1`, we compare each suffix of `pat[k+1...m]` with the prefix `pat[1...m-k]`, and then store the length of the largest suffix that matches the prefix.
>
> | `i = k+1` | Suffix: `pat[k+1...m]` | Prefix: `pat[1...m-k]` | Matched Prefix | `matched_prefix[i]` |
> | --------- | ---------------------- | ---------------------- | -------------- | ------------------- |
> | 1         | `acababacaba`          | `acababacaba`          | `acababacaba`  | $11$                |
> | 2         | `cababacaba`           | `acababacab`           | `acaba`        | $5$                 |
> | 3         | `ababacaba`            | `acababaca`            | `acaba`        | $5$                 |
> | 4         | `babacaba`             | `acababac`             | `acaba`        | $5$                 |
> | 5         | `abacaba`              | `acababa`              | `acaba`        | $5$                 |
> | 6         | `bacaba`               | `acabab`               | `acaba`        | $5$                 |
> | 7         | `acaba`                | `acaba`                | `acaba`        | $5$                 |
> | 8         | `caba`                 | `acab`                 | `a`            | $1$                 |
> | 9         | `aba`                  | `aca`                  | `a`            | $1$                 |
> | 10        | `ba`                   | `ac`                   | `a`            | $1$                 |
> | 11        | `a`                    | `a`                    | `a`            | $1$                 |
> | 12        | -                      | -                      | -             | $0$                   |
>
> This results in our final table
>
> | `i`              | 1   | 2   | 3   | 4   | 5   | 6   | 7   | 8   | 9   | 10  | 11  | 12  |
> | ---------------- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
> | `pat`            | a   | c   | a   | b   | a   | b   | a   | c   | a   | b   | a   | -   |
> | `Z_suffix`       | 1   | 0   | 1   | 0   | 5   | 0   | 3   | 0   | 1   | 0   | -   | -   |
> | `good_suffix`    | 0   | 0   | 0   | 0   | 0   | 0   | 5   | 0   | 7   | 0   | 9   | 10  |
> | `matched_prefix` | 11  | 5   | 5   | 5   | 5   | 5   | 5   | 1   | 1   | 1   | 1   | -   |

> [!TIP] As `matched_prefix[k+1]` is a length, the formula remains `m - matched_prefix[k+1]` in 0-based indexing.

### Case 2: Exact Match Found

If an _exact occurrence of the pattern was found in the text_ at a position starting from $j$, i.e. `pat[1...m]` fully matches `text[j...j+m-1]`. Then the pattern can be shifted by `m - matched_prefix[2]` positions.

This is because `matched_prefix[2]` gives the _longest prefix of the pattern_, that also _appears as a suffix_ in `pat[2...m]`, so we can safely _realign this overlapping prefix with the suffix of the current match_ — avoiding redundant comparisons and ensuring that the next potential match is not missed.

> [!EXAMPLE]- Example of Exact Match
>
> For example, consider the pattern `pat = acababacaba`.
>
> Here, `matched_prefix[2] = 5`, which means the longest prefix of `pat` — namely `acaba` — also appears as a suffix in the substring `pat[2...m]` (i.e., `cababacaba`).
>
> If an exact match of the pattern is found at some position `j` in the text, we can safely shift the pattern by **`m - matched_prefix[2] = 11 - 5 = 6`** positions.
>
> This shift realigns the overlapping prefix `acaba` from the start of the pattern with its corresponding suffix in the previous match, ensuring that no potential matches are skipped and redundant comparisons are avoided.
