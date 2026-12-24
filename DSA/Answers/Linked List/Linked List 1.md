---
tags: [dsa/ratta-sheet, status/draft]
created: 2026-12-24
---
# Linked List

> [!abstract] Standard questions for linked lists — memorise the patterns, don't reinvent during interviews.

## Middle of a LinkedList - TortoiseHare Method (Striver A2Z, Linked List, Medium LL)

**Problem Statement:** Given the `head` of a singly linked list, return its middle node. If the list has an even number of nodes, there are two middles; return the **second** one.

### Brute (Count, Then Walk)

**Intuition:** You can't jump to an index in a linked list, and you don't know its length. So walk once to count the nodes, then walk again to the node at index `count / 2` (0-based). Integer division lands on the second middle for even lengths: with 6 nodes, index `3` is the 4th node.

**Complexity:** **Time:** O(`n`): one full pass plus half a pass | **Space:** O(`1`): a counter and a pointer

**Code:**
```cpp
class Solution {
public:
    ListNode* middleNode(ListNode* head) {
        int count = 0;
        for (ListNode* cur = head; cur; cur = cur->next) count++;

        ListNode* cur = head;
        for (int i = 0; i < count / 2; i++) cur = cur->next;
        return cur;
    }
};
```

### Better

Same as Optimal / not applicable: Brute is already O(`n`) time and O(`1`) space. Optimal only removes the second pass.

### Optimal (Tortoise and Hare)

**Intuition:** Move two pointers from `head`: `slow` takes one step at a time and `fast` takes two. `fast` always covers twice the distance, so when it reaches the end, `slow` is exactly halfway. You find the middle in one pass without knowing the length.

**Explanation:**
1. Start `slow` and `fast` at `head`.
2. While `fast` and `fast->next` both exist, move `slow` one step and `fast` two steps.
3. When the loop stops, return `slow`.
4. The two conditions cover the two kinds of length:
   - **Odd length:** `fast` stops on the last node, so `fast->next` is null.
   - **Even length:** `fast` runs off the end, so `fast` itself is null.
5. Check `fast` **before** `fast->next`. The other order crashes on even lengths.
6. **To get the first middle instead** (needed when splitting a list for merge sort), loop on `fast->next && fast->next->next`, and handle an empty list separately.

Dry run, odd length `1 → 2 → 3 → 4 → 5`:
- Start: `slow = 1`, `fast = 1`.
- Step 1: `slow = 2`, `fast = 3`.
- Step 2: `slow = 3`, `fast = 5`. `fast->next` is null, so stop and return `3`.

Dry run, even length `1 → 2 → 3 → 4 → 5 → 6`:
- Step 1: `slow = 2`, `fast = 3`.
- Step 2: `slow = 3`, `fast = 5`.
- Step 3: `slow = 4`, `fast = null`. Stop and return `4`, the second middle.

**Complexity:** **Time:** O(`n`): `fast` crosses the list once, in about `n/2` steps | **Space:** O(`1`): two pointers

**Code:**
```cpp
class Solution {
public:
    ListNode* middleNode(ListNode* head) {
        ListNode* slow = head;
        ListNode* fast = head;

        while (fast && fast->next) {    // odd: fast->next ends it, even: fast ends it
            slow = slow->next;          // one step
            fast = fast->next->next;    // two steps
        }

        return slow;                    // second middle for even lengths
    }
};
```
