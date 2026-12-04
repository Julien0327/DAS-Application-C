# DAS-Application-C

A reference collection of C programs covering fundamental data structures, classic algorithms, and small applications. The examples are intended for learning and review: each implementation is self-contained, straightforward, and easy to compile.

## Overview

- 21 standalone programs organized into three categories.
- Written in C-style C++ with no third-party dependencies.
- One `main` function per file, so every example can be compiled and run independently.

## Project Structure

```
.
├── Data Structures/    # 14 data structure implementations
├── Algorithms/         # 5 classic algorithm implementations
└── Applications/       # 2 complete application programs
```

### Data Structures (14)

| File | Description |
| --- | --- |
| `Sequential List.cpp` | Array-based linear list |
| `Dynamic Linked List.cpp` | Dynamically allocated singly linked list |
| `Static Linked List.cpp` | Array-based linked list (cursor implementation) |
| `Circular Linked List.cpp` | Circular singly linked list |
| `Sequential Stack.cpp` | Array-based stack |
| `Linked Stack.cpp` | Linked stack |
| `Sequential Queue.cpp` | Array-based queue |
| `Sequential Circular Queue.cpp` | Circular array-based queue |
| `Linked Queue.cpp` | Linked queue |
| `Linked Binary Tree.cpp` | Linked binary tree with traversals |
| `Sequential Complete Binary Tree.cpp` | Array-based complete binary tree |
| `Max Heap.cpp` | Max heap |
| `Min Heap.cpp` | Min heap |
| `Directed Graph.cpp` | Directed graph (adjacency list) with DFS and BFS |

### Algorithms (5)

| File | Description |
| --- | --- |
| `Binary Search.cpp` | Binary search on a sorted array |
| `Huffman Coding.cpp` | Huffman encoding and decoding |
| `Dijkstra Shortest Path.cpp` | Dijkstra's shortest path algorithm |
| `Sequential Stack Bracket Matching.cpp` | Bracket matching using an array-based stack |
| `Linked Stack Palindrome.cpp` | Palindrome check using a linked stack |

### Applications (2)

| File | Description |
| --- | --- |
| `Sequential Book List.cpp` | Book management system with array-based storage |
| `Linked Book List.cpp` | Book management system with linked storage |

## Build and Run

Compile any file directly with a C/C++ compiler. For example:

```bash
gcc "Data Structures/Sequential List.cpp" -o "Sequential List.exe"
./Sequential List.exe
```

Paths containing spaces should be quoted. Generated binaries and editor-specific configuration are excluded from version control via `.gitignore`.

## Conventions

- Each source file is a standalone program with its own `main` function.
- File names use Title Case with spaces and are grouped by topic for quick lookup.
- Implementations favor readability and correctness over production-level optimization, making them suitable as study references.
