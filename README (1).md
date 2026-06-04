# 🔍 CodeVault — Duplicate Code & Plagiarism Detector

<p align="center">
  <img src="https://img.shields.io/badge/Language-C%2B%2B-blue?style=for-the-badge&logo=cplusplus" />
  <img src="https://img.shields.io/badge/Database-SQLite-lightgrey?style=for-the-badge&logo=sqlite" />
  <img src="https://img.shields.io/badge/Algorithm-Hashing%20%7C%20Trie%20%7C%20Suffix%20Array-orange?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge" />
</p>

> A high-performance C++ engine that detects duplicate and plagiarised code across large repositories using hashing, trie-based token indexing, and suffix arrays — resistant to cosmetic edits and variable renaming.

---

## 📌 Overview

CodeVault is a structural code similarity detector built for scale. Unlike simple diff tools, it normalises source code before comparison — stripping formatting and renaming identifiers — so it catches copied logic even when the surface appearance has been altered. Results and historical comparisons are persisted in an embedded SQLite database.

---

## ✨ Features

- 🔑 **Token-level hashing** — near-O(1) candidate lookup across thousands of files
- 🌲 **Trie-based token indexing** — fast prefix traversal for shared sub-sequence detection
- 📐 **Suffix array comparison** — identifies the longest common sub-strings between any pair of files
- 🧹 **Normalisation pipeline** — strips whitespace, unifies formatting, renames identifiers before comparison
- 🗄️ **SQLite result store** — persists similarity scores, matched regions, and full comparison history
- ⚙️ **Configurable threshold** — tune the similarity cutoff to control false-positive rate

---

## 🛠️ Tech Stack

| Category | Technology |
|---|---|
| Language | C++17 |
| Indexing | Trie, Suffix Array |
| Hashing | Polynomial Rolling Hash |
| Storage | SQLite (embedded) |
| Build System | CMake |

---

## 🚀 Getting Started

### Prerequisites

```bash
# Install SQLite3 and CMake
sudo apt install libsqlite3-dev cmake g++
```

### Build & Run

```bash
git clone https://github.com/priyanshu-bhardwaj/CodeVault.git
cd CodeVault
mkdir build && cd build
cmake ..
make
./CodeVault --dir /path/to/codebase --threshold 0.75
```

### Example Output

```
Comparing 142 files...
[MATCH] solution_a.cpp <-> solution_b.cpp  →  Similarity: 87.3%
[MATCH] lab3.cpp       <-> submitted.cpp   →  Similarity: 91.0%
Results saved to codevault.db
```

---

## 📁 Project Structure

```
CodeVault/
├── src/
│   ├── main.cpp
│   ├── tokenizer.cpp / tokenizer.h   # Lexing + normalisation
│   ├── hasher.cpp / hasher.h         # Rolling hash engine
│   ├── trie.cpp / trie.h             # Trie index
│   ├── suffix_array.cpp              # Suffix array builder
│   └── db_manager.cpp / db_manager.h # SQLite persistence
├── tests/
├── CMakeLists.txt
└── README.md
```

---

## 🧠 Algorithm Details

### Normalisation Pipeline
Before any comparison, each file is tokenised, variable names are anonymised (e.g. `int x` → `int VAR`), and whitespace is collapsed. This ensures cosmetic edits don't mask true similarity.

### Suffix Arrays
Built over the normalised token sequence of each file. The Longest Common Extension (LCE) query on suffix arrays finds the longest shared sub-string in **O(n log n)** preprocessing and **O(1)** per query.

### Trie Indexing
Token n-grams are inserted into a prefix trie, enabling fast look-up of all files that share a given token sequence — reducing the O(n²) comparison to a much smaller candidate set.

---

## 👤 Author

**Priyanshu Bhardwaj**
B.Tech Mechanical Engineering — IIT Guwahati
📧 p.bhardwaj@iitg.ac.in | bhardwajpriyanshu2102@gmail.com
🔗 [LinkedIn](https://linkedin.com/in/priyanshu-bhardwaj-4bb652213)

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).
