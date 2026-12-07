---
layout: page
title: Course Modules
nav_order: 3
description: Course schedule and modules for CS 3212.
---

# Course Schedule & Modules
{:.no_toc}

---

## Module 1: Core Foundations, Sorting & Tree Structures

### Introduction, Efficiency & Code Profiling

**Slides:** [Aug 25](../assets/slides/Module1_slides_Zirikly_20260825.pdf) · [Aug 27](../assets/slides/Module1_slides_Zirikly_20260827.pdf)

- Introduction to algorithmic thinking and problem-solving framework
- Formal definitions and intuition behind Big-O, Big-Omega, and Big-Theta notation
- Best-case, worst-case, and average-case complexity analysis

### Divide-and-Conquer & Comparison Sorting

**Slides:** [Sep 1](../assets/slides/Module2_Algorithms_Zirikly_20260901.pdf) · [Sep 3](../assets/slides/Module2_Algorithms_Zirikly_20260903.pdf)

- The divide-and-conquer strategy template
- Internal mechanics and trace of Mergesort and Quicksort
- Solving recurrence relations using the Master Theorem and recursion trees
- The information-theoretic lower bound (Ω(n log n)) for comparison-based sorting

### Heaps, Heapsort & Linear-Time Sorting

**Slides:** [Sep 8](../assets/slides/Module2_3_Algorithms_Zirikly_20260908.pdf) · [Sep 10](../assets/slides/Algorithms_Zirikly_20260910.pdf) · [Sep 15](../assets/slides/Week4_Zirikly_20260915_Website.pdf)

- Representing binary trees efficiently using arrays
- Building and maintaining Max-Heaps and Min-Heaps
- The Heapsort algorithm structure
- Breaking the comparison sorting barrier using Bucketsort

### Ordered Search & Balanced Binary Trees

**Slides:** [Sep 17](../assets/slides/Week4_Zirikly_20260917_Website.pdf) · [Sep 22](../assets/slides/Zirikly_20260922_website.pdf)

- Review of Binary Search Trees (BST) insertion and lookup
- The mechanics of deleting nodes from a BST
- Structural imbalance in trees and its impact on runtime
- Restoring height balance invariants using structural rotations in AVL Trees

### Advanced Search Structures: Multiway & Self-Adjusting Trees

**Slides:** [Sep 29](../assets/slides/Week6_Zirikly_20260929_website.pdf) · [Oct 1](../assets/slides/Zirikly_20261001_website.pdf) · [Oct 6](../assets/slides/Zirikly_20261006_website.pdf)

- Multiway search trees (B-Trees and B+ Trees) used in database disk storage
- Self-adjusting binary search trees (Splay Trees)
- Introduction to amortized analysis (evaluating the average cost of operations over time)

---

## Module 2: Hashing, Strings & Graph Algorithms

### Key Lookup, Hashing & Tries

**Slides:** [Oct 6](../assets/slides/Zirikly_20261006_website.pdf) · [Oct 8](../assets/slides/Zirikly_20261008_website.pdf)

- Direct addressing vs. hashing frameworks
- Designing effective hash functions and handling data collisions
- Digital search trees and Tries for rapid prefix processing

### Pattern Search & String Matching

**Slides:** [Oct 20](../assets/slides/Zirikly_20261020_website.pdf) · [Oct 22](../assets/slides/Zirikly_20261022_website.pdf)

- The string search problem definition
- The Rabin-Karp algorithm using rolling hashes
- The Knuth-Morris-Pratt (KMP) algorithm using prefix functions to skip redundant shifts

### Graph Foundations & Traversals

**Slides:** [Oct 22](../assets/slides/Zirikly_20261022_website.pdf) · [Oct 27](../assets/slides/Zirikly_20261027_website.pdf) · [Oct 29](../assets/slides/Zirikly_20261029_website.pdf)

- Graph representations (Adjacency Matrices vs. Adjacency Lists)
- Breadth-First Search (BFS) for shortest paths in unweighted graphs
- Depth-First Search (DFS) mechanics and edge classifications
- Topological Sorting for ordering tasks with dependencies in Directed Acyclic Graphs (DAGs)

---

## Module 3: Optimization & Sequence Modeling

### Minimum Spanning Trees & Shortest Paths

**Slides:** [Nov 3](../assets/slides/Zirikly_20261103_website.pdf) · Nov 5 (class dismissed after quiz due to fumes) · [Nov 10](../assets/slides/Zirikly_20261110_website.pdf)

- The greedy algorithm design paradigm and greedy choice invariants
- Kruskal's algorithm (utilizing the Union-Find data structure with path compression)
- Prim's algorithm for building minimum spanning trees
- Dijkstra's algorithm for single-source shortest paths on weighted graphs

### Network Flow & Dynamic Programming Foundations

**Slides:** [Nov 12](../assets/slides/Zirikly_20261112_website.pdf) · [Nov 17](../assets/slides/Zirikly_20261117_website.pdf)

- Flow networks, capacities, cuts, and the Edmonds-Karp Max-Flow algorithm
- Introduction to Dynamic Programming (DP) core principles
- Overlapping subproblems and optimal substructure properties
- Memoization (top-down caching) vs. Tabulation (bottom-up table building) via the 0-1 Knapsack problem

### Advanced Dynamic Programming & Sequence Alignment

**Slides:** [Nov 19](../assets/slides/Zirikly_20261119_website.pdf) · [Dec 1](../assets/slides/Zirikly_20261201_website.pdf)

- Measuring similarity between sequences using DP
- Longest Common Subsequence (LCS) tracking
- Edit Distance (Levenshtein Distance) for text correction and sequence matching
- Finding shortest paths between all pairs of nodes using the Floyd-Warshall algorithm

---

## Module 4: Intractability, NP-Completeness & Approximation

### P, NP, Reductions & Approximation Algorithms
**Slides:** [Dec 3](../assets/slides/Zirikly_20261203_website.pdf) · Dec 8 (Study session)
* Understanding computational intractability and exponential blowup in brute-force search (e.g., TSP)
* Defining decision vs. optimization problems and complexity classes **P**, **NP**, **NP-Hard**, and **NP-Complete**
* Proving relative hardness via polynomial-time reductions ($\text{Independent Set} \le_p \text{Vertex Cover}$ and $\text{3-SAT} \le_p \text{Independent Set}$)
* Coping with NP-hard problems using polynomial-time **Approximation Algorithms** with provable guarantees (the 2-approximation for Vertex Cover via maximal matching)

---

## Special Topic — Algorithms in Natural Language Processing & Health Informatics [if time allows]

- Utilizing pattern search and sequence alignment to parse unstructured clinical notes and social media data
- Modeling token sequences and handling missing/noisy data fields
- Decoding optimal hidden states using the Viterbi Algorithm over sequence models
