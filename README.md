# CLI Huffman File Compressor

A high-performance **C++17 command-line application** that performs **lossless text file compression and decompression** using the **Huffman Coding** algorithm. The project builds an optimal Huffman tree based on character frequencies, serializes encoded data using bitwise operations, and supports **Base64 encoding** for safe storage and transmission.

## Features

- Lossless text file compression and decompression
- Huffman tree construction using a Min-Heap (`priority_queue`)
- Optimal prefix code generation through tree traversal
- Efficient bit-level serialization using bitwise operations
- Base64 encoding and decoding for text-safe compressed output
- Fast command-line interface with file-based input and output
- Written entirely in modern C++17

## Tech Stack

**Language**
- C++17

**Data Structures**
- Binary Tree
- Min-Heap (`priority_queue`)
- Hash Map (`unordered_map`)

**Concepts**
- Huffman Coding
- Greedy Algorithms
- Bit Manipulation
- File I/O
- Base64 Encoding

## Algorithm

1. Read the input file and compute character frequencies.
2. Build a Huffman Tree using a Min-Heap.
3. Generate optimal prefix codes by traversing the tree.
4. Encode the input text using the generated codes.
5. Pack encoded bits into bytes using bitwise operations.
6. Encode the binary output using Base64.
7. Reverse the process during decompression to reconstruct the original file.

## Build

```bash
g++ -std=c++17 -O3 main.cpp -o huffman
```

## Usage

### Compress

```bash
./huffman -c input.txt compressed.txt
```

### Decompress

```bash
./huffman -d compressed.txt output.txt
```

## Example

| Input | Output |
|-------|--------|
| `input.txt` | `compressed.txt` |
| `compressed.txt` | `output.txt` |

> Compression efficiency depends on the character distribution of the input. Files with more repetitive data generally achieve higher compression ratios.

## Core Concepts Demonstrated

- Huffman Coding
- Binary Trees
- Priority Queues
- Greedy Algorithms
- Bitwise Operations
- File Handling
- Command-Line Application Development

## Requirements

- C++17 or later
- GCC / Clang / MSVC
