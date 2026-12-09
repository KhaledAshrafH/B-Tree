<div align="center">

<img src="assets/B-Tree-cover-rounded.png" alt="B-Tree cover" width="100%" />

# B-Tree

**Generic B-Tree class template in C++ for any key type and any order: sorted insertion, median node splits that grow the tree from the root, and level-by-level printing.**

<p>
  <img src="https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" alt="C++" />
</p>

<a href="https://khaledashraf.vercel.app/en/projects/b-tree"><b>Portfolio</b></a> &nbsp;•&nbsp; <a href="https://github.com/KhaledAshrafH/B-Tree/issues"><b>Report an Issue</b></a>

</div>

---

## 📖 About

A from-scratch **B-Tree** written in C++ for the *Advanced Data Structures* course. A B-Tree is a balanced search tree with a high branching factor: every node holds several sorted keys, so the tree stays very shallow. That is why databases and file systems use B-Trees for their indexes.

The whole structure is one generic class template, `BTree<T, Order>`. `T` is the key type (tested with `int`, `char` and `std::string`) and `Order` is the maximum number of children per node, fixed at compile time. A node of order *m* holds at most *m − 1* keys. Every node except the root keeps at least ⌈*m*/2⌉ − 1 keys, and all leaves sit on the same level.

## ✨ Highlights

- **Generic in key type and order**: `BTree<int, 3>`, `BTree<char, 5>`, `BTree<std::string, 4>`, `BTree<int, 64>`… Order 3 gives a 2-3 tree, and order 4 a 2-3-4 tree.
- **Insertion with median splits**: the key goes down to the correct leaf and is sorted into place. A node that reaches `Order` keys is split around its median, and the median moves up into the parent. The split can propagate up to the root.
- **Grows from the root**: a root split creates a new root. That is the only way the height increases, so every leaf always stays at the same depth.
- **Overflow slot**: each node allocates `Order` key slots and `Order + 1` child pointers, one more than it may keep. A node can overflow by one key, and is then split right away.
- **Duplicates allowed**: equal keys are kept, and the in-order sequence matches a `std::multiset` (see [Verification](#-verification)).
- **Level-by-level printing**, one line per level, with each node shown as `|k1|k2|…|`.
- **Memory**: a recursive destructor frees every node. AddressSanitizer and LeakSanitizer report no errors or leaks over 100,000 inserts.

## 🧠 How It Works

```mermaid
flowchart TD
    A["Insert(k)"] --> B{"Tree empty?"}
    B -- yes --> C["Create the root holding k"]
    B -- no --> D["Descend into child i: the first i with k ≤ keys[i],<br/>or the last child"]
    D --> E["Leaf: append k and sort it into place"]
    E --> F{"Node now holds Order keys?"}
    F -- no --> G["Done"]
    F -- "yes, inner node" --> H["Split around the median.<br/>The median goes into the parent,<br/>the right half becomes a new sibling."]
    H --> F
    F -- "yes, root" --> J["Split the root. The median becomes<br/>a new root, and the height grows by 1."]
    J --> G
```

**A split, step by step.** In a tree of order 5 (at most 4 keys per node), inserting `5` into the full leaf `|1|2|3|4|` overflows it. The median, at index 5 / 2 = 2, moves up. These are the program's real outputs before and after the insert:

```text
|1|2|3|4|                 →            |3|
                                       |1|2| |4|5|
```

Printing the order-3 tree from `main()` after each `Insert` shows its two splits (real output, condensed):

```text
Insert(1)   |1|
Insert(5)   |1|5|
Insert(0)   |1|                  ← |0|1|5| overflowed: 1 moved up into a new root
            |0| |5|
Insert(4)   |1|
            |0| |4|5|
Insert(3)   |1|4|                ← |3|4|5| overflowed: 4 moved up into the root
            |0| |3| |5|
Insert(2)   |1|4|
            |0| |2|3| |5|
```

### Complexity

With *m* = `Order`, *n* = number of keys and *h* = height:

| Operation | Cost | Why |
|---|---|---|
| `Insert` | O(*m* · log<sub>⌈m/2⌉</sub> *n*) | a linear scan of up to *m* keys on each level, plus an O(*m*) shift for the leaf insert or a split |
| Split | O(*m*) | copies the right half of the keys and child pointers into a new node |
| Height | *h* ≤ 1 + log<sub>⌈m/2⌉</sub>((*n* + 1) / 2) | every non-root node keeps at least ⌈*m*/2⌉ − 1 keys |
| `getHeight` | O(*h*) | follows the leftmost children down to a leaf |
| `Print` | O(*n*) | each level is reached by a walk from the root; the upper levels hold only a small fraction of the nodes |
| Memory | O(*n*) | *m* key slots and *m* + 1 child pointers per node |

## 💬 Example

`main()` builds the two trees from the course examples: an order-3 tree of `int` and an order-5 tree of `char`.

```cpp
BTree<int, 3> t1;                  // inserts 1 5 0 4 3 2
BTree<char, 5> t;                  // inserts G I B J C A K E D S T R L F H M N P Q
t1.Print();
t.Print();
```

Real output:

```text
|1|4|
|0| |2|3| |5|

|K|
|C|G| |N|R|
|A|B| |D|E|F| |H|I|J| |L|M| |P|Q| |S|T|
```

The second tree, drawn as a tree:

```text
                         K
             ┌───────────┴───────────┐
            C G                     N R
     ┌───────┼───────┐       ┌───────┼───────┐
    A B    D E F   H I J    L M     P Q     S T
```

### API

| Member | Description |
|---|---|
| `BTree<T, Order>()` | Empty tree. `Order` is the maximum number of children per node (use 3 or more). |
| `void Insert(T value)` | Inserts a key and splits nodes as needed. Duplicates are allowed. |
| `void Print() const` | Prints the tree level by level, or `The B-Tree is Empty`. |
| `~BTree()` | Frees all nodes recursively. |

`T` must be default-constructible and copy-assignable, support `<` and `>`, and be printable with `operator<<`.

## 🧪 Verification

The tree was checked with a separate test harness (not part of this repository), compiled with `-fsanitize=address,undefined`. After the inserts, it walks the whole tree and checks every B-Tree invariant:

- the keys in each node are sorted
- the separator keys bound each subtree
- every non-root node holds between ⌈*m*/2⌉ − 1 and *m* − 1 keys
- an inner node with *k* keys has exactly *k* + 1 children
- all leaves are on the same level
- the in-order key sequence equals a `std::multiset` filled with the same values

| Orders | Input orders | Keys per run | Checked | Result |
|---|---|--:|---|:-:|
| 3, 4, 5, 6, 7, 10 | ascending, descending, random distinct, random with duplicates | 5,000 | after every insert | ✅ all pass |
| 3, 5, 64 | the same four | 100,000 | every 997 inserts and at the end | ✅ all pass |
| 4, `std::string` keys | 3,000 random words | 3,000 | after every insert | ✅ all pass |

Shape of the tree after 100,000 inserts:

| Order | Height, ascending keys | Height, random keys | Height bound | Keys per node, random | Node fill, random |
|:-:|:-:|:-:|:-:|:-:|:-:|
| 3 | 16 | 14 | 16.61 | 1.34 of 2 | 67% |
| 5 | 10 | 9 | 10.85 | 2.71 of 4 | 68% |
| 64 | 4 | 3 | 4.12 | 43.48 of 63 | 69% |

With random input, the nodes end up about 69% full, which matches the well-known ln 2 ≈ 69% average for B-Trees. Sorted input splits nodes in half and leaves them about half full (order 64: 32.0 keys per node).

### Performance

1,000,000 random 32-bit `int` keys, `g++ 13.3 -O2`, one thread on an Intel Xeon @ 2.10 GHz. Each time is the median of 3 runs.

| Container | Height | Insert time |
|---|:-:|--:|
| `BTree<int, 3>` | 16 | 1,814 ms |
| `BTree<int, 5>` | 11 | 1,075 ms |
| `BTree<int, 16>` | 6 | 637 ms |
| **`BTree<int, 64>`** | **4** | **418 ms** |
| `BTree<int, 256>` | 3 | 976 ms |
| `std::multiset<int>` (red-black tree) | — | 721 ms |

Up to order 64, wider nodes mean fewer levels to descend, and each node keeps its keys in one contiguous array, which is cache-friendly. Orders 16 and 64 insert faster than `std::multiset`. At order 256, the linear scan and the O(*m*) shifts inside each node start to cost more than the saved levels.

## 🛠️ Tech Stack

| Area | Technologies |
|---|---|
| **Language** | C++11 (class templates with a non-type template parameter) |
| **Data structure** | B-Tree of order m (up to m children and m − 1 keys per node) |
| **Techniques** | Recursive insertion, Median split with upward propagation, Root split (height growth), Level-order printing, Recursive destructor |
| **Tools** | g++, CLion |

## 📁 Project Structure

```text
B-Tree
├── B-Tree.cpp     # Node<T, Order>, BTree<T, Order> and the demo main()
└── LICENSE.md
```

## 🚀 Getting Started

**Prerequisites:** any C++11 compiler (tested with g++ 13.3).

```bash
git clone https://github.com/KhaledAshrafH/B-Tree.git
cd B-Tree
g++ -std=c++11 -O2 B-Tree.cpp -o btree
./btree
```

To use the tree in your own code, replace `main()` with your own inserts, for example `BTree<std::string, 4> words; words.Insert("tree");`.

## 📚 References

- [B-tree on Wikipedia](https://en.wikipedia.org/wiki/B-tree)
- [B-Tree visualization (USFCA)](https://www.cs.usfca.edu/~galles/visualization/BTree.html)

## 📄 License

Distributed under the **MIT License**. See [`LICENSE.md`](LICENSE.md) for details.

---

<div align="center">
  <sub>Built by <a href="https://github.com/KhaledAshrafH">Khaled Ashraf</a> &nbsp;·&nbsp; <a href="https://khaledashraf.vercel.app/en">Portfolio</a> &nbsp;·&nbsp; <a href="https://linkedin.com/in/5aleda4rf">LinkedIn</a></sub>
  <br />
  <sub>If you find this project useful, consider giving it a ⭐</sub>
</div>
