---
parent: "[[FIT3155 - Advanced Data Structures And Algorithms (2025S1)]]"
category: 2 - The Boyer-Moore Algorithm
order: 4
---

**Boyer-Moore** leverages both the **extended bad character rule** and the **good suffix rule** to compute the _maximum possible shift_ at each alignment, significantly improving efficiency over naive matching.

## Overview Of The Algorithm

1. **Pre-process the pattern `pat[1...m]` to compute:**
	- The $R_k$ values needed for the _extended bad character shift rule_, and
	- The `good_suffix` and `matched_prefix` values need for the _good suffix shift rule_
2. **The main search algorithm proceeds as follows**:
	1. Align `pat[1...m]` with `text[1...n]`, and scan characters _right-to-left_ within the current alignment.
	2. If a **mismatch** occurs,
		- Use the _bad character rule_ to compute a potential shift, denoted as $n_{bc}$
		- Use the _good suffix rule_ to compute a second shift, denoted as $n_{gs}$
		- Shift the pattern to the right by **$\max(n_{bc}, n_{gs})$** positions
	3. If a **complete match** occurs:
		- Report the match position
		- Then shift the pattern by `m - matched_prefix[2]` positions

The **Boyer-Moore** algorithm requires **Galil's optimisation** to achieve _linear-time complexity_ in the worst case, as without, the time complexity can degrade to $O(mn)$.

> [!EXAMPLE]- Worst-Case Example for Boyer-Moore
>
> Let `text[1...10] = aaaaaaaaaa` and `pat[1...3] = aaa`.
>
> In this case, every valid alignment between `pat` and `text` results in a complete match.
>
> Since `m - matched_prefix[2] = 1`, the pattern shifts by only one position each time. This means Boyer-Moore examines all possible alignments, resulting in an $O(mn)$ time complexity.
>
> Clearly, this is inefficient despite all matches being trivial.

## Galil's Optimisation

**Galil's optimisation** is a technique that avoids _redundant character comparisons_ during the search phase of the Boyer-Moore algorithm:

- Each time the pattern _shifts_, there's often _regions of the pattern_ that are _guaranteed to match the text_ at the new alignment.
- These matching regions arise naturally from the logic behind the **good suffix** and **matched prefix** rules.
- Galil's insight is to _skip comparisons in these known-matching regions_ in the next iteration, thus avoiding unnecessary work.

### Implementing Galil's Optimisation

To implement this optimisation, maintain two indices:

- `start` — the _leftmost index_ of the region that is _know to match_
- `stop` — the _rightmost index_ of the matching region

When the pattern is _realigned_, the **right-to-left scan** of the pattern:

- Starts from the end (`pat[m]`) and proceeds down to `stop + 1`.
- _Skips the region_ from `start` to `stop` entirely.
- Resumes from `start - 1` down to `pat[1]` if needed.

This segmentation ensures that the known-matching region `pat[start ... stop]` is _never re-compared_ against the text.

### Two Cases To Consider

**There are two main scenarios in which Galil's optimisation is applied:**

![[galil_optimisation_good_suffix_diagram.png]]

1. **Good Suffix Shift**
	- If a _mismatch occurs_ at some position $k$, and the _good suffix rule_ suggests a shift such that `good_suffix[k+1] = p > 0`
	- Then it is known that `pat[p-m+k+1...p]` matches `txt[j+k...j+m-1]`
	- Therefore, comparisons in this region can be skipped in the next scan, and the variable are set as:
		- `start = p - m + k + 1`
		- `stop = p`

![[galil_optimisation_matched_prefix_diagram.png]]

2. **Matched Prefix Shift**
	- If the shift is based on a _matched prefix_, (when `good_suffix[k+1] = 0`),
	- Then the prefix `pat[1...matched_prefix[k+1]` matches `txt[j+m-matched_prefix[k+1]...j+m-1]`
	- Therefore, comparisons in this region can be skipped in the next scan, and the variable are set as:
		- `start = 1`
		- `stop = matched_prefix[k+1]`

**Galil's optimisation** ensures that Boyer-Moore does not _re-check character pairs that are already known to match_. By efficiently skipping over these regions, the algorithm maintains its _worst-case time complexity of $O(n)$_ after an initial $O(m)$ pre-processing phase.

> [!EXAMPLE]- Worst-Case Example with Galil's Optimisation
>
> Let `text[1...10] = aaaaaaaaaa` and `pat[1...3] = aaa`.
>
> As before, every valid alignment between `pat` and `text` results in a complete match. Without optimisation, **Boyer-Moore** shifts by `m - matched_prefix[2] = 1` each time, re-checking almost every character.
>
> With **Galil's optimisation**, after the _first match is found_, the region `pat[1...matched_prefix[2]] = pat[1...2]` is known to match the corresponding region in the text. So on the next shift:
>
> - Set `start = 1` and `stop = matched_prefix[2] = 2`
> - During the right-to-left scan, we skip comparing `pat[1...2]`, since it's guaranteed to match
> - The scan only needs to compare `pat[3]` with `txt[j + 2]`, and then immediately confirms another full match
>
>
> This process repeats for each alignment: only _one comparison_ (the rightmost character) is needed at each step, instead of 3.
>
> As a result, the algorithm still explores all alignments, but now does so in **linear time**. The number of character comparisons is reduced from $O(mn)$ to $O(n)$ — achieving the _optimal performance_ Boyer-Moore promises in theory.
