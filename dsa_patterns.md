# DSA Patterns: Categories, Recognition, and 20 Representative Questions

This file summarizes all major DSA patterns, how to recognize them, and tips/tricks for solving their problems. Each pattern includes 20 representative questions.

---

## 1. Sliding Window
**How to Recognize:**
- Problems involving subarrays/substrings, contiguous elements, or windowed computations.
- Constraints on length, sum, or distinct elements within a window.
**Tips & Tricks:**
- Use two pointers to define window boundaries.
- Expand/shrink window based on constraints.
- Maintain running counts/sums or hashmaps for frequency.

**Representative Questions:**
1. Maximum Sum Subarray of Size K
2. Longest Substring Without Repeating Characters
3. Minimum Size Subarray Sum
4. Longest Substring with K Distinct Characters
5. Fruits into Baskets
6. Permutation in String
7. Smallest Window in String Containing All Characters
8. Longest Repeating Character Replacement
9. Maximum Points You Can Obtain from Cards
10. Subarrays with K Different Integers
11. Count Number of Nice Subarrays
12. Find All Anagrams in a String
13. Maximum Number of Vowels in a Substring
14. Longest Subarray of 1's After Deleting One Element
15. Shortest Subarray with Sum at Least K
16. Longest Subarray with Sum Less Than or Equal to K
17. Subarray Product Less Than K
18. Longest Substring with At Most Two Distinct Characters
19. Longest Substring with At Most K Repeating Characters
20. Maximum Average Subarray

---

## 2. Two Pointers
**How to Recognize:**
- Problems with sorted arrays, finding pairs/triplets, removing duplicates, partitioning.
- In-place operations, scanning from both ends.
**Tips & Tricks:**
- Use left/right pointers to scan from ends.
- Move pointers based on comparison or constraints.
- Useful for in-place modifications and space optimization.

**Representative Questions:**
1. Two Sum II - Input Array Is Sorted
2. Remove Duplicates from Sorted Array
3. Move Zeroes
4. Container With Most Water
5. Trapping Rain Water
6. 3Sum
7. 4Sum
8. Remove Element
9. Reverse String
10. Merge Sorted Array
11. Intersection of Two Arrays
12. Valid Palindrome
13. Squares of a Sorted Array
14. Rotate Array
15. Sort Colors
16. Minimum Size Subarray Sum
17. Find the Duplicate Number
18. Pair with Target Sum
19. Dutch National Flag Problem
20. Subarray Sum Equals K

---

## 3. Fast & Slow Pointers (Tortoise & Hare)
**How to Recognize:**
- Linked list cycles, finding middle, palindrome check, duplicate detection.
- Problems involving cycles or repeated traversal.
**Tips & Tricks:**
- Use two pointers moving at different speeds.
- Detect cycles or find mid-point efficiently.
- Useful for space-efficient cycle detection and linked list manipulation.

**Representative Questions:**
1. Linked List Cycle
2. Linked List Cycle II
3. Happy Number
4. Middle of the Linked List
5. Palindrome Linked List
6. Find Duplicate Number
7. Detect Cycle in Array
8. Circular Array Loop
9. Intersection of Two Linked Lists
10. Remove Nth Node From End of List
11. Reorder List
12. Split Linked List in Parts
13. Odd Even Linked List
14. Rotate List
15. Find the Start of Cycle
16. Find Length of Cycle
17. Find Duplicate in Array
18. Find Intersection Point
19. Find Length of Linked List
20. Check if Linked List is Palindrome

---

## 4. Merge Intervals
**How to Recognize:**
- Problems involving intervals, ranges, or time slots.
- Merging, overlapping, or finding gaps in intervals.
**Tips & Tricks:**
- Sort intervals by start time.
- Merge overlapping intervals by comparing end times.
- Use a result list to store merged intervals.

**Representative Questions:**
1. Merge Intervals
2. Insert Interval
3. Meeting Rooms
4. Meeting Rooms II
5. Minimum Number of Arrows to Burst Balloons
6. Non-overlapping Intervals
7. Employee Free Time
8. Interval List Intersections
9. Conflicting Appointments
10. Summary Ranges
11. Interval Partitioning
12. Maximum Overlapping Intervals
13. Find Common Free Time
14. Merge Overlapping Ranges
15. Find Gaps in Intervals
16. Split Intervals
17. Interval Covering
18. Interval Scheduling
19. Find Overlapping Appointments
20. Merge Time Slots

---

## 5. Cyclic Sort
**How to Recognize:**
- Problems with arrays containing numbers in a range (1 to N), finding missing/duplicate numbers.
- In-place sorting or rearrangement.
**Tips & Tricks:**
- Place each number at its correct index.
- Swap elements until every number is at its correct position.
- Useful for O(n) time and O(1) space solutions.

**Representative Questions:**
1. Find the Missing Number
2. Find All Numbers Disappeared in an Array
3. Find Duplicate Number
4. Find All Duplicates in an Array
5. First Missing Positive
6. Set Mismatch
7. Find Error Numbers
8. Find Smallest Missing Number
9. Find Repeating and Missing Number
10. Find Numbers with Odd Occurrences
11. Find Numbers with Even Occurrences
12. Find Numbers Appearing Once
13. Find Numbers Appearing Twice
14. Find Numbers Appearing Thrice
15. Find Numbers Not Present
16. Find Numbers Present Multiple Times
17. Find Numbers in Range
18. Find Numbers Out of Range
19. Find Numbers in Cyclic Order
20. Find Numbers in Non-Cyclic Order

---

## 6. Tree Traversal
**How to Recognize:**
- Problems involving binary trees, n-ary trees, traversing nodes in specific order.
**Tips & Tricks:**
- Use recursion or stack for DFS (preorder, inorder, postorder).
- Use queue for BFS (level order).

**Representative Questions:**
1. Binary Tree Inorder Traversal
2. Binary Tree Preorder Traversal
3. Binary Tree Postorder Traversal
4. Binary Tree Level Order Traversal
5. Zigzag Level Order Traversal
6. Maximum Depth of Binary Tree
7. Diameter of Binary Tree
8. Symmetric Tree
9. Path Sum
10. Lowest Common Ancestor
11. Serialize and Deserialize Binary Tree
12. Construct Binary Tree from Traversal
13. Flatten Binary Tree to Linked List
14. Invert Binary Tree
15. Count Complete Tree Nodes
16. Balanced Binary Tree
17. Binary Tree Paths
18. Sum Root to Leaf Numbers
19. Find Leaves of Binary Tree
20. Subtree of Another Tree

---

## 7. Binary Search
**How to Recognize:**
- Problems with sorted arrays, search for element, min/max value, search space reduction.
**Tips & Tricks:**
- Use left/right pointers to narrow search space.
- Check mid and adjust bounds.

**Representative Questions:**
1. Binary Search
2. Search in Rotated Sorted Array
3. Find Minimum in Rotated Sorted Array
4. Find Peak Element
5. Search Insert Position
6. Find First and Last Position of Element
7. Find Kth Smallest/Largest Element
8. Find Square Root
9. Find Median of Two Sorted Arrays
10. Find Element in Infinite Sorted Array
11. Find Range in Sorted Array
12. Find Missing Number
13. Find Rotation Count
14. Find Element in Mountain Array
15. Find Element in Bitonic Array
16. Find Closest Number
17. Find Floor/Ceil of Number
18. Find Local Minimum
19. Find Element in 2D Matrix
20. Find Smallest Divisor Given Threshold

---

## 8. Top K Elements
**How to Recognize:**
- Problems asking for k largest/smallest, frequent, closest, etc.
**Tips & Tricks:**
- Use heap (min-heap or max-heap), quickselect, bucket sort.

**Representative Questions:**
1. Kth Largest Element in Array
2. Top K Frequent Elements
3. K Closest Points to Origin
4. Kth Smallest Element in Matrix
5. Kth Largest Number in Stream
6. Top K Frequent Words
7. Kth Smallest/Largest in BST
8. Kth Largest Sum Subarray
9. Kth Largest Number in Linked List
10. Kth Largest Value in Tree
11. Kth Largest/Smallest in Range
12. Kth Largest/Smallest in Rotated Array
13. Kth Largest/Smallest in Unsorted Array
14. Kth Largest/Smallest in Sorted Matrix
15. Kth Largest/Smallest in Heap
16. Kth Largest/Smallest in Stack
17. Kth Largest/Smallest in Queue
18. Kth Largest/Smallest in Set
19. Kth Largest/Smallest in Map
20. Kth Largest/Smallest in Graph

---

## 9. BFS/DFS
**How to Recognize:**
- Problems involving graphs, trees, traversing nodes, connected components, shortest/longest path.
**Tips & Tricks:**
- Use queue for BFS, stack/recursion for DFS.
- Track visited nodes to avoid cycles.

**Representative Questions:**
1. Clone Graph
2. Number of Islands
3. Word Ladder
4. Course Schedule
5. Pacific Atlantic Water Flow
6. Shortest Path in Binary Matrix
7. Rotting Oranges
8. Minimum Genetic Mutation
9. Find Eventual Safe States
10. Keys and Rooms
11. Graph Valid Tree
12. Connected Components in Graph
13. All Paths from Source to Target
14. Find Cycle in Graph
15. Find Bridges in Graph
16. Find Articulation Points
17. Find Strongly Connected Components
18. Find Topological Order
19. Find Eulerian Path/Circuit
20. Find Hamiltonian Path/Circuit

---

## 10. Dynamic Programming
**How to Recognize:**
- Problems with optimal substructure, overlapping subproblems, recursive relations, memoization/tabulation.
**Tips & Tricks:**
- Identify state variables and transitions.
- Use memoization (top-down) or tabulation (bottom-up).
- Optimize space if possible.

**Representative Questions:**
1. Fibonacci Number
2. Climbing Stairs
3. Coin Change
4. Longest Increasing Subsequence
5. Longest Common Subsequence
6. Edit Distance
7. House Robber
8. House Robber II
9. Decode Ways
10. Unique Paths
11. Minimum Path Sum
12. Partition Equal Subset Sum
13. Target Sum
14. Combination Sum IV
15. Palindromic Substrings
16. Longest Palindromic Subsequence
17. Distinct Subsequences
18. Best Time to Buy and Sell Stock
19. Maximum Product Subarray
20. Word Break

---

## 11. Greedy
**How to Recognize:**
- Problems where local optimal choices lead to global optimum, interval scheduling, activity selection, coin change (unlimited coins), etc.
**Tips & Tricks:**
- Sort by key property (end time, value, etc.).
- Make the locally optimal choice at each step.
- Prove correctness (exchange argument, greedy stays ahead).

**Representative Questions:**
1. Jump Game
2. Gas Station
3. Candy Distribution
4. Assign Cookies
5. Non-overlapping Intervals
6. Minimum Number of Arrows to Burst Balloons
7. Partition Labels
8. Reorganize String
9. Task Scheduler
10. Lemonade Change
11. Minimum Cost to Connect Sticks
12. Minimum Platforms
13. Fractional Knapsack
14. Activity Selection
15. Buy and Sell Stock II
16. Minimum Number of Taps to Open to Water a Garden
17. Minimum Number of Refueling Stops
18. Minimum Path Cover in DAG
19. Huffman Encoding
20. Dijkstra's Algorithm (with Greedy Priority Queue)

---

## 12. Bit Manipulation
**How to Recognize:**
- Problems involving bits, XOR, AND, OR, bitmasks, subsets, toggling bits, etc.
**Tips & Tricks:**
- Use bitwise operators for fast computation.
- Use masks to represent states or subsets.
- Useful for subset generation, parity, and optimization.

**Representative Questions:**
1. Single Number
2. Single Number II
3. Counting Bits
4. Reverse Bits
5. Number of 1 Bits
6. Subsets
7. Subsets II
8. Maximum XOR of Two Numbers in an Array
9. Bitwise AND of Numbers Range
10. Power of Two
11. Power of Four
12. Power of Three
13. Find the Duplicate Number
14. Missing Number
15. Sum of Two Integers
16. Bitwise Complement
17. Bitwise ORs of Subarrays
18. Bitwise ANDs of Subarrays
19. Bitwise XORs of Subarrays
20. Gray Code

---

## 13. Backtracking
**How to Recognize:**
- Problems involving permutations, combinations, subsets, partitioning, constraint satisfaction.
**Tips & Tricks:**
- Use recursion to explore all possibilities.
- Prune invalid paths early.
- Useful for combinatorial search and puzzles.

**Representative Questions:**
1. Subsets
2. Permutations
3. Combination Sum
4. Letter Combinations of a Phone Number
5. Word Search
6. N-Queens
7. Sudoku Solver
8. Palindrome Partitioning
9. Restore IP Addresses
10. Generate Parentheses
11. Combination Sum II
12. Combinations
13. Permutations II
14. Word Break II
15. Expression Add Operators
16. All Paths from Source to Target
17. Beautiful Arrangement
18. Increasing Subsequences
19. Factor Combinations
20. Partition to K Equal Sum Subsets

---

## 14. Union Find (Disjoint Set)
**How to Recognize:**
- Problems involving connected components, cycle detection, grouping, network connectivity.
**Tips & Tricks:**
- Use parent array and path compression.
- Union by rank/size for efficiency.
- Useful for Kruskal's MST, network connectivity, and grouping.

**Representative Questions:**
1. Number of Connected Components in an Undirected Graph
2. Graph Valid Tree
3. Redundant Connection
4. Friend Circles
5. Accounts Merge
6. Satisfiability of Equality Equations
7. Most Stones Removed with Same Row or Column
8. Sentence Similarity II
9. Evaluate Division
10. Smallest String With Swaps
11. Regions Cut By Slashes
12. Bricks Falling When Hit
13. Couples Holding Hands
14. Minimize Malware Spread
15. The Earliest Moment When Everyone Become Friends
16. Number of Provinces
17. Longest Consecutive Sequence
18. Number of Islands (Union Find)
19. Surrounded Regions
20. Kruskal's Minimum Spanning Tree

---

## 15. Trie (Prefix Tree)
**How to Recognize:**
- Problems involving prefix search, autocomplete, dictionary matching, word search.
**Tips & Tricks:**
- Use Trie nodes for each character.
- Store end-of-word markers.
- Useful for fast prefix/suffix queries and word games.

**Representative Questions:**
1. Implement Trie (Prefix Tree)
2. Add and Search Word - Data structure design
3. Word Search II
4. Replace Words
5. Design Search Autocomplete System
6. Longest Word in Dictionary
7. Maximum XOR of Two Numbers in an Array
8. Concatenated Words
9. Prefix and Suffix Search
10. Palindrome Pairs
11. Stream of Characters
12. Search Suggestions System
13. Magic Dictionary
14. Word Filter
15. Short Encoding of Words
16. Word Break
17. Word Squares
18. Find All Words in a Board
19. Count Distinct Substrings
20. Find Maximum XOR Pair

---

## 16. Graph Shortest Path (Dijkstra, Bellman-Ford, Floyd-Warshall)
**How to Recognize:**
- Problems asking for shortest/cheapest path in weighted graphs.
**Tips & Tricks:**
- Use Dijkstra for non-negative weights, Bellman-Ford for negative weights, Floyd-Warshall for all-pairs.
- Track distances and update with relaxation.

**Representative Questions:**
1. Dijkstra's Algorithm
2. Bellman-Ford Algorithm
3. Floyd-Warshall Algorithm
4. Shortest Path in Binary Matrix
5. Cheapest Flights Within K Stops
6. Network Delay Time
7. Minimum Cost to Connect All Points
8. Path With Minimum Effort
9. Shortest Path in a Grid with Obstacles Elimination
10. Shortest Path Visiting All Nodes
11. Find the City With the Smallest Number of Neighbors at a Threshold Distance
12. Minimum Cost to Reach Destination in Time
13. Shortest Path to Get All Keys
14. Shortest Path in a Graph with Alternating Colors
15. Shortest Path in a Graph with Negative Weights
16. Shortest Path in a Graph with Positive Weights
17. Shortest Path in a Graph with Zero Weights
18. Shortest Path in a Graph with Multiple Sources
19. Shortest Path in a Graph with Multiple Destinations
20. Shortest Path in a Graph with Cycles

---

## 17. Segment Tree / Binary Indexed Tree (Fenwick Tree)
**How to Recognize:**
- Problems with range queries/updates, interval sums, min/max, frequency counts.
**Tips & Tricks:**
- Use segment tree for range queries and updates.
- Use BIT for prefix sums and frequency queries.

**Representative Questions:**
1. Range Sum Query - Mutable
2. Range Minimum Query
3. Range Maximum Query
4. Count of Smaller Numbers After Self
5. Kth Smallest Number in a Subarray
6. Number of Inversions in an Array
7. Range Addition
8. Range Update Query
9. Range XOR Query
10. Range GCD Query
11. Range LCM Query
12. Range Product Query
13. Range Frequency Query
14. Range Mode Query
15. Range Median Query
16. Range Count Query
17. Range Sum of Cubes Query
18. Range Sum of Squares Query
19. Range Query with Lazy Propagation
20. Range Query with Persistent Segment Tree

---

## 18. Math / Combinatorics
**How to Recognize:**
- Problems involving permutations, combinations, probability, number theory, primes, GCD/LCM, modular arithmetic.
**Tips & Tricks:**
- Use formulas for combinations/permutations.
- Use Sieve of Eratosthenes for primes.
- Use modular arithmetic for large numbers.

**Representative Questions:**
1. Count Primes
2. Sieve of Eratosthenes
3. GCD and LCM
4. Modular Exponentiation
5. Permutations and Combinations
6. Pascal's Triangle
7. Catalan Numbers
8. Power of Two/Three/Four
9. Factorial Trailing Zeroes
10. Integer to Roman
11. Roman to Integer
12. Palindrome Number
13. Reverse Integer
14. Sum of Two Integers
15. Add Binary
16. Multiply Strings
17. Divide Two Integers
18. Excel Sheet Column Number
19. Excel Sheet Column Title
20. Happy Number

---

## 19. Monotonic Stack / Queue
**How to Recognize:**
- Problems with next/previous greater/smaller element, stock span, histogram, sliding window max/min.
**Tips & Tricks:**
- Use stack/queue to maintain monotonic order.
- Useful for O(n) solutions to range queries.

**Representative Questions:**
1. Next Greater Element I
2. Next Greater Element II
3. Daily Temperatures
4. Largest Rectangle in Histogram
5. Maximal Rectangle
6. Sliding Window Maximum
7. Stock Span Problem
8. Trapping Rain Water
9. Remove K Digits
10. Sum of Subarray Minimums
11. Sum of Subarray Maximums
12. Online Stock Span
13. Asteroid Collision
14. 132 Pattern
15. Minimum Add to Make Parentheses Valid
16. Minimum Remove to Make Valid Parentheses
17. Longest Valid Parentheses
18. Increasing Triplet Subsequence
19. Shortest Subarray with Sum at Least K
20. Longest Subarray with Limited Difference

---

## 20. Miscellaneous / Advanced
**How to Recognize:**
- Problems that combine multiple patterns, advanced data structures, or require creative solutions.
**Tips & Tricks:**
- Break down the problem into known patterns.
- Use advanced data structures as needed.

**Representative Questions:**
1. LRU Cache
2. LFU Cache
3. Design Twitter
4. Design Search Autocomplete System
5. Design Snake Game
6. Design Hit Counter
7. Design File System
8. Design Skiplist
9. Design Circular Queue
10. Design Circular Deque
11. Design HashMap
12. Design HashSet
13. Design Min Stack
14. Design Max Stack
15. Design Randomized Set
16. Design Randomized Collection
17. Design Data Stream as Disjoint Intervals
18. Design Parking System
19. Design Browser History
20. Design Underground System

---

*This file now covers all major DSA patterns relevant for SDE interviews. For solutions, refer to the DSA Mastery file.*

