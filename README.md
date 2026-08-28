# File Compression Using Huffman Coding

A lossless file compression and decompression system implemented in C++ using the **Huffman Coding algorithm**.

The program analyzes character frequencies in an input file, constructs a Huffman Tree, generates variable-length binary codes, and replaces each character with its corresponding Huffman code. The compressed file can be decompressed to reconstruct the original file without any data loss.

---

## Features

- Lossless file compression and decompression
- Huffman Tree based encoding
- Frequency-based variable-length binary codes
- Custom compressed `.spd` file format
- Preserves the original file data during decompression
- Supports text files
- Uses a two-pass compression process

---

## How Huffman Compression Works

Huffman Coding is a **greedy algorithm** that assigns shorter binary codes to frequently occurring characters and longer codes to less frequent characters.

For example, consider the input:

```text
aabcbaab
