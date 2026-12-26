---
tags: [dsa/ratta-sheet, status/active]
created: 2026-12-14
---
# Ratta Sheet

> [!abstract] The list of standard questions to memorise. Imported on 14 Dec 2026 from the Google Doc "copy of ratta" (360 entries, 34 ticked); from now on this file is the list.
> - **Tick** = solved. Solving happens through Claude, which writes the answer as part of solving.
> - **answer** link = the written answer in `Answers/<Topic>/<Topic> N.md` (append-only, 20 per file; format in [[Answer Format]]).
> - Every ticked row has a written answer. On 19 Dec 2026, 15 rows that were ticked without one were unticked, to be solved again.
> - Entry text is kept exactly as in the doc (tags, duplicates and all). Cleanup of duplicates and odd tags is a separate, approved-first step.

## Section to folder mapping

| Section | `Answers/` folder |
|---|---|
| Internal Working | `Design/` |
| Searching Sorting | `Sorting & Custom Comparators/` |
| Arrays | `Arrays/` |
| String | `Strings/` |
| Binary Search | `Binary Search/` |
| Linked List | `Linked List/` |
| Recursion/Backtracking | `Backtracking/` |
| Bit Manipulation | `Bit Manipulation/` |
| Stack and Queue | `Stack and Queue/` |
| Sliding Window 2 Pointer | `Sliding Window/` or `Two Pointers/` |
| Heap | `Heap/` |
| Greedy | `Greedy/` |
| Binary Tree | `Binary Trees/` |
| Binary Search Tree | `Binary Search Trees/` |
| Graph | `Graphs/` |
| DP | `Dynamic Programming/` |
| Tries | `Tries/` |

## Internal Working
*Answers: `Answers/Design/`*

- [ ] Implementation of Heap from scratch
- [ ] HashMaps (Hashing and Collision)
- [ ] Implement hashmap from scratch (combination of hash fn, array, linked list)
- [ ] Time and space complexities of all data structures

## Searching Sorting
*Answers: `Answers/Sorting & Custom Comparators/`*

- [ ] Selection Sort (Striver A2Z)
- [ ] Insertions Sort (Striver A2Z)
- [ ] Bubble Sort (Striver A2Z)
- [ ] Merge Sort (Striver A2Z)
- [ ] Recursive Bubble Sort (Striver A2Z)
- [ ] Recursive Insertion Sort (Striver A2Z)
- [ ] Quick Sort (Striver A2Z)
- [ ] Comparative study for time and space complexities of all algorithms

## Arrays
*Answers: `Answers/Arrays/`*

- [ ] Largest,second largest,smallest, second smallest element in the array (Striver A2Z, Array, Easy)
- [ ] Remove duplicates from sorted array (Striver A2Z, Array, Easy)
- [x] Move zeroes to end (Striver A2Z, Array, Easy) · [[Arrays 1#Move zeroes to end (Striver A2Z, Array, Easy)|answer]]
- [x] Left rotate by D places (Striver A2Z, Array, Easy) · [[Arrays 1#Left rotate by D places (Striver A2Z, Array, Easy)|answer]]
- [ ] Find missing number in an array (Striver A2Z, Array, Easy)
- [ ] Maximum consecutive ones (Striver A2Z, Array, Easy)
- [ ] Find the number that appears once and other numbers appear twice (Striver A2Z, Array, Easy)
- [ ] Longest subarray with given sum k(positives) (Striver A2Z, Array, Easy)
- [ ] Longest subarray with given sum k(positives \+ negatives) (Striver A2Z, Array, Easy)

- [ ] 2sum (Striver A2Z, Array, Medium)
- [x] Sort arrays of 0, 1, 2s (Striver A2Z, Array, Medium) · [[Arrays 1#Sort arrays of 0, 1, 2s (Striver A2Z, Array, Medium)|answer]]
- [x] Majority element (\>n/2 times) (Striver A2Z, Array, Medium) · [[Arrays 1#Majority element (>n/2 times) (Striver A2Z, Array, Medium)|answer]]
- [ ] Kadane's algorithm and printing(Striver A2Z, Array, Medium)
- [ ] Stock buy sell (Striver A2Z, Array, Medium)
- [ ] Rearrange the array in alternating positive and negative items (Striver A2Z, Array, Medium)
- [ ] Next permutation (Striver A2Z, Array, Medium)
- [ ] Leaders in an array (Striver A2Z, Array, Medium)
- [ ] Longest consecutive sequence (Striver A2Z, Array, Medium)
- [ ] Set Matrix Zero (Striver A2Z, Array, Medium)
- [ ] Rotate Matrix By 90 degrees (Striver A2Z, Array, Medium)
- [ ] Print the Matrix in a spiral manner (Striver A2Z, Array, Medium)
- [ ] Count subarrays with given sum (Striver A2Z, Array, Medium)

- [ ] Pascals triangle (Striver A2Z, Array, Hard)
- [ ] Majority element(n/3 times) (Striver A2Z, Array, Hard)
- [ ] 3 sum (Striver A2Z, Array, Hard)
- [ ] 4 sum (Striver A2Z, Array, Hard)
- [ ] Largest array with 0 sum(Striver A2Z, Array, Hard)
- [ ] Count number of subarrays with given xor k(Striver A2Z, Array, Hard)
- [ ] Merge overlapping subintervals (Striver A2Z, Array, Hard)
- [ ] Merge two sorted arrays without extra space (Striver A2Z, Array, Hard)
- [ ] Find the repeating and missing number (Striver A2Z, Array, Hard)
- [ ] Count inversions (Striver A2Z, Array, Hard)
- [ ] Reverse Pairs (Striver A2Z, Array, Hard)
- [ ] Maximum Product Subarray (Striver A2Z, Array, Hard)

- [ ] Product of Array Except Self LC: 238 (Grind 75, Array, Hard)

- [ ] First Missing Positive LC: 41 (Others, Array, Cyclic Sort)

## String
*Answers: `Answers/Strings/`*

- [ ] Reverse words in a given string (Striver A2Z, String, Easy)
- [ ] Largest odd number in a given string (Striver A2Z, String, Easy)
- [ ] Isomorphic string (Striver A2Z, String, Easy)
- [ ] Rotate string (Striver A2Z, String, Easy)

- [ ] Roman to Integer (Striver A2Z, String, Medium)
- [ ] String to integer (Striver A2Z, String, Medium)
- [ ] Longest palindromic substring (Striver A2Z, String, Medium)

- [ ] Minimum number of bracket reversals … (Striver A2Z, String, Hard)
- [ ] Count and say (Striver A2Z, String, Hard)
- [ ] Rabin Karp Algorithm (Striver A2Z, String, Hard)
- [ ] KMP Algorithm or LPS array (Striver A2Z, String, Hard)
- [ ] Shortest Palindrome (Striver A2Z, String, Hard)
- [ ] Longest happy prefix (Striver A2Z, String, Hard)
- [ ] Count Palindromic Subsequences (Striver A2Z, String, Hard)

- [ ] Group Anagrams LC: 49 (Grind 75, String, Medium)

- [ ] Palindromic Substrings LC: 647 (Grind 75, String, Manacher)

## Binary Search
*Answers: `Answers/Binary Search/`*

- [ ] Binary Search to find x in a sorted array (Striver A2Z, Binary Search, 1D Array)
- [ ] Implement Lower Bound (Striver A2Z, Binary Search, 1D Array)
- [ ] Implement Upper Bound (Striver A2Z, Binary Search, 1D Array)
- [x] Floor and Ceil in sorted array (Striver A2Z, Binary Search, 1D Array) · [[Binary Search 1#Floor and Ceil in sorted array (Striver A2Z, Binary Search, 1D Array)|answer]]
- [ ] First and last occurrence of a given number in sorted arr (Striver A2Z, Binary Search, 1D Array)
- [ ] Count occurrences of an element in a sorted array (Striver A2Z, Binary Search, 1D Array)
- [ ] Search a rotated sorted array I (Striver A2Z, Binary Search, 1D Array)
- [ ] Search a rotated sorted array II (Striver A2Z, Binary Search, 1D Array)
- [ ] Find minimum in rotated sorted array (Striver A2Z, Binary Search, 1D Array)
- [ ] Find no. of times an array has been rotated (Striver A2Z, Binary Search, 1D Array)
- [ ] Single element in a sorted array (Striver A2Z, Binary Search, 1D Array)
- [ ] Find peak element (Striver A2Z, Binary Search, 1D Array)

- [ ] Find Square Root of a number (Striver A2Z, Binary Search, BS on Answers)
- [ ] Find Nth root of a number (Striver A2Z, Binary Search, BS on Answers)
- [ ] Find the smallest divisor (Striver A2Z, Binary Search, BS on Answers)
- [ ] Kth missing positive number (Striver A2Z, Binary Search, BS on Answers)
- [ ] Split array \- largest sum (Striver A2Z, Binary Search, BS on Answers)
- [x] Minimize Max distance to Gas Station (Striver A2Z, Binary Search, BS on Answers) · [[Binary Search 1#Minimize Max distance to Gas Station (Striver A2Z, Binary Search, BS on Answers)|answer]]
- [ ] Median of 2 sorted arrays (Striver A2Z, Binary Search, BS on Answers)
- [ ] Kth element of 2 sorted arrays (Striver A2Z, Binary Search, BS on Answers)

- [ ] Find row with maximum 1's (Striver A2Z, Binary Search, BS on 2D Arrays)
- [ ] Search in a 2D matrix (Striver A2Z, Binary Search, BS on 2D Arrays)
- [ ] Search in 2D matrix \- II (Striver A2Z, Binary Search, BS on 2D Arrays)
- [ ] Find Peak Element \- II (Striver A2Z, Binary Search, BS on 2D Arrays)
- [ ] Matrix Median (Striver A2Z, Binary Search, BS on 2D Arrays)

- [ ] Time Based Key-Value Store LC: 981 (Grind 75, Binary Search, IDK)

## Linked List
*Answers: `Answers/Linked List/`*

- [x] Middle of a LinkedList \[TortoiseHare Method\] (Striver A2Z, Linked List, Medium LL) · [[Linked List 1#Middle of a LinkedList - TortoiseHare Method (Striver A2Z, Linked List, Medium LL)|answer]]
- [ ] Reverse a LinkedList \[Iterative\] (Striver A2Z, Linked List, Medium LL)
- [ ] Reverse a LL (Striver A2Z, Linked List, Medium LL)
- [ ] Detect a loop in LL (Striver A2Z, Linked List, Medium LL)
- [ ] Find the starting point in LL (Striver A2Z, Linked List, Medium LL)
- [ ] Length of loop in LL (Striver A2Z, Linked List, Medium LL)
- [ ] Check if LL is palindrome or not (Striver A2Z, Linked List, Medium LL)
- [ ] Segregate odd and even nodes in Linked List (Striver A2Z, Linked List, Medium LL)
- [ ] Remove Nth node from the back of the LL (Striver A2Z, Linked List, Medium LL)
- [ ] Delete the middle node in LL (Striver A2Z, Linked List, Medium LL)
- [ ] Sort LL (Striver A2Z, Linked List, Medium LL)
- [ ] Sort a Linked List of 0's 1's and 2's (Striver A2Z, Linked List, Medium LL)
- [ ] Find the intersection point of Y LL (Striver A2Z, Linked List, Medium LL)
- [ ] Add one to a number represented by LL (Striver A2Z, Linked List, Medium LL)
- [ ] Add two numbers in Linked List (Striver A2Z, Linked List, Medium LL)

- [ ] Delete all occurrences of a key in DLL (Striver A2Z, Linked List, Medium DLL)
- [ ] Find Pairs with Given Sum in Doubly Linked List (Striver A2Z, Linked List, Medium DLL)
- [ ] Remove duplicates from sorted DLL (Striver A2Z, Linked List, Medium DLL)

- [ ] Reverse LL in group of given size K (Striver A2Z, Linked List, Hard LL)
- [ ] Rotate a LL (Striver A2Z, Linked List, Hard LL)
- [ ] Flattening of LL (Striver A2Z, Linked List, Hard LL)
- [ ] Clone a LL with random and next pointer (Striver A2Z, Linked List, Hard LL)

- [ ] Merge Two Sorted Lists LC: 21 (Grind 75, Linked List, Easy)

- [ ] Reorder List LC: 143 (Blind 75, Linked List, Easy)

## Recursion/Backtracking
*Answers: `Answers/Backtracking/`*

- [ ] Recursive Implementation of atoi() (Striver A2Z, Recursion, Get a strong hold)
- [ ] Pow(x, n) (Striver A2Z, Recursion, Get a strong hold)
- [ ] Count Good Numbers (Striver A2Z, Recursion, Get a strong hold)
- [ ] Sort a stack using recursion (Striver A2Z, Recursion, Get a strong hold)
- [ ] Reverse a Stack (Striver A2Z, Recursion, Get a strong hold)

- [ ] Generate Binary Strings Without Consecutive 1s (Striver A2Z, Recursion, Subsequences)
- [ ] Generate Parentheses (Striver A2Z, Recursion, Subsequences)
- [ ] Power Set (Striver A2Z, Recursion, Subsequences)
- [ ] Learn All Patterns of Subsequences (Theory) (Striver A2Z, Recursion, Subsequences)
- [ ] Count all subsequences with sum K (Striver A2Z, Recursion, Subsequences)
- [ ] Check if there exists a subsequence with sum K (Striver A2Z, Recursion, Subsequences)
- [ ] Combination Sum (Striver A2Z, Recursion, Subsequences)
- [ ] Combination Sum II (Striver A2Z, Recursion, Subsequences)
- [ ] Subsets I (Striver A2Z, Recursion, Subsequences)
- [ ] Subsets II (Striver A2Z, Recursion, Subsequences)
- [ ] Combination Sum III (Striver A2Z, Recursion, Subsequences)
- [ ] Letter Combinations of a Phone Number (Striver A2Z, Recursion, Subsequences)

- [ ] Palindrome Partitioning (Striver A2Z, Recursion, Backtracking or Hard)
- [x] Word Search (Striver A2Z, Recursion, Backtracking or Hard) · [[Backtracking 1#Word Search (Striver A2Z, Recursion, Backtracking or Hard)|answer]]
- [ ] N Queen (Striver A2Z, Recursion, Backtracking or Hard)
- [ ] Rat in a Maze (Striver A2Z, Recursion, Backtracking or Hard)
- [ ] Word Break (Striver A2Z, Recursion, Backtracking or Hard)
- [ ] M Coloring Problem (Striver A2Z, Recursion, Backtracking or Hard)
- [ ] Sudoku Solver (Striver A2Z, Recursion, Backtracking or Hard)
- [ ] Expression Add Operators (Striver A2Z, Recursion, Backtracking or Hard)

- [ ] Permutations LC: 46 (Grind 75, Recursion, Backtracking)
- [ ] Subsets LC: 78 (Grind 75, Recursion, Backtracking)

## Bit Manipulation
*Answers: `Answers/Bit Manipulation/`*

- [ ] Minimum Bit Flips to Convert Number (Striver A2Z, Bit, Interview Problems)
- [ ] Single Number \- I (Striver A2Z, Bit, Interview Problems)
- [ ] Power Set Bit Manipulation (Striver A2Z, Bit, Interview Problems)
- [ ] XOR of numbers in a given range (Striver A2Z, Bit, Interview Problems)
- [ ] Single Number \- III (Striver A2Z, Bit, Interview Problems)

- [ ] Print Prime Factors of a Number (Striver A2Z, Bit, Advance Math)
- [ ] Divisors of a Number (Striver A2Z, Bit, Advance Math)
- [ ] Count primes in range L to R (Striver A2Z, Bit, Advance Math)
- [ ] Prime factorisation of a Number (Striver A2Z, Bit, Advance Math)
- [ ] Pow(x,n) (Striver A2Z, Bit, Advance Math)

- [ ] Number of 1 Bits LC: 191 (Blind 75, Bit, Basic)
- [ ] [Sum of Two Integers LC: 371 (Blind 75, Bit, Basic)](https://leetcode.com/problems/sum-of-two-integers/solutions/84278/a-summary-how-to-use-bit-manipulation-to-w6xx/?envType=problem-list-v2&envId=oizxjoit)

## Stack and Queue
*Answers: `Answers/Stack and Queue/`*

- [ ] Implement Stack using Queue (Striver A2Z, Stack n Queue, Learning)
- [ ] Implement Queue using Stack (Striver A2Z, Stack n Queue, Learning)
- [ ] Balanced Parenthesis (Striver A2Z, Stack n Queue, Learning)
- [x] Implement Min Stack (Striver A2Z, Stack n Queue, Learning) · [[Stack and Queue 1#Implement Min Stack (Striver A2Z, Stack n Queue, Learning)|answer]]

- [ ] Number of Greater Elements to the Right (Striver A2Z, Stack n Queue, Monotonic)
- [x] Trapping Rainwater (Striver A2Z, Stack n Queue, Monotonic) · [[Stack and Queue 1#Trapping Rainwater (Striver A2Z, Stack n Queue, Monotonic)|answer]]
- [ ] Sum of Subarray Minimums (Striver A2Z, Stack n Queue, Monotonic)
- [ ] Sum of Subarray Ranges (Striver A2Z, Stack n Queue, Monotonic)
- [ ] Remove K Digits (Striver A2Z, Stack n Queue, Monotonic)
- [x] Largest Rectangle in a Histogram (Striver A2Z, Stack n Queue, Monotonic) · [[Stack and Queue 1#Largest Rectangle in a Histogram (Striver A2Z, Stack n Queue, Monotonic)|answer]]
- [ ] Maximum Rectangles (Striver A2Z, Stack n Queue, Monotonic)

- [ ] Sliding Window Maximum (Striver A2Z, Stack n Queue, Implementation)
- [ ] Stock Span Problem (Striver A2Z, Stack n Queue, Implementation)
- [ ] Celebrity Problem (Striver A2Z, Stack n Queue, Implementation)
- [ ] LRU Cache (Striver A2Z, Stack n Queue, Implementation)
- [ ] LFU Cache (Striver A2Z, Stack n Queue, Implementation)

- [ ] Evaluate Reverse Polish Notation LC: 150 (Grind 75, Stack n Queue, Maths)
- [ ] Basic Calculator LC: 224 (Grind 75, Stack n Queue, Maths)

- [ ] [Circular tour (petrol pump)](https://www.naukri.com/code360/problems/circular-tour_799923)

## Sliding Window 2 Pointer
*Answers: `Answers/Sliding Window/` or `Answers/Two Pointers/`, by each question's tag.*

- [x] Longest Substring Without Repeating Characters (Striver A2Z, Sliding, Medium) · [[Sliding Window 1#Longest Substring Without Repeating Characters (Striver A2Z, Sliding, Medium)|answer]]
- [ ] Max Consecutive Ones III (Striver A2Z, Sliding, Medium)
- [ ] Fruit Into Baskets (Striver A2Z, Sliding, Medium)
- [ ] Longest Repeating Character Replacement (Striver A2Z, Sliding, Medium)
- [ ] Binary Subarrays With Sum (Striver A2Z, Sliding, Medium)
- [ ] Count number of Nice subarrays (Striver A2Z, Sliding, Medium)
- [ ] Number of Substrings Containing All Three Characters (Striver A2Z, Sliding, Medium)
- [ ] Maximum Points You Can Obtain from Cards (Striver A2Z, Sliding, Medium)

- [ ] Longest Substring With At Most K Distinct Characters (Striver A2Z, Sliding, Hard)
- [ ] Subarrays with K Different Integers (Striver A2Z, Sliding, Hard)
- [x] Minimum Window Substring (Striver A2Z, Sliding, Hard) · [[Sliding Window 1#Minimum Window Substring (Striver A2Z, Sliding, Hard)|answer]]
- [ ] Minimum Window Subsequence (Striver A2Z, Sliding, Hard)

- [ ] Container with most water LC: 11 (Grind 75, 2 Pointer, Medium)
- [ ] Find All Anagrams in a String LC: 438 (Grind 75, Sliding Window, Medium)
- [ ] Sort Colours LC: 75 (Grind 75, 2 Pointers, Medium)

## Heap
*Answers: `Answers/Heap/`*

- [x] K-th Largest element in an array (Striver A2Z, heap, medium) · [[Heap 1#K-th Largest Element in an Array (Striver A2Z, heap, medium)|answer]]
- [ ] Kth smallest element in an array (Striver A2Z, heap, medium)
- [ ] Sort K sorted array (Striver A2Z, heap, medium)
- [ ] Merge K sorted Lists (Striver A2Z, heap, medium)
- [ ] Replace Elements by Their Rank (Striver A2Z, heap, medium)
- [ ] Task Scheduler (Striver A2Z, heap, medium)
- [ ] Hand of Straights (Striver A2Z, heap, medium)

- [ ] Design Twitter (Striver A2Z, heap, hard)
- [ ] Minimum Cost to Connect Sticks (Striver A2Z, heap, hard)
- [ ] Kth largest element in a stream of running integers (Striver A2Z, heap, hard)
- [ ] Maximum Sum Combination (Striver A2Z, heap, hard)
- [x] Find Median from Data Stream (Striver A2Z, heap, hard) · [[Heap 1#Find Median from Data Stream (Striver A2Z, heap, hard)|answer]]
- [ ] Top K Frequent Elements (Striver A2Z, heap, hard)

- [ ] K Closest Points to Origin (Grind 75, heap, Medium)

## Greedy
*Answers: `Answers/Greedy/`*

- [ ] Assign Cookies (Striver A2Z, greedy, easy)
- [ ] Lemonade Change (Striver A2Z, greedy, easy)

- [ ] N meetings in one room (Striver A2Z, greedy, medium/hard)
- [ ] Jump Game \- I (Striver A2Z, greedy, medium/hard)
- [ ] Jump Game II (Striver A2Z, greedy, medium/hard)
- [ ] Minimum number of platforms required for a railway (Striver A2Z, greedy, medium/hard)
- [ ] Job sequencing Problem (Striver A2Z, greedy, medium/hard)
- [ ] Candy (Striver A2Z, greedy, medium/hard)
- [ ] Shortest Job First (Striver A2Z, greedy, medium/hard)
- [ ] Insert Interval (Striver A2Z, greedy, medium/hard)
- [ ] Merge Intervals (Striver A2Z, greedy, medium/hard)
- [ ] Non-overlapping Intervals (Striver A2Z, greedy, medium/hard)

## Binary Tree
*Answers: `Answers/Binary Trees/`*

- [ ] Preorder Traversal (Striver A2Z, BT, traversal)
- [ ] Inorder Traversal of Binary Tree (Striver A2Z, BT, traversal)
- [ ] Postorder Traversal (Striver A2Z, BT, traversal)
- [ ] Level Order Traversal (Striver A2Z, BT, traversal)
- [x] Iterative Preorder Traversal of Binary Tree (Striver A2Z, BT, traversal) · [[Binary Trees 1#Iterative Preorder Traversal of Binary Tree (Striver A2Z, BT, traversal)|answer]]
- [ ] Iterative Inorder Traversal of Binary Tree (Striver A2Z, BT, traversal)
- [ ] Post-order Traversal of Binary Tree using 2 stack (Striver A2Z, BT, traversal)
- [ ] Post-order Traversal of Binary Tree using 1 stack (Striver A2Z, BT, traversal)

- [ ] Maximum Depth in BT (Striver A2Z, BT, medium)
- [ ] Check for balanced binary tree (Striver A2Z, BT, medium)
- [ ] Diameter of Binary Tree (Striver A2Z, BT, medium)
- [ ] Maximum path sum (Striver A2Z, BT, medium)
- [ ] Check if two trees are identical or not (Striver A2Z, BT, medium)
- [ ] Zig Zag or Spiral Traversal (Striver A2Z, BT, medium)
- [ ] Boundary Traversal (Striver A2Z, BT, medium)
- [ ] Vertical Order Traversal (Striver A2Z, BT, medium)
- [ ] Top View of BT (Striver A2Z, BT, medium)
- [ ] Bottom view of BT (Striver A2Z, BT, medium)
- [ ] Right/Left View of Binary Tree (Striver A2Z, BT, medium)
- [ ] Symmetric Binary Tree (Striver A2Z, BT, medium)

- [ ] Print root to leaf path in BT (Striver A2Z, BT, hard)
- [ ] LCA in BT (Striver A2Z, BT, hard)
- [ ] Maximum Width of BT (Striver A2Z, BT, hard)
- [ ] Children Sum Property in Binary Tree (Striver A2Z, BT, hard)
- [ ] Print all nodes at a distance of K in BT (Striver A2Z, BT, hard)
- [ ] Minimum time taken to burn the BT from a given Node (Striver A2Z, BT, hard)
- [ ] Count total nodes in a complete BT (Striver A2Z, BT, hard)
- [ ] Requirements needed to construct a unique BT (Striver A2Z, BT, hard)
- [ ] Construct a BT from Preorder and Inorder (Striver A2Z, BT, hard)
- [ ] Construct the Binary Tree from Postorder and Inorder Traversal (Striver A2Z, BT, hard)
- [ ] Serialize and De-serialize BT (Striver A2Z, BT, hard)
- [x] Morris Preorder Traversal of a Binary Tree (Striver A2Z, BT, hard) · [[Binary Trees 1#Morris Preorder Traversal of a Binary Tree (Striver A2Z, BT, hard)|answer]]
- [x] Morris Inorder Traversal of a Binary Tree (Striver A2Z, BT, hard) · [[Binary Trees 1#Morris Inorder Traversal of a Binary Tree (Striver A2Z, BT, hard)|answer]]
- [ ] Flatten Binary Tree to Linked List (Striver A2Z, BT, hard)

- [ ] Minimum Height Trees LC: 310 (Grind 75, BT, IDK)
- [ ] Invert Binary Tree LC: 226 (Grind 75, BT, IDK)

- [ ] Subtree of Another Tree LC: 572 (Blind 75, BT, IDK)

## Binary Search Tree
*Answers: `Answers/Binary Search Trees/`*

- [ ] Floor and Ceil in a BST (Striver A2Z, BST, practice)
- [ ] Floor in a Binary Search Tree (Striver A2Z, BST, practice)
- [ ] Insert a given node in BST (Striver A2Z, BST, practice)
- [ ] Delete a node in BST (Striver A2Z, BST, practice)
- [ ] Kth Smallest and Largest element in BST (Striver A2Z, BST, practice) · [[Binary Search Trees 1#Kth Smallest and Largest element in BST (Striver A2Z, BST, practice)|answer]]
- [ ] Check if a tree is a BST or not (Striver A2Z, BST, practice)
- [ ] LCA in BST (Striver A2Z, BST, practice)
- [ ] Construct a BST from a preorder traversal (Striver A2Z, BST, practice)
- [ ] Inorder Successor/Predecessor in BST (Striver A2Z, BST, practice)
- [ ] Merge 2 BST's (Striver A2Z, BST, practice)
- [ ] Two Sum In BST \| Check if there exists a pair with Sum K (Striver A2Z, BST, practice)
- [ ] Correct BST with two nodes swapped (Striver A2Z, BST, practice)
- [ ] Largest BST in Binary Tree (Striver A2Z, BST, practice)

## Graph
*Answers: `Answers/Graphs/`*

- [x] Rotten Oranges (Striver A2Z, Graph, BFS/DFS) · [[Graphs 1#Rotten Oranges (Striver A2Z, Graph, BFS/DFS)|answer]]
- [ ] Cycle Detection in Undirected Graph (BFS) (Striver A2Z, Graph, BFS/DFS)
- [ ] Cycle Detection in Undirected Graph (DFS) (Striver A2Z, Graph, BFS/DFS)
- [ ] Distance of nearest cell having one (Striver A2Z, Graph, BFS/DFS)
- [x] Word Ladder 1 (Striver A2Z, Graph, BFS/DFS) · [[Graphs 1#Word Ladder 1 (Striver A2Z, Graph, BFS/DFS)|answer]]
- [ ] Word Ladder 2 (Striver A2Z, Graph, BFS/DFS)
- [ ] Bipartite Graph (Striver A2Z, Graph, BFS/DFS)
- [ ] Cycle Detection in Directed Graph (Striver A2Z, Graph, BFS/DFS)

- [ ] Detect a cycle in a directed graph (Striver A2Z, Graph, Toposort)
- [ ] Course Schedule I (Striver A2Z, Graph, Toposort)
- [ ] Course Schedule II (Striver A2Z, Graph, Toposort)
- [ ] Find eventual safe states (Striver A2Z, Graph, Toposort)
- [ ] Alien Dictionary (Striver A2Z, Graph, Toposort)

- [ ] Shortest path in undirected graph with unit weights (Striver A2Z, Graph, Shortest Path)
- [ ] Shortest path in DAG (Striver A2Z, Graph, Shortest Path)
- [ ] Dijkstra's Algorithm (Striver A2Z, Graph, Shortest Path)
- [ ] Shortest Distance in a Binary Maze (Striver A2Z, Graph, Shortest Path)
- [ ] Path with minimum effort (Striver A2Z, Graph, Shortest Path)
- [ ] Cheapest flight within K stops (Striver A2Z, Graph, Shortest Path)
- [ ] Network Delay Time (Striver A2Z, Graph, Shortest Path)
- [ ] Number of ways to arrive at destination (Striver A2Z, Graph, Shortest Path)
- [ ] Minimum multiplications to reach end (Striver A2Z, Graph, Shortest Path)
- [ ] Bellman Ford Algorithm (Striver A2Z, Graph, Shortest Path)
- [ ] Floyd Warshall Algorithm (Striver A2Z, Graph, Shortest Path)
- [ ] Find the city with the smallest number of neighbors (Striver A2Z, Graph, Shortest Path)

- [ ] Number of operations to make network connected (Striver A2Z, Graph, DSU)
- [x] Most stones removed with same row or column (Striver A2Z, Graph, DSU) · [[Graphs 1#Most stones removed with same row or column (Striver A2Z, Graph, DSU)|answer]]
- [ ] Accounts merge (Striver A2Z, Graph, DSU)
- [ ] Number of islands II (Striver A2Z, Graph, DSU)
- [ ] Making a large island (Striver A2Z, Graph, DSU)
- [ ] Swim in Rising Water (Striver A2Z, Graph, DSU)

- [x] Bridges in graph (Striver A2Z, Graph, Other) · [[Graphs 1#Bridges in graph (Striver A2Z, Graph, Other)|answer]]
- [ ] Articulation point in graph (Striver A2Z, Graph, Other)
- [ ] Kosaraju's algorithm (Striver A2Z, Graph, Other)

- [x] Clone Graph LC: 133 (Grind 75, Graph, BFS/DFS) · [[Graphs 1#Clone Graph LC: 133 (Grind 75, Graph, BFS/DFS)|answer]]

- [ ] Pacific Atlantic Water Flow LC: 417 (Blind 75, Graph, BFS/DFS)

## DP
*Answers: `Answers/Dynamic Programming/`*

- [ ] Unique Paths II (Striver A2Z, DP, 2D/3D/Grid)
- [ ] Minimum Falling Path Sum (Striver A2Z, DP, 2D/3D/Grid)
- [ ] Triangle (Striver A2Z, DP, 2D/3D/Grid)

- [x] Partition Equal subset sum (Striver A2Z, DP, Subsequences) · [[Dynamic Programming 1#Partition Equal subset sum (Striver A2Z, DP, Subsequences)|answer]]
- [ ] Partition set into 2 subsets with min absolute sum difference (Striver A2Z, DP, Subsequences)
- [ ] Count subsets with sum K (Striver A2Z, DP, Subsequences)
- [ ] Count partitions with given difference (Striver A2Z, DP, Subsequences)
- [ ] Assign Cookies (Striver A2Z, DP, Subsequences)
- [ ] Minimum Coins (DP \- 20\) (Striver A2Z, DP, Subsequences)
- [ ] Target Sum (Striver A2Z, DP, Subsequences)
- [ ] Coin Change 2 (DP \- 22\) (Striver A2Z, DP, Subsequences)
- [ ] Unbounded Knapsack (Striver A2Z, DP, Subsequences)
- [ ] Rod Cutting Problem (DP \- 24\) (Striver A2Z, DP, Subsequences)

- [ ] Longest Common Subsequence (Striver A2Z, DP, String)
- [ ] Print Longest Common Subsequence (DP \- 26\) (Striver A2Z, DP, String)
- [ ] Longest Common Substring (Striver A2Z, DP, String)
- [ ] Longest Palindromic Subsequence (Striver A2Z, DP, String)
- [ ] Minimum Insertions to Make String Palindrome (DP \- 29\) (Striver A2Z, DP, String)
- [ ] Minimum Insertions or Deletions to Convert String A to B (Striver A2Z, DP, String)
- [ ] Shortest Common Supersequence (Striver A2Z, DP, String)
- [ ] Distinct Subsequences (Striver A2Z, DP, String)
- [ ] Edit Distance (Striver A2Z, DP, String)
- [ ] Wildcard Matching (Striver A2Z, DP, String)

- [ ] Best Time to Buy and Sell Stock (Striver A2Z, DP, Stocks)
- [ ] Best Time to Buy and Sell Stock II (Striver A2Z, DP, Stocks)
- [ ] Best Time to Buy and Sell Stock III (Striver A2Z, DP, Stocks)
- [ ] Best Time to Buy and Sell Stock IV (Striver A2Z, DP, Stocks)
- [ ] Best Time to Buy and Sell Stock with Cooldown (Striver A2Z, DP, Stocks)
- [ ] Best Time to Buy and Sell Stock with Transaction Fees (Striver A2Z, DP, Stocks)

- [ ] Longest Increasing Subsequence (Striver A2Z, DP, LIS)
- [ ] Print Longest Increasing Subsequence (Striver A2Z, DP, LIS)
- [ ] Longest Increasing Subsequence (DP \- 43\) (Striver A2Z, DP, LIS)
- [ ] Largest Divisible Subset (Striver A2Z, DP, LIS)
- [ ] Longest String Chain (Striver A2Z, DP, LIS)
- [ ] Longest Bitonic Subsequence (Striver A2Z, DP, LIS)
- [ ] Number of Longest Increasing Subsequences (Striver A2Z, DP, LIS)

- [ ] Minimum Cost to Cut the Stick (Striver A2Z, DP, MCM)
- [ ] Burst Balloons (Striver A2Z, DP, MCM)
- [ ] Different Ways to Evaluate a Boolean Expression (Striver A2Z, DP, MCM)
- [ ] Palindrome Partitioning II (Striver A2Z, DP, MCM)
- [ ] Partition Array for Maximum Sum (Striver A2Z, DP, MCM)

- [ ] Maximum Rectangle Area with all 1's (DP-55) (Striver A2Z, DP, Square)
- [ ] Count Square Submatrices with All Ones (DP-56) (Striver A2Z, DP, Square)

- [ ] Word Break LC: 139 (Grind 75, DP, String)
- [ ] 01 Matrix LC: 542 (Grind 75, DP, Grid)
- [ ] Unique Paths LC: 62 (Grind 75, DP, Grid)
- [ ] Coin Change LC: 322 (Grind 75, DP, Grid)
- [ ] Maximum Profit in Job Scheduling LC: 1235 (Grind 75, DP, Grid)

- [ ] House Robber LC: 198 (Blind 75, DP, Grid)
- [ ] House Robber 2 LC: 213 (Blind 75, DP, Grid)
- [ ] Decode Ways LC: 91 (Blind 75, DP, Grid)
- [ ] Palindromic Substrings LC: 647 (Blind 75, DP, Grid)

- [ ] Perfect Squares LC: 279 (Others, DP, Subsequences)

## Tries
*Answers: `Answers/Tries/`*

- [ ] Trie Implementation and Advanced Operations (Striver A2Z, Tries, problems)
- [ ] Longest Word with All Prefixes (Striver A2Z, Tries, problems)
- [ ] Number of distinct substrings in a string (Striver A2Z, Tries, problems)
- [ ] Bit PreRequisites for TRIE Problems (Striver A2Z, Tries, problems)
- [x] Maximum XOR of two numbers in an array (Striver A2Z, Tries, problems) · [[Tries 1#Maximum XOR of Two Numbers in an Array (Striver A2Z, Tries, problems)|answer]]
- [ ] Maximum Xor with an element from an array (Striver A2Z, Tries, problems)

- [ ] Design Add and Search Words Data Structure (Blind 75, Tries, problems)
- [ ] Word Search II (Blind 75, Tries, problems)

## Design
*Answers: `Answers/Design/`*

_(empty in the doc)_

## Answers not on the list

- [x] House Robber III (LeetCode, Tree/DP, Medium) · [[Dynamic Programming 1#House Robber III (LeetCode, Tree/DP, Medium)|answer]]
