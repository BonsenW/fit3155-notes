---
parent:
  - "[[FIT3155 - Advanced Data Structures And Algorithms (2025S1)]]"
category:
  - 5 - Data Compression Algorithms
order: 2
---

[[Introduction To Data Compression#Variable-Length Codewords|Variable-length codewords]] must be designed so that **decoding is unambiguous** as a situation could arise where _one codeword is a prefix of another_, which can lead to _multiple possible interpretations of a message_:

> [!EXAMPLE] Example Of Ambiguous Decoding
>
> Given the code words:
>
> $$ A = 0 \quad B = 1 \quad C = 10 \quad D = 101 $$
>
> Encoding the message `BABA` yields `1010`. However, this sequence can be decoded in multiple ways:
>
> 1. `1 0 1 0` as `B A B A`
> 2. `10 10` as `C C`
> 3. `101 0` as `D A`
>
> This ambiguity arises because _some codewords are prefixes of others_ (e.g., `1`, `10`, and `101`).

To prevent this, **prefix-free codes** are used, where _no codeword is a prefix of another_. This ensures that each message has a _unique decoding_.

> [!EXAMPLE] Example Of Prefix Free Codewords (Unambiguous Decoding)
>
> Given the code word:
>
> $$ A = 0 \quad B = 10 \quad C = 110 \quad D = 111 $$
>
> Note how _no code word is a prefix of another_; decoding is _unambiguous_ as no codewords overlaps with the start of another.

> [!TIP] It's not that two codes can't have a shared prefix, but instead, one code in its entirety, cannot be a prefix of another.

## Huffman Coding

**Huffman coding** is a **greedy algorithm** that generates **prefix-free codewords** based on the frequencies of symbols. It ensures that _more frequent characters get shorter codes_, while _less frequent ones get longer codes_, minimising the total number of bits used.

It takes as input the _frequencies or probabilities_ of each symbol and constructs an _optimal binary prefix code_ (i.e. shortest codeword for most frequent character, 2nd shortest for 2nd most, and so on).

### Constructing The Huffman Tree

Huffman coding builds a **binary tree** where each **leaf node** represents a _symbol_ and each **internal node** represents the _combined frequency of its child nodes_.

1. Start with a _list of all symbols_ and _their frequencies_.
2. Create a **leaf node** for each _symbol_ and insert them into a **priority queue (min-heap)** sorted by _frequency_.
3. While _more than one node remains_:
    1. **Remove** the _two nodes with the lowest frequencies_.
    2. **Combine** them into a _new internal node_ with the _new frequency being the sum of the two_.
    3. **Insert** the new node _back into the queue_.
4. The final remaining node is the _root of the Huffman tree_.

Once the **Huffman tree** is _fully constructed_, then _traverse each root-to-leaf path_ to assign **binary codewords** to _each symbol (leaf)_. This determines its codewords (typically left adds `0` and right adds `1`).

Additionally, **decoding** involves _traversing the Huffman tree from the root_, following each bit (`0` for left, `1` for right) until a _leaf is reached_, which _yields the corresponding symbol_.

This structure guarantees that each symbol is assigned a _unique binary path_ and _no codeword is a prefix of another_

> [!EXAMPLE]- Example Of Huffman Coding
>
> Given the string `A_DEAD_DAD_CEDED_A_BAD_BABE_A_BEADED_ABACA_BED`, the character frequencies are:
>
> $$C : 2 \quad\quad B : 6 \quad\quad E : 7 \quad\quad \_ : 10 \quad\quad D : 10 \quad\quad A : 11$$
>
> **Step 1 —** Initialise a priority queue `Q` with leaf nodes for each symbol, sorted by ascending frequency::
>
> - `Q = [C (2), B (6), E (7), _ (10), D (10), A (11)]`
>
> **Step 2 —** Remove the two lowest-frequency nodes: `C` and `B`, combine them into a new internal node `CB` with frequency `2 + 6 = 8`. Note that `CB` has `C` and `B` as its children.
>
> **Step 3 —** Insert `CB` back into the priority queue `Q = [E (7), CB (8), _ (10), D (10), A (11)]`
>
> Continue combining the two lowest-frequency nodes until one node remains (the full tree).
>
> ![[huffman_coding_example.png]]
>
> Note that at **7.**, a mapping has been constructed via root-to-leaf traversal, and at **8.**, a simple exact match traversal can be used to decode the string.

### Why The Code Is Prefix-Free

In a **binary tree**, no two leaf nodes can _share the exact same root-to-leaf path_. Since Huffman codes are _derived from leaf paths_, and _only leaves represent valid symbols_, it's impossible for one codeword to be a prefix of another.

For a codeword to be a prefix of another, it would have to _correspond to an internal node_ (i.e. an incomplete path), but Huffman assigns codewords only to **leaf nodes**, ensuring prefix-freeness.

> [!INFO]- Proof By Contradiction
>
> Suppose, for contradiction, that one codeword `c₁c₂...cₖ` is a prefix of another `c₁c₂...cₖ...cₙ`, where `k < n`. In the Huffman tree, this implies:
>
> - `c₁c₂...cₖ` leads to a node that must be a **leaf** (since it represents a complete codeword),
>
> - but the path continues to `cₖ₊₁`, so the node at `c₁c₂...cₖ` must also be an **internal node**.
>
>
> This is a contradiction _a node cannot be both a leaf and have children_.
>
> Additionally, if `k = n`, then you're comparing a codeword to itself.
>
> Hence, Huffman codes are always **prefix-free**.

> [!FAIL] This algorithm fails to generate [[Prefix-Free Coding For Integers|prefix-free codes for integers]]
