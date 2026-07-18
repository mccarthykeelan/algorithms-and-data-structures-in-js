# Algorithms and Data Structures in JavaScript

![JavaScript](https://img.shields.io/badge/JavaScript-ES6%2B-yellow)
![Node.js](https://img.shields.io/badge/Node.js-Runtime-green)
![License](https://img.shields.io/badge/License-Educational-blue)

A collection of **data structures, algorithms, and computer science fundamentals implemented in JavaScript**.

This repository documents my learning journey while studying software development, focusing on writing clean implementations, understanding performance trade-offs, and improving problem-solving skills.

The goal of this project is to build a strong foundation in:

- Data Structures
- Algorithms
- Big O Complexity Analysis
- Problem Solving
- JavaScript Internals
- Software Engineering Fundamentals

---

# 📚 Table of Contents

- [Project Structure](#-project-structure)
- [Data Structures](#-data-structures)
- [Algorithms](#-algorithms)
- [Complexity Analysis](#-complexity-analysis)
- [Installation](#-installation)
- [Running Examples](#-running-examples)
- [Learning Goals](#-learning-goals)
- [Technologies](#-technologies-used)
- [Future Improvements](#-future-improvements)
- [Author](#-author)

---

# 📁 Project Structure

```
algorithms-and-data-structures-in-js/

│
├── algorithms/
│   │
│   ├── searching/
│   │   ├── linearSearch.js
│   │   └── binarySearch.js
│   │
│   ├── sorting/
│   │   ├── bubbleSort.js
│   │   ├── selectionSort.js
│   │   ├── insertionSort.js
│   │   ├── mergeSort.js
│   │   └── quickSort.js
│   │
│   ├── recursion/
│   │
│   └── dynamicProgramming/
│
│
├── data-structures/
│   │
│   ├── arrays/
│   │
│   ├── linked-lists/
│   │
│   ├── stacks/
│   │
│   ├── queues/
│   │
│   ├── hash-tables/
│   │
│   ├── trees/
│   │
│   └── graphs/
│
│
├── notes/
│
└── README.md
```

---

# 🧱 Data Structures

## Arrays

Arrays store collections of values in a sequential structure.

Topics covered:

- Accessing elements
- Searching
- Insertion
- Deletion
- Traversal
- Time complexity analysis

Example:

```javascript
const numbers = [1, 2, 3, 4, 5];

console.log(numbers[0]);
```

---

# Linked Lists

A linked list stores elements as individual nodes connected through references.

Implemented concepts:

- Nodes
- Head and tail pointers
- Traversal
- Insertions
- Deletions
- Searching

Structure:

```
Head
 |
 v
[10] -> [20] -> [30] -> null
```

---

# Stack

A Stack follows:

```
Last In First Out (LIFO)
```

Examples:

- Browser history
- Undo/redo functionality
- Function call stack

Operations:

```javascript
push();
pop();
peek();
```

Example:

```
Top
 |
[30]
[20]
[10]
```

---

# Queue

A Queue follows:

```
First In First Out (FIFO)
```

Examples:

- Task scheduling
- Message processing
- Print queues

Operations:

```javascript
enqueue();
dequeue();
front();
```

Example:

```
Front              Rear

[10] -> [20] -> [30]
```

---

# Hash Tables

Hash tables store data using key-value pairs.

Used heavily in JavaScript:

```javascript
const user = {
  name: "Keelan",

  age: 26,
};
```

Topics:

- Hash functions
- Key lookup
- Collision handling
- Performance optimisation

Average lookup:

```
O(1)
```

---

# Trees

Trees represent hierarchical relationships.

Implemented concepts:

- Binary Trees
- Binary Search Trees
- Tree traversal

Example:

```
          10

       /      \

      5        15

    /   \

   2     7
```

Traversal methods:

- Depth First Search
- Breadth First Search

---

# Graphs

Graphs represent relationships between connected data.

Examples:

- Social networks
- Maps
- Computer networks

Concepts:

- Vertices
- Edges
- Directed graphs
- Undirected graphs

Example:

```
A ----- B

|       |

C ----- D
```

---

# ⚡ Algorithms

## Searching Algorithms

---

## Linear Search

Checks every element until the target is found.

Example:

```javascript
function linearSearch(array, target) {
  for (let i = 0; i < array.length; i++) {
    if (array[i] === target) {
      return i;
    }
  }

  return -1;
}
```

Complexity:

```
Time: O(n)

Space: O(1)
```

---

## Binary Search

Efficient searching algorithm for sorted arrays.

Process:

1. Find middle element.
2. Compare target.
3. Eliminate half the search space.
4. Repeat.

Complexity:

```
Time: O(log n)

Space: O(1)
```

---

# Sorting Algorithms

## Bubble Sort

Repeatedly compares adjacent values.

Complexity:

```
Worst Case: O(n²)
```

---

## Selection Sort

Finds the smallest value and places it correctly.

Complexity:

```
O(n²)
```

---

## Insertion Sort

Builds the final sorted array one item at a time.

Complexity:

```
O(n²)
```

---

## Merge Sort

Uses divide and conquer.

Process:

```
Split

↓

Sort

↓

Merge
```

Complexity:

```
O(n log n)
```

---

## Quick Sort

Uses a pivot to divide data.

Average complexity:

```
O(n log n)
```

---

# 📊 Big O Complexity

Big O describes how an algorithm scales as input size increases.

| Complexity | Description   |
| ---------- | ------------- |
| O(1)       | Constant time |
| O(log n)   | Logarithmic   |
| O(n)       | Linear        |
| O(n log n) | Efficient     |
| O(n²)      | Quadratic     |
| O(2ⁿ)      | Exponential   |

---

# 🚀 Installation

Clone the repository:

```bash
git clone git@github.com:mccarthykeelan/algorithms-and-data-structures-in-js.git
```

Navigate into the project:

```bash
cd algorithms-and-data-structures-in-js
```

No external dependencies are required.

---

# ▶️ Running Examples

Run any JavaScript file using Node.js:

```bash
node filename.js
```

Example:

```bash
node algorithms/searching/binarySearch.js
```

---

# 🎯 Learning Goals

This repository is being developed to improve understanding of:

✅ Core computer science concepts  
✅ Algorithm efficiency  
✅ Data structure implementation  
✅ JavaScript fundamentals  
✅ Problem solving techniques  
✅ Technical interview preparation

---

# 🛠️ Technologies Used

- JavaScript ES6+
- Node.js
- Git
- GitHub

---

# 📈 Future Improvements

Planned additions:

- More advanced sorting algorithms
- Graph traversal algorithms
- Dynamic programming solutions
- Automated testing with Jest
- TypeScript versions
- Performance benchmarking
- More LeetCode-style problems

---

# 👨‍💻 Author

## Keelan McCarthy

Software Development student focusing on:

- JavaScript
- Node.js
- Backend Development
- Software Design Patterns
- Algorithms and Data Structures

---

# 📄 License

This repository is created for educational purposes and personal development.
