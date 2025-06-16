---
parent:
  - "[[FIT3155 - Advanced Data Structures And Algorithms (2025S1)]]"
category:
  - 5 - Data Compression Algorithms
order: 1
---

Data streams generate _quintillion bytes of data daily_, containing various objects (texts, images, structured tables, etc). **Compression** of this data is required to _save space and time in storage, retrieval and transmission_.

## Data Compression

**Data compression** is the practice of _representing information in a compact form_. It is achieved by identifying and exploiting _repeat-patterns_ in data.

![[Data Compression Algorithms.png]]

**Lossless data compression** algorithms allow _encoding data into a compact form_ which can be _perfectly reconstructed (decoded)_ to get back the original data.

## Fixed-Length Codewords

**Fixed-length codewords** are an encoding method where _each symbol is represented by a codeword of the same length_, using the _same number of bits regardless of the symbol's frequency_.

An example of this is **ASCII** , where each character is represented by a _7 or 8-bit binary code_, and such, _every symbol_, whether common or rare, gets the _same bit length_.

**This uniformity means:**

- _Encoding is fast and straightforward_ as there is no need to _track symbol frequencies_.
- _Decoding is fast and straightforward_ as the system always knows _how many bits to read per symbol_.
- There's no need for delimiters or complex parsing logic.

However, _fixed-length encoding is not space-efficient_. It assumes all symbols are equally likely, which rarely reflects real data. More efficient schemes use **variable-length codes**, assigning _shorter codes to more frequent symbols_.

> [!NOTE] If you open a compressed file in a plain text editor, you may see gibberish. That's because compressed files often use variable-length encoding, but the editor tries to interpret every 8 bits as a character.

## Variable-Length Codewords

**Variable-length codewords** are an encoding method where _each symbol is assigned a codeword of varying length (bits)_, depending on its _probability of occurrence_.

Symbols that appear more frequently are given _shorter codewords_, while rarer symbols receive _longer ones_. This strategy _reduces the total number of bits needed_ to represent the data, making it _more space-efficient_ than fixed-length encoding.

**This approach means:**

- Encoding and decoding are _more complex_, requiring knowledge of _codeword boundaries and symbol frequencies_.
- It enables _compression_, as the _average bit length per symbol is minimised_.
- To avoid ambiguity during decoding, the scheme must ensure that _no codeword is a prefix of another_ (i.e. [[Prefix-Free Codes|prefix-free]])

An example is **Morse code**, where frequent letters like `E` and `T` have shorter representations (`.` and `-`), while rare letters like `Q` or `Z` have longer ones.

> [!NOTE] Many compression algorithms, like [[Prefix-Free Codes#Huffman Coding|Huffman Coding]] and arithmetic coding, are based on variable-length encoding, leveraging symbol frequency to minimise file size.
