# CSALGCM Supplementary Notes (not from class slides)

## 1. About these notes
These notes were written by Claude from standard textbook material (mainly Cormen et al., Introduction to Algorithms, the main reference in the syllabus) to cover syllabus topics that have no class slides yet.
They are NOT from your instructors. Your instructors' slides and lectures take priority wherever they differ.
Topics covered: summations, recurrences and the recursion tree method, the Master Theorem, divide and conquer, dynamic programming, greedy algorithms, the classes P, NP and EXP, NP-hardness, and coping with hardness.

## 2. Summations
Summations appear when we count the work done by loops, especially nested loops.
Arithmetic series: 1 + 2 + ... + n = n(n + 1)/2, which is Θ(n^2).
Sum of squares: 1^2 + 2^2 + ... + n^2 = n(n + 1)(2n + 1)/6, which is Θ(n^3).
Geometric series: 1 + x + x^2 + ... + x^n = (x^(n+1) - 1)/(x - 1) for x ≠ 1.
When |x| < 1, the infinite geometric series 1 + x + x^2 + ... converges to 1/(1 - x), so it is Θ(1).
Harmonic series: 1 + 1/2 + 1/3 + ... + 1/n = ln n + O(1), which is Θ(log n).
A nested loop where the inner loop runs i times for i = 1 to n - 1 performs 1 + 2 + ... + (n - 1) = n(n - 1)/2 iterations, which is Θ(n^2).
A loop whose counter doubles each iteration (i = 1, 2, 4, 8, ... up to n) runs about log2 n times.

## 3. Recurrences and the recursion tree method
A recurrence describes the running time of a recursive algorithm in terms of its running time on smaller inputs.
Example: merge sort satisfies T(n) = 2T(n/2) + Θ(n), and binary search satisfies T(n) = T(n/2) + Θ(1).
The iteration method (also called repeated substitution) expands the recurrence again and again until it reaches the base case, then sums the terms.
For example, T(n) = T(n - 1) + c expands to T(n) = T(0) + cn, so T(n) = Θ(n).
In the recursion tree method, each node represents the cost of a single subproblem, the costs in each level of the tree are summed, and then the per-level costs are added up to get the total.
For T(n) = 2T(n/2) + cn, every level of the recursion tree costs cn and there are log2 n + 1 levels, so T(n) = Θ(n log n).
For T(n) = T(n - 1) + n, the costs are n + (n - 1) + ... + 1, an arithmetic series, so T(n) = Θ(n^2).

## 4. The Master Theorem
The Master Theorem solves recurrences of the form T(n) = aT(n/b) + f(n), where a ≥ 1 and b > 1 are constants.
Here a is the number of subproblems, n/b is the size of each subproblem, and f(n) is the cost of dividing and combining.
The method compares f(n) with n^(log_b a).
Case 1: If f(n) = O(n^(log_b a - ε)) for some constant ε > 0, then T(n) = Θ(n^(log_b a)).
Case 2: If f(n) = Θ(n^(log_b a)), then T(n) = Θ(n^(log_b a) log n).
Case 3: If f(n) = Ω(n^(log_b a + ε)) for some constant ε > 0, and a·f(n/b) ≤ c·f(n) for some constant c < 1 and large n (the regularity condition), then T(n) = Θ(f(n)).
Example: T(n) = 9T(n/3) + n. Here n^(log_3 9) = n^2 and f(n) = n is polynomially smaller, so case 1 gives T(n) = Θ(n^2).
Example: T(n) = 2T(n/2) + n. Here n^(log_2 2) = n = f(n), so case 2 gives T(n) = Θ(n log n).
Example: T(n) = T(n/2) + 1. Here n^(log_2 1) = n^0 = 1 = f(n), so case 2 gives T(n) = Θ(log n).
Example: T(n) = 2T(n/2) + n^2. Here n^(log_2 2) = n and f(n) = n^2 is polynomially larger and regular, so case 3 gives T(n) = Θ(n^2).
The Master Theorem does not apply to every recurrence: for example, it does not cover T(n) = T(n - 1) + n, where the subproblem size is not n/b.

## 5. Divide and conquer
Divide and conquer solves a problem in three steps: divide the problem into smaller subproblems of the same type, conquer the subproblems by solving them recursively, and combine their solutions into a solution for the original problem.
When a subproblem is small enough (the base case), it is solved directly.
Requirements: the problem must break into smaller instances of the same problem, the subproblems should be independent of each other, and their solutions must be combinable efficiently.
Limitations: when subproblems overlap, plain divide and conquer solves the same subproblem many times. The naive recursive Fibonacci algorithm takes exponential time for this reason, and dynamic programming is the better fit.
Recursion also costs function-call overhead and stack space, and very unbalanced splits can destroy the efficiency gain.
The running time of a divide-and-conquer algorithm is usually described by a recurrence, which can then be solved with the recursion tree method or the Master Theorem.

## 6. Binary search and the bisection method
Binary search finds a target in a sorted array. It compares the target with the middle element and discards the half that cannot contain it.
Binary search requires the array to be sorted and to allow constant-time access to any index.
Its recurrence is T(n) = T(n/2) + Θ(1), so binary search runs in Θ(log n) time in the worst case.
The bisection method applies the same halving idea to find a root of a continuous function f on an interval [a, b] where f(a) and f(b) have opposite signs.
At each step it evaluates f at the midpoint m = (a + b)/2 and keeps the half-interval whose endpoints still have opposite signs, because that half must still contain a root.
Each iteration halves the interval, so after k iterations the interval has width (b - a)/2^k.

## 7. Merge sort and quick sort
Merge sort divides the array into two halves, recursively sorts each half, and then merges the two sorted halves in Θ(n) time.
Merge sort satisfies T(n) = 2T(n/2) + Θ(n), so it runs in Θ(n log n) time in the best, average and worst cases.
Merge sort needs Θ(n) extra memory for merging, and it is stable.
In merge sort the real work happens in the combine (merge) step, while in quick sort the real work happens in the divide (partition) step.
Quick sort picks a pivot and partitions the array so that elements less than or equal to the pivot come before it and larger elements come after it, then recursively sorts the two parts. No combine step is needed.
Quick sort runs in Θ(n log n) time on average but Θ(n^2) in the worst case, which happens when every partition is maximally unbalanced, for example when the last element is always the pivot and the array is already sorted.
Quick sort sorts in place, and choosing the pivot at random makes the worst case very unlikely.

## 8. Dynamic programming
Dynamic programming (DP) applies to problems with optimal substructure (an optimal solution contains optimal solutions to its subproblems) and overlapping subproblems (the same subproblems are needed again and again).
DP solves each distinct subproblem only once and stores its answer in a table, either top-down with memoization or bottom-up with tabulation.
A DP problem can be modeled as a directed acyclic graph (DAG): each subproblem is a node, and an edge from u to v means subproblem v depends on subproblem u.
The subproblems are then solved in topological order of the DAG, so every subproblem is ready before it is needed.
Many DP problems are shortest-path, longest-path or path-counting problems on this DAG.
Requirements: optimal substructure, overlapping subproblems, and a number of distinct subproblems small enough to store.
Limitations: the table may need a lot of memory, and DP cannot be used when the subproblem graph has cycles.
Some DP algorithms are pseudo-polynomial: their running time depends on the numeric value of an input (such as a capacity W) rather than on the size of the input in bits.

## 9. 0/1 Knapsack
In the 0/1 knapsack problem, there are n items, item i has weight w_i and value v_i, and the knapsack holds at most weight W. Each item is either taken whole or left behind, and the goal is to maximize the total value.
Let K[i][w] be the best value using only the first i items with capacity w.
Recurrence: K[i][w] = K[i-1][w] if w_i > w; otherwise K[i][w] = max(K[i-1][w], v_i + K[i-1][w - w_i]).
The first choice skips item i and the second takes it. The base cases are K[0][w] = 0 for every w.
Filling the table takes O(nW) time, which is pseudo-polynomial because W is a number in the input, not the input size.
Choosing items greedily by highest value per unit weight does not always give the optimal answer for 0/1 knapsack, although it does for the fractional knapsack problem.

## 10. Coin change
Minimum-coins version: given coin denominations and an amount V, find the fewest coins that add up to V.
Let C[v] be the fewest coins for amount v. Then C[0] = 0 and C[v] = 1 + min over coins c ≤ v of C[v - c].
Counting version: count the number of ways to make V, where order does not matter.
To count combinations rather than orderings, loop over the coins in the outer loop and the amounts in the inner loop, adding ways[v - c] to ways[v].
Both versions take O(nV) time for n denominations.
The greedy strategy of always taking the largest coin that fits is optimal for some coin systems, such as 1, 5, 10 and 25, but not for all.
With coins 1, 3 and 4 and amount 6, greedy takes 4 + 1 + 1 (three coins) while the optimum is 3 + 3 (two coins).

## 11. Longest increasing subsequence
The longest increasing subsequence (LIS) problem asks for the longest subsequence of a sequence whose elements are strictly increasing. A subsequence keeps the original order but does not need to be contiguous.
Let L[i] be the length of the longest increasing subsequence that ends at position i.
Recurrence: L[i] = 1 + max{ L[j] : j < i and a[j] < a[i] }, or L[i] = 1 if there is no such j. The answer is the maximum of all L[i].
This takes O(n^2) time. A faster O(n log n) method uses binary search.
As a DAG, there is an edge from position j to position i whenever j < i and a[j] < a[i], and the LIS is the longest path in this DAG.
Example: for the sequence 10, 9, 2, 5, 3, 7, 101, 18, the LIS has length 4, for example 2, 3, 7, 18.

## 12. Greedy algorithms
A greedy algorithm builds a solution step by step, always making the choice that looks best at the moment (a locally optimal choice) and never reconsidering it.
Requirements: the greedy-choice property (some optimal solution starts with the greedy choice) and optimal substructure.
A greedy algorithm's correctness must be proven, usually with an exchange argument showing that any optimal solution can be changed to include the greedy choice without becoming worse.
Limitations: for many problems the greedy choice is not optimal, for example 0/1 knapsack and coin change with arbitrary denominations.
Greedy algorithms are usually simple and fast, often dominated by an O(n log n) sort or by priority queue operations.

## 13. Minimum interval cover
In the minimum interval cover problem, we are given a target segment [L, R] and a set of intervals, and we must choose the fewest intervals whose union covers the whole segment.
Greedy algorithm: sort the intervals by left endpoint and set the covered point to L.
Among the intervals whose left endpoint is at most the covered point, pick the one that reaches farthest to the right, then move the covered point to its right endpoint.
Repeat until the covered point reaches R. If no interval can extend the coverage, the segment cannot be covered.
Sorting dominates the running time, so the algorithm takes O(n log n) time.

## 14. Greedy algorithms with priority queues
Many greedy algorithms use a priority queue to find the current best choice quickly, in O(log n) time per operation.
Huffman coding builds an optimal prefix code: it repeatedly removes the two lowest-frequency nodes from a min-priority queue and inserts a new node whose frequency is their sum.
Huffman coding takes O(n log n) time for n characters, and characters with higher frequencies get shorter codes.
Dijkstra's algorithm for single-source shortest paths repeatedly removes the vertex with the smallest tentative distance from a min-priority queue and relaxes its outgoing edges.
Dijkstra's algorithm requires all edge weights to be non-negative.

## 15. P, NP, EXP and NP-hard
EXP is the class of problems that can be solved in exponential time, O(2^(n^k)) for some constant k.
P ⊆ NP ⊆ EXP: a problem that can be verified in polynomial time can be solved in exponential time by trying every candidate solution.
It is known that P ≠ EXP, so some problems in EXP cannot be solved in polynomial time. Whether P = NP is still open.
A problem is NP-hard if every problem in NP can be reduced to it in polynomial time.
An NP-hard problem does not have to be in NP. For example, it may not be a decision problem at all, like the optimization version of the traveling salesman problem.
NP-complete problems are exactly the problems that are both in NP and NP-hard.

## 16. Coping with hardness
When a problem is NP-hard, we can still attack it with complete search, backtracking, approximation, or by solving special cases.
Complete search (brute force) tries every candidate solution. It is correct but takes exponential time, so it only works when the constraints are small, such as up to about 20 items for subsets (2^20 is about one million) or about 10 items for permutations (10! is about 3.6 million).
Recursive backtracking builds a solution one piece at a time and abandons (prunes) a partial solution as soon as it cannot lead to a valid answer.
Pruning can greatly reduce the number of states explored, but backtracking still takes exponential time in the worst case. N-Queens, Sudoku and subset sum are classic backtracking problems.
An approximation algorithm runs in polynomial time and returns a solution that is guaranteed to be within a factor of the optimum, called the approximation ratio.
Vertex cover has a 2-approximation: pick any remaining edge (u, v), add both u and v to the cover, delete every edge touching u or v, and repeat until no edges remain.
Unlike approximation algorithms, heuristics have no guarantee on how close their answers are to the optimum.
