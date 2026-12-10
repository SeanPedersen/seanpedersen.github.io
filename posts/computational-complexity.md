# Computational Complexity

Computational complexity is the study of how much computational resources an algorithm requires as its input grows.

The two primary resources we measure are:

- **Time complexity:** How the number of computational operations grows with input size.
- **Space complexity:** How the storage requirements grow with input size.

Rather than measuring execution time in seconds, we use asymptotic notation (Big O) to describe how an algorithm scales.

## Time Complexity

Big O notation describes the upper bound of an algorithm's growth rate.

For example, an algorithm with O(n) complexity grows linearly (proportional): doubling the input size approximately doubles the number of operations.

### Common Time Complexities

| Complexity | Name | Algorithm example |
|---|---|---|
| O(1) | Constant | Array index access |
| O(log n) | Logarithmic | Binary search |
| O(n) | Linear | Linear search |
| O(n log n) | Linearithmic | Merge sort, average-case quicksort |
| O(n²) | Polynomial (quadratic) | Insertion sort |
| O(n³) | Polynomial (cubic) | Naive matrix multiplication |
| O(2ⁿ) | Exponential | Brute-force subset enumeration |
| O(n!) | Factorial | Brute-force travelling salesperson |

## Big O vs. Real-World Execution Speed

Big O notation describes how an algorithm's computational cost grows as the input size increases. However, it does not describe the actual execution time on a particular machine. Two algorithms with different Big O complexities can have very different performance characteristics in practice.

### Constant Factors Matter

Consider two algorithms:
- Algorithm A: O(n²), requiring approximately 2n² operations.
- Algorithm B: O(n log n), requiring approximately 500n log₂(n) operations.

Although Algorithm B has better asymptotic complexity, Algorithm A may be significantly faster for small inputs because its individual operations are cheaper and it has a smaller constant factor.

For example:

| Input size (n) | Algorithm A (2n²) | Algorithm B (500n log₂ n) |
|---:|---:|---:|
| 10 | 200 | 16,610 |
| 100 | 20,000 | 332,193 |
| 1,000 | 2,000,000 | 4,982,892 |
| 10,000 | 200,000,000 | 66,438,562 |

In this example, the O(n²) algorithm is faster for smaller inputs, but eventually the O(n log n) algorithm overtakes it.

This crossover point is important when choosing algorithms for real applications.

### Hardware and Implementation Matter

Actual execution time depends on more than the number of abstract operations.

Some important factors include:

- **CPU instructions:** Integer arithmetic, floating-point operations, and division have different costs.
- **Cache locality:** Sequential memory access is often much faster than random memory access.
- **Memory allocation:** Dynamic allocation and garbage collection introduce overhead.
- **Branch prediction:** Conditional statements can cause CPU pipeline stalls when predictions are incorrect.
- **Parallelism:** Some algorithms can distribute work across multiple CPU cores or GPUs more effectively.
- **Compiler optimizations:** Different implementations of the same algorithm can produce substantially different machine code.

For example, an O(n²) algorithm operating on a contiguous array can sometimes outperform an O(n log n) algorithm that repeatedly allocates memory and accesses scattered data. Check out this post for more [optimization tips](/posts/optimizing-algorithms).

### Practical Algorithm Selection

| Perspective | What matters |
|---|---|
| Theoretical complexity | Asymptotic growth rate |
| Practical performance | Actual execution time |
| Hardware efficiency | CPU, memory, cache and parallelism |
| Implementation quality | Data structures, compiler and optimizations |

Big O is most useful for understanding how algorithms behave as input sizes grow. Benchmarking is necessary to determine which implementation is actually faster on a particular system.

**The best algorithm is not always the one with the best Big O complexity. It is the one that performs best under the constraints of the actual problem.**

## Complexity Classes

The Big O table gives us running-time bounds for individual algorithms. Complexity classes use those bounds to group problems by what algorithms can do. For example, a yes-or-no problem belongs to P if some algorithm can answer it in polynomial time in the worst case. A linear, quadratic, or cubic time bound in the input size is enough to put a problem in P.

### Important Complexity Classes

| Class | Description | Example |
|---|---|---|
| P | Decision problems solvable in polynomial time | Does a path exist between two vertices? |
| NP | Decision problems whose yes answers have certificates that can be checked in polynomial time | Does the graph have a Hamiltonian cycle? |
| NP-complete | Problems in NP to which every NP problem can be reduced in polynomial time | SAT, 3-SAT |
| NP-hard | Problems at least as hard as every problem in NP | Optimization version of TSP |
| PSPACE | Problems solvable using polynomial space | Generalized geography |

## P vs NP

**If we can check a proposed yes answer in polynomial time, can we always decide the original question in polynomial time?**

Consider the Hamiltonian cycle decision problem. Does a graph have a cycle that visits every vertex exactly once and returns to its starting point? Suppose the graph has n vertices and is stored as an adjacency matrix, so checking whether two vertices share an edge takes constant time.

| Task | Algorithm | Worst-case time |
|---|---|---|
| Check a proposed cycle | Scan the list of vertices, mark each vertex as you visit it to catch repeats, and check each edge, including the edge back to the start | O(n) |
| Decide by brute force whether a cycle exists | Try vertex orderings and run the same check on each until one passes or the orderings run out | O(n · n!) |

The input matrix has n² entries, so checking the cycle in O(n) operations is polynomial in the input size. A valid ordering is a certificate for a yes answer, which puts Hamiltonian cycle in NP. The brute-force solver has a factorial time bound, like the travelling salesperson example in the Big O table. That bound describes one algorithm. Showing that Hamiltonian cycle belongs to P would require a polynomial-time algorithm that always answers yes or no correctly.

Every problem in P is also in NP (P ⊆ NP). If you already have a polynomial-time solver, you can check a yes claim by running the solver on the original input. The open question is whether the reverse inclusion holds.

- **P = NP** if every problem in NP has a polynomial-time solver.
- **P ≠ NP** if at least one problem in NP has no polynomial-time solver.

Hamiltonian cycle is NP-complete, so a polynomial-time solver for it would imply P = NP. As with the earlier performance examples, polynomial time is a statement about how the work grows. A polynomial-time algorithm can still be impractical on real inputs.

## Why Does P vs NP Matter?

A proof that P = NP could have enormous implications for optimization, automated reasoning, scheduling, and cryptography.

On the other hand, proving P ≠ NP would establish that some problems are fundamentally harder to solve than to verify.

The P vs NP problem is one of the seven Millennium Prize Problems, with a million-dollar prize for a correct solution.

## Conclusion

Computational complexity gives us a mathematical framework for understanding the scalability and limitations of algorithms.

Big O bounds tell us how an algorithm scales. Complexity classes use those bounds to ask which problems have polynomial-time solvers and which have polynomial-time verifiers.

At the heart of this field remains one of its most fascinating questions:

**Is finding a solution fundamentally harder than verifying one?**

#coding #math
