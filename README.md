# DSA Questions with Answers

A curated collection of **Data Structures and Algorithms (DSA) interview questions**
with clear, concise answers.  
These questions focus on **core concepts** that apply across all programming languages
and are useful for interview preparation and revision.

---

## 1. Topic: Time Complexity

**Question:**  
What is the time complexity of finding an element in an unsorted list?

**Answer:**  
O(n). A linear scan is required since there is no structure to guide the search.

---

## 2. Topic: Binary Search Idea

**Question:**  
When can you apply binary search?

**Answer:**  
Only when the data is sorted and random access or ordered traversal is possible.

---

## 3. Topic: Hashing Logic

**Question:**  
Why are hash tables considered O(1) on average?

**Answer:**  
Good hash distribution keeps buckets short, making lookups constant time.
In the worst case, it can degrade to O(n).

---

## 4. Topic: Two Pointer Concept

**Question:**  
When should you use the two-pointer technique?

**Answer:**  
When the data is sorted or when solving problems involving pairs, windows,
or opposite-direction scans.

---

## 5. Topic: Linked List Basics

**Question:**  
Why is accessing the middle of a linked list slow?

**Answer:**  
Linked lists require sequential traversal with no direct indexing,
so accessing the middle takes O(n) time.

---

## 6. Topic: Recursion Insight

**Question:**  
When is recursion preferred over iteration?

**Answer:**  
When the problem has natural substructure like divide-and-conquer,
tree traversal, or backtracking.

---

## 7. Topic: Stack Behavior

**Question:**  
Why is a stack useful in expression evaluation?

**Answer:**  
It helps manage operators and parentheses using last-in-first-out order.

---

## 8. Topic: Queue Behavior

**Question:**  
Where do queues give natural advantage?

**Answer:**  
When tasks must be processed in arrival order (FIFO),
such as scheduling and buffering.

---

## 9. Topic: Tree Traversal

**Question:**  
Why do trees require traversal algorithms?

**Answer:**  
Tree nodes aren’t stored linearly; traversals define the visiting order
such as DFS or BFS.

---

## 10. Topic: Graph Complexity

**Question:**  
Why is graph traversal expensive on dense graphs?

**Answer:**  
Dense graphs have many edges, so BFS/DFS takes O(V + E).

---

## 11. Topic: Sliding Window Logic

**Question:**  
When do you use sliding window?

**Answer:**  
When the answer depends on a continuous range or subarray
that moves across data.

---

## 12. Topic: Greedy Strategy

**Question:**  
When does a greedy method work?

**Answer:**  
When local optimal choices provably lead to a global optimum.

---

## 13. Topic: Sorting Insight

**Question:**  
Why is comparison-based sorting never faster than O(n log n)?

**Answer:**  
Decision tree analysis proves that distinguishing permutations
requires at least log(n!) comparisons.

---

## 14. Topic: Stability Concept

**Question:**  
What makes a sorting algorithm stable?

**Answer:**  
Equal elements preserve their relative order after sorting.

---

## 15. Topic: In-Place Algorithms

**Question:**  
What defines an in-place algorithm?

**Answer:**  
It uses constant extra space, typically O(1), excluding input storage.

---

## 16. Topic: Space Complexity

**Question:**  
Why is recursion costly in space?

**Answer:**  
Each recursive call adds a frame to the call stack,
increasing memory usage.

---

## 17. Topic: Dynamic Programming

**Question:**  
What problem pattern requires dynamic programming?

**Answer:**  
Problems with optimal substructure and overlapping subproblems.

---

## 18. Topic: Memoization Meaning

**Question:**  
What does memoization actually do?

**Answer:**  
It stores results of subproblems to avoid recomputation.

---

## 19. Topic: Binary Tree Height

**Question:**  
Why is tree height important?

**Answer:**  
It determines worst-case search time and balancing requirements.

---

## 20. Topic: Balanced Trees

**Question:**  
Why do balanced trees stay O(log n)?

**Answer:**  
Balancing rules restrict height growth through rotations or restructuring.

---

## 21. Topic: BFS vs DFS

**Question:**  
When is BFS preferred over DFS?

**Answer:**  
When finding the shortest path in unweighted graphs.

---

## 22. Topic: Cycle Detection

**Question:**  
How do you detect a cycle in a linked list?

**Answer:**  
Use the fast and slow pointer technique.

---

## 23. Topic: Backtracking Logic

**Question:**  
When should you use backtracking?

**Answer:**  
When exploring all possibilities with pruning,
such as combinations or constraint satisfaction.

---

## 24. Topic: Prefix Sum Idea

**Question:**  
Why do problems use prefix sums?

**Answer:**  
They convert repeated range calculations into O(1) lookups.

---

## 25. Topic: Kadane’s Concept

**Question:**  
What type of problem does Kadane’s algorithm solve?

**Answer:**  
Maximum subarray sum using dynamic local decisions.

---

## 26. Topic: Binary Search Variants

**Question:**  
Why is binary search on answer used?

**Answer:**  
When the solution space is numeric and monotonic.

---

## 27. Topic: Union Find

**Question:**  
What does a disjoint set help solve?

**Answer:**  
Connectivity, components, and cycle detection in graphs.

---

## 28. Topic: Heap Behavior

**Question:**  
Why are heaps great for priority tasks?

**Answer:**  
They provide O(log n) insertion and removal of the highest priority element.

---

## 29. Topic: Frequency Counting

**Question:**  
When is frequency-based logic useful?

**Answer:**  
When solving problems involving duplicates, counts, or comparisons.

---

## 30. Topic: Window Size Logic

**Question:**  
When does a fixed-window technique fail?

**Answer:**  
When window size is dynamic or depends on conditions.

---

## 31. Topic: O(1) Deletion

**Question:**  
Why can’t arrays delete in O(1)?

**Answer:**  
Elements must be shifted after deletion; linked lists avoid this.

---

## 32. Topic: Searching Unsorted

**Question:**  
How do you find min or max in unsorted data?

**Answer:**  
Single linear scan from left to right in O(n).

---

## 33. Topic: Binary Tree Types

**Question:**  
Why are complete trees efficient for heaps?

**Answer:**  
They ensure minimal height and allow efficient array representation.

---

## 34. Topic: Monotonic Stack

**Question:**  
When should you use a monotonic stack?

**Answer:**  
When finding nearest smaller or larger elements efficiently.

---

## 35. Topic: Topological Order

**Question:**  
When is topological sorting required?

**Answer:**  
When ordering tasks with dependencies in a DAG.

---

## 36. Topic: Divide and Conquer

**Question:**  
What makes divide and conquer powerful?

**Answer:**  
It breaks problems into smaller identical subproblems.

---

## 37. Topic: Bit Manipulation

**Question:**  
Why use bit operations?

**Answer:**  
For memory efficiency and constant-time arithmetic tricks.

---

## 38. Topic: Recursion Depth

**Question:**  
Why can deep recursion fail?

**Answer:**  
Excessive call depth can cause stack overflow.

---

## 39. Topic: Tree Diameter

**Question:**  
What is the diameter of a tree?

**Answer:**  
The longest path between any two nodes.

---

## 40. Topic: Graph Components

**Question:**  
How do you count components in a graph?

**Answer:**  
Run DFS or BFS from unvisited nodes and count groups.

---

## 41. Topic: Palindrome Logic

**Question:**  
How do you check if a string is a palindrome efficiently?

**Answer:**  
Use two pointers scanning from both ends in O(n).

---

## 42. Topic: Anagram Check

**Question:**  
How do you check if two strings are anagrams?

**Answer:**  
Compare character frequencies.

---

## 43. Topic: Fast Exponentiation

**Question:**  
Why is binary exponentiation faster?

**Answer:**  
It reduces multiplications by repeatedly halving the exponent.

---

## 44. Topic: Search in Rotated Data

**Question:**  
How do you search in rotated sorted arrays?

**Answer:**  
Use modified binary search with pivot detection.

---

## 45. Topic: LRU Logic

**Question:**  
What does an LRU cache optimize?

**Answer:**  
It keeps recently used items and evicts the least recently used ones.

---

## 46. Topic: Meeting Rooms Idea

**Question:**  
How do you determine overlapping intervals?

**Answer:**  
Sort by start time and track active intervals.

---

## 47. Topic: Tree Depth Order

**Question:**  
What does level-order traversal represent?

**Answer:**  
Breadth-first traversal of a tree.

---

## 48. Topic: Merge Intervals

**Question:**  
How do you merge overlapping intervals?

**Answer:**  
Sort intervals and merge those that overlap.

---

## 49. Topic: Subsequence Logic

**Question:**  
How do you check if one sequence is a subsequence of another?

**Answer:**  
Use a two-pointer linear scan.

---

## 50. Topic: Peak Finding

**Question:**  
How do you find a peak efficiently?

**Answer:**  
Binary search comparing middle elements with neighbors in O(log n).

---
