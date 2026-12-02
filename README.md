# DAA Practicals (1–12)

Design and Analysis of Algorithms lab records: 12 Jupyter notebooks, each implementing the algorithms from scratch in Python, with measured runtimes, time/space complexity analysis, comparison charts, and saved outputs so every notebook renders directly on GitHub.

## Contents

| #  | Notebook | Topic | Technique | Complexity |
|----|----------|-------|-----------|------------|
| 1  | [Practical-1.ipynb](Practical-1.ipynb)  | Bubble, Selection, Insertion, Merge, Quick Sort | Divide & conquer / comparison sorts | O(n²) to O(n log n) |
| 2  | [Practical-2.ipynb](Practical-2.ipynb)  | Linear Search vs Binary Search | Searching | O(n) vs O(log n) |
| 3  | [Practical-3.ipynb](Practical-3.ipynb)  | Heap Sort (Max-Heap) | Heap data structure | O(n log n) time, O(1) space |
| 4  | [Practical-4.ipynb](Practical-4.ipynb)  | Factorial: Iterative vs Recursive | Iteration vs recursion | O(n) time |
| 5  | [Practical-5.ipynb](Practical-5.ipynb)  | 0/1 Knapsack Problem | Dynamic programming | O(n·W) |
| 6  | [Practical-6.ipynb](Practical-6.ipynb)  | Matrix Chain Multiplication | Dynamic programming | O(n³) |
| 7  | [Practical-7.ipynb](Practical-7.ipynb)  | Coin Change (Making Change) | Dynamic programming | O(amount · coins) |
| 8  | [Practical-8.ipynb](Practical-8.ipynb)  | Graph Traversal: DFS and BFS | Graph search | O(V + E) |
| 9  | [Practical-9.ipynb](Practical-9.ipynb)  | Prim's Algorithm (MST) | Greedy | O(E log V) |
| 10 | [Practical-10.ipynb](Practical-10.ipynb) | Kruskal's Algorithm (MST) | Greedy + Union-Find | O(E log E) |
| 11 | [Practical-11.ipynb](Practical-11.ipynb) | Floyd-Warshall (All-Pairs Shortest Paths) | Dynamic programming | O(V³) |
| 12 | [Practical-12.ipynb](Practical-12.ipynb) | Travelling Salesman Problem | Brute force, DP, heuristics | O(n!) / O(n²·2ⁿ) / O(n²) |

## Structure of each notebook

- From-scratch Python implementation of each algorithm
- Interactive input helpers (call the helper with no arguments to type your own data; demo cells pass sample values so the notebook runs end-to-end untouched)
- Runtime measurement with the `time` module
- Best / average / worst-case time complexity and space complexity
- A runtime comparison chart and summary table

## Getting started

```bash
pip install jupyter matplotlib networkx numpy
```

- Notebooks 1–7 and 12 need only `matplotlib`
- Notebooks 8–10 need `matplotlib` and `networkx`
- Notebook 11 additionally uses `numpy`

Open any notebook in Jupyter Notebook, JupyterLab, or Google Colab and run the cells top to bottom.
