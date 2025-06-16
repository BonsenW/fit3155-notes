---
parent:
  - "[[FIT3155 - Advanced Data Structures And Algorithms (2025S1)]]"
category:
  - 5 - Data Compression Algorithms
order: 4
---

**LZ77** is a _lossless compression algorithm_ based on a **sliding window** approach. It is a _dictionary-based encoding_ method that _dynamically references previously seen text_ to compress data.

## Sliding Window Structure

The sliding window is conceptually divided into two parts:

1. **Search Window (Dictionary / Past):**
    - Contains _already encoded data_.
    - Used to _find matching substrings_ for compression.
2. **Lookahead Buffer (Future):**
    - Contains _data to be encoded_.
    - _Scanned_ to find the _longest match in the search window_.

At each step, the encoder _examines the lookahead buffer_ and _searches the past (search window)_ for the _longest match_.

While it is possible to have the _entire past and future accessible_ (from the start to the end of the string), in practice _both are bounded_ to limit memory usage. For example, a `1MB` search window and a `2MB` lookahead buffer allow the encoder to _look back $1$ million characters_ and _ahead $2$ million characters_, respectively.

## Encoding Strategy

To _encode_ the input text:

1. Find the **longest match**:
	- Scan the **search window (past)** for the _longest substring_ that _matches from the start_ of the **lookahead buffer (future)**.
	- If the match _extends beyond the search window_, it's still valid.
	- If the match reaches the _end of the lookahead buffer_, it stops, but the `next_char` can still be taken.
2. Encode as a **triple**:
    - `offset` — _Distance_ back to where the _match begins in the search window_.
	    - Encoded using a [[Prefix-Free Coding For Integers|prefix-free integer code]]
    - `length` — The _number of characters matched_.
	    - Encoded using a [[Prefix-Free Coding For Integers|prefix-free integer code]]
    - `next_char` — The character _following the matched substring_ in the _lookahead buffer_.
	    - Encoded using [[Prefix-Free Codes#Huffman Coding|Huffman Coding]] based on character frequencies
3. Output the **binary representation**:
	- The triple is stored as `<offset><length><next_char>`, in binary.
4. Advance the **window**:
	- Increase the _search window size_ by `length + 1` (up to its limit), or _shift it_ by `length + 1` if already at capacity.
	- Move the _start position in the lookahead buffer_ forward by `length + 1`.

This process is repeated until the _entire input is encoded_. Then, an **encoded header**, containing the _length of the original input_ and the _Huffman codewords_, is _prepended to the compressed data_ to ensure **lossless decoding**.

## Decoding Strategy

To _decode_ the compressed binary data:

1. Read the **encoded header**:
    - Extract the _original input length_.
    - Load the **Huffman codebook** used to decode `next_char`.
2. Decode each **triple**:
    - `offset` — Decode using the same **prefix-free integer code** used during encoding.
    - `length` — Also decoded using a **prefix-free integer code**.
    - `next_char` — Decoded using the provided **Huffman codebook**.
3. Reconstruct the **substring**:
    - From the current position in the output, go back `offset` characters.
    - Copy `length` characters from that position into the output.
    - Append `next_char` immediately after the copied substring.
4. **Advance the Output Position:**
    - Move forward by `length + 1` in the reconstructed output.
    - This becomes the _new position for processing the next triple_.

Repeat this process until the _number of output characters matches the original input length_ (as specified in the header). This ensures that the _entire original text is exactly reconstructed_, making the decoding process **lossless**.

## LZSS (Lempel-Ziv-Storer-Szymanski) Variation

**LZSS (Lempel-Ziv-Storer-Szymanski)** is a variation of the LZ77 algorithm where instead of always using the full triple, it introduces **conditional encoding strategies** to _reduce the number of bits used during compression_.

Each substring is encoded using _one of two formats_ based on the _length of the match_:

1. **Format 1 (Literal Character):**
	- Used when the **match length** is _less than_ a threshold $\delta$ (typically $\delta = 3$ for English text)
    - Encoded as `<1-bit flag, char>` as the character is _stored directly without referencing past data_.
2. **Format 0 (Pointer):**
    - Used when the **match length** is _greater than or equal_ to $\delta$.
    - Encoded as `<0-bit flag, offset, length>` without the `next_char`.

In standard LZ77, encoding short matches still requires a _full offset and length_, which can be **bit-expensive**, especially if the offset is large. For such short matches, simply _storing the character directly_ often uses _fewer bits_.
 