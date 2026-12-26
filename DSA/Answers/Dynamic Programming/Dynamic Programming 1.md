---
tags: [dsa/ratta-sheet, status/draft]
created: 2026-11-09
---
# Dynamic Programming

> [!abstract] Standard DP questions: memorise the patterns, don't reinvent during interviews.

## House Robber III (LeetCode, Tree/DP, Medium)

**Problem Statement:** The thief has found a new place for his thievery where all houses form a binary tree. There is only one entrance to this area, called root. The police will be alerted if two directly-linked houses (a parent and its child) are broken into on the same night. Given the root of the binary tree, return the maximum amount of money the thief can rob without alerting the police.

### Brute (Recursive DFS)

**Intuition:** At every house (node), the robber has two choices: rob this house and move to its grandchildren, or skip this house and move to its direct children. We can explore both possibilities recursively and return the maximum of the two choices.

**Complexity:** **Time:** O(2^N) — Overlapping subproblems cause exponential repeated work because we evaluate nodes multiple times. | **Space:** O(H) — The recursion stack goes as deep as the height of the tree H.

**Code:**
```cpp
#include <iostream>
#include <algorithm>

using namespace std;

// Definition for a binary tree node.
struct TreeNode {
    int val;
    TreeNode *left;
    TreeNode *right;
    TreeNode() : val(0), left(nullptr), right(nullptr) {}
    TreeNode(int x) : val(x), left(nullptr), right(nullptr) {}
    TreeNode(int x, TreeNode *left, TreeNode *right) : val(x), left(left), right(right) {}
};

class Solution {
public:
    int rob(TreeNode* root) {
        if (!root) return 0;
        
        // Option 1: Rob current node + grandchildren
        int val_if_robbed = root->val;
        if (root->left) {
            val_if_robbed += rob(root->left->left) + rob(root->left->right);
        }
        if (root->right) {
            val_if_robbed += rob(root->right->left) + rob(root->right->right);
        }
        
        // Option 2: Skip current node + rob children
        int val_if_skipped = rob(root->left) + rob(root->right);
        
        return max(val_if_robbed, val_if_skipped);
    }
};
```

### Better (Memoization / Top-Down DP)

**Intuition:** The brute-force approach recalculates the maximum money for the same tree nodes repeatedly. By storing the answer for each TreeNode* in a hash map, we can return the cached result in O(1) time whenever we encounter a previously solved node.

**Complexity:** **Time:** O(N) — Each node in the tree is processed exactly once. | **Space:** O(N) — The hash map stores an entry for every node, and the recursion stack takes up to O(H) space.

**Code:**
```cpp
#include <iostream>
#include <algorithm>
#include <unordered_map>

using namespace std;

class Solution {
private:
    unordered_map<TreeNode*, int> memo;

public:
    int rob(TreeNode* root) {
        if (!root) return 0;
        if (memo.count(root)) return memo[root];
        
        int val_if_robbed = root->val;
        if (root->left) {
            val_if_robbed += rob(root->left->left) + rob(root->left->right);
        }
        if (root->right) {
            val_if_robbed += rob(root->right->left) + rob(root->right->right);
        }
        
        int val_if_skipped = rob(root->left) + rob(root->right);
        
        return memo[root] = max(val_if_robbed, val_if_skipped);
    }
};
```

### Optimal (Tree DP / Post-order Traversal)

**Intuition:** Instead of looking down to grandchildren or querying a hash map, we can change the DFS function to return two states for every node: the maximum money if we rob it, and the maximum money if we skip it. This allows us to compute the answer cleanly from the bottom up.

**Explanation:**

1. Perform a post-order traversal using a helper function dfs that returns a pair<int, int> representing {max_if_robbed, max_if_skipped}.
2. Base case: If the current node is NULL, return {0, 0} because there is no money to extract.
3. Recursively call dfs on node->left and node->right to get the optimal states for the left and right subtrees.
4. Calculate robbed: If we rob the current node, we must skip both direct children. We add node->val to the skip values of both the left and right children.
5. Calculate not_robbed: If we skip the current node, we can freely choose to either rob or skip its children, whichever yields more money. We sum the maximum of the left child's states with the maximum of the right child's states.
6. Return the {robbed, not_robbed} pair back up the tree. Finally, return the maximum of the two states from the root.

**Dry Run on small example:** Let the tree be [3, 2, 3, null, 3, null, 1].

1. The leaf 3 (left grandchild) returns {3, 0}.
2. The leaf 1 (right grandchild) returns {1, 0}.
3. Moving up to node 2: if robbed, it takes 2 + 0 = 2; if skipped, it takes max(3, 0) = 3. Returns {2, 3}.
4. Node 3 (right child of root) returns {3, 1}.
5. At the root (value 3): if robbed, it takes 3 + 3 (left skipped) + 1 (right skipped) = 7. If skipped, it takes max(2, 3) + max(3, 1) = 3 + 3 = 6. The max of 7 and 6 is 7.

**Complexity:** **Time:** O(N) — We visit every node in the binary tree exactly once during the post-order traversal. | **Space:** O(H) — No hash map is needed; auxiliary space is strictly bounded by the recursion stack depth, which matches the height of the tree H.

**Code:**
```cpp
#include <iostream>
#include <algorithm>
#include <utility>

using namespace std;

class Solution {
private:
    // Returns a pair: {max_if_robbed, max_if_skipped}
    pair<int, int> dfs(TreeNode* node) {
        if (!node) {
            return {0, 0};
        }
        
        // Post-order: get states of left and right subtrees
        pair<int, int> left = dfs(node->left);
        pair<int, int> right = dfs(node->right);
        
        // If we rob the current node, we cannot rob its children
        int rob_this = node->val + left.second + right.second;
        
        // If we skip the current node, we take the best outcome from its children (either robbed or skipped)
        int skip_this = max(left.first, left.second) + max(right.first, right.second);
        
        return {rob_this, skip_this};
    }

public:
    int rob(TreeNode* root) {
        pair<int, int> result = dfs(root);
        // Return the maximum of robbing the root vs skipping the root
        return max(result.first, result.second);
    }
};
```

## Length of Longest Fibonacci Subsequence (LeetCode 873, Concept Basis Dynamic Programming 77, Medium)

**Problem Statement:** Given a strictly increasing array `arr` of positive integers, return the length of the longest Fibonacci-like subsequence: at least 3 numbers, where every number from the third on is the sum of the two before it. Return `0` if there is none.

### Brute (Try Every First Pair)

**Intuition:** The first two numbers fix the whole sequence, because each next number must be the sum of the last two. So try every pair as the start and keep checking in a set whether the next sum exists.

**Complexity:** **Time:** O(`n² log M`) — `n²` starting pairs, and each chain has at most about `log M` steps because the sums grow exponentially (`M` is the largest value) | **Space:** O(`n`) — the set

**Code:**
```cpp
class Solution {
public:
    int lenLongestFibSubseq(vector<int>& arr) {
        int n = arr.size();
        // Store array elements in set for O(1) lookup
        unordered_set<int> numSet(arr.begin(), arr.end());

        int maxLen = 0;
        // Try all possible first two numbers of sequence
        for (int start = 0; start < n; ++start) {
            for (int next = start + 1; next < n; ++next) {
                // Start with first two numbers
                int prev = arr[next];
                int curr = arr[start] + arr[next];
                int len = 2;

                // Keep finding next Fibonacci number
                while (numSet.find(curr) != numSet.end()) {
                    // Update values for next iteration
                    int temp = curr;
                    curr += prev;
                    prev = temp;
                    maxLen = max(maxLen, ++len);
                }
            }
        }

        return maxLen;
    }
};
```

### Better (DP on the Last Two Elements + Hash Map)

**Intuition:** Knowing only the last element isn't enough to continue a sequence; the last two are needed. So `dp[prev][curr]` is the length of the longest sequence ending with `arr[prev], arr[curr]`. The element before them must be `arr[curr] - arr[prev]`, and a hash map finds its index. It must also be smaller than `arr[prev]` to keep the order.

**Complexity:** **Time:** O(`n²`) — one hash lookup per pair | **Space:** O(`n²`) — the `dp` table, plus O(`n`) for the map

**Code:**
```cpp
class Solution {
public:
    int lenLongestFibSubseq(vector<int>& arr) {
        int maxLen = 0;
        // dp[prev][curr] stores length of Fibonacci sequence ending at indexes
        // prev,curr
        vector<vector<int>> dp(arr.size(), vector<int>(arr.size(), 0));

        // Map each value to its index for O(1) lookup
        unordered_map<int, int> valToIdx;

        // Fill dp array
        for (int curr = 0; curr < arr.size(); curr++) {
            valToIdx[arr[curr]] = curr;

            for (int prev = 0; prev < curr; prev++) {
                // Find if there exists a previous number to form Fibonacci
                // sequence
                int diff = arr[curr] - arr[prev];
                int prevIdx = (valToIdx.find(diff) != valToIdx.end())
                                  ? valToIdx[diff]
                                  : -1;

                // Update dp if valid Fibonacci sequence possible
                // diff < arr[prev] ensures strictly increasing sequence
                if (diff < arr[prev] && prevIdx >= 0) {
                    dp[prev][curr] = dp[prevIdx][prev] + 1;
                } else {
                    dp[prev][curr] = 2;
                }

                maxLen = max(maxLen, dp[prev][curr]);
            }
        }

        // Return 0 if no sequence of length > 2 found
        return maxLen > 2 ? maxLen : 0;
    }
};
```

### Optimal (DP on the Last Two Elements + Two Pointers)

**Intuition:** Same state, but no hash map. For a fixed `curr`, we need every pair before it that sums to `arr[curr]`. The array is sorted, so that is the classic two-pointer pair sum. The time stays O(`n²`), but without hashing.

**Explanation:**
1. Fix `curr` as the last element, and set `start = 0`, `end = curr - 1`.
2. If `arr[start] + arr[end]` is too big, move `end` left. If it's too small, move `start` right.
3. If it equals `arr[curr]`, the sequence ending in `(start, end)` extends by one: `dp[end][curr] = dp[start][end] + 1`. Then move both pointers.
4. Here `dp` counts only the elements **after the first two**, so every pair starts at `0`. Add `2` at the end, or return `0` if nothing was found.

Dry run with `arr = [1, 2, 3, 5, 8]` (pairs written as values):
- `curr` at `3`: `1 + 2` matches, so `dp[2, 3] = 0 + 1 = 1`.
- `curr` at `5`: `2 + 3` matches, so `dp[3, 5] = dp[2, 3] + 1 = 2`.
- `curr` at `8`: `3 + 5` matches, so `dp[5, 8] = dp[3, 5] + 1 = 3`.
- `maxLen = 3`, so the answer is `3 + 2 = 5`.

**Complexity:** **Time:** O(`n²`) — one two-pointer pass per `curr` | **Space:** O(`n²`) — the `dp` table

**Code:**
```cpp
class Solution {
public:
    int lenLongestFibSubseq(vector<int>& arr) {
        int n = arr.size();
        // dp[prev][curr] stores length of Fibonacci sequence ending at indexes
        // prev,curr
        vector<vector<int>> dp(n, vector<int>(n, 0));
        int maxLen = 0;

        // Find all possible pairs that sum to arr[curr]
        for (int curr = 2; curr < n; curr++) {
            // Use two pointers to find pairs that sum to arr[curr]
            int start = 0;
            int end = curr - 1;

            while (start < end) {
                int pairSum = arr[start] + arr[end];

                if (pairSum > arr[curr]) {
                    end--;
                } else if (pairSum < arr[curr]) {
                    start++;
                } else {
                    // Found a valid pair, update dp
                    dp[end][curr] = dp[start][end] + 1;
                    maxLen = max(dp[end][curr], maxLen);
                    end--;
                    start++;
                }
            }
        }

        // Add 2 to include first two numbers, or return 0 if no sequence found
        return maxLen == 0 ? 0 : maxLen + 2;
    }
};
```

## Partition Equal subset sum (Striver A2Z, DP, Subsequences)

**Problem Statement:** Given an array `nums` of positive integers, return `true` if it can be split into two groups with equal sums. Every element must go into exactly one group.

### Brute (Recursion: take or skip)

**Intuition:** If both groups have equal sums, each one is exactly half of the total. So an odd total is impossible. Otherwise, we only need to find **one** group that adds up to `target = total / 2`, because the leftover elements add up to the other half. For every element there are two choices: take it or skip it.

**Complexity:** **Time:** O(2^n) — two choices per element | **Space:** O(n) — recursion depth

**Code:**
```cpp
#include <vector>
#include <numeric>
using namespace std;

class Solution {
    bool solve(int i, int remaining, vector<int>& nums) {
        if (remaining == 0) return true;
        if (i == (int)nums.size() || remaining < 0) return false;
        return solve(i + 1, remaining - nums[i], nums)   // take
            || solve(i + 1, remaining, nums);            // skip
    }
public:
    bool canPartition(vector<int>& nums) {
        int total = accumulate(nums.begin(), nums.end(), 0);
        if (total % 2 != 0) return false;
        return solve(0, total / 2, nums);
    }
};
```

### Better (Memoization)

**Intuition:** Different choices often reach the same `(i, remaining)`, and the answer from there is always the same. So store it and solve each pair only once.

**Complexity:** **Time:** O(n × target) — each pair is solved once | **Space:** O(n × target) — the `dp` table, plus O(n) recursion depth

**Code:**
```cpp
#include <vector>
#include <numeric>
using namespace std;

class Solution {
    vector<vector<int>> dp;   // -1 = not solved yet
    bool solve(int i, int remaining, vector<int>& nums) {
        if (remaining == 0) return true;
        if (i == (int)nums.size() || remaining < 0) return false;
        if (dp[i][remaining] != -1) return dp[i][remaining];
        return dp[i][remaining] = solve(i + 1, remaining - nums[i], nums)
                               || solve(i + 1, remaining, nums);
    }
public:
    bool canPartition(vector<int>& nums) {
        int total = accumulate(nums.begin(), nums.end(), 0);
        if (total % 2 != 0) return false;
        int target = total / 2;
        dp.assign(nums.size(), vector<int>(target + 1, -1));
        return solve(0, target, nums);
    }
};
```

### Optimal (1D DP)

**Intuition:** Two ideas drive this:

1. **What `dp[j]` means:** `dp[j]` is `true` if the sum `j` can be formed using some of the numbers seen so far, going left to right.
2. **What each number does:** for each `num`, we try to add it to every sum we can already form, up to `target - num`, because anything bigger would cross `target`. If `dp[j - num]` is `true`, adding `num` to that sum forms `j`, so `dp[j]` becomes `true`.

Doing this for every number is exactly what keeps the meaning of `dp[j]` correct: after each `num`, `dp` holds every sum up to `target` that some combination of the numbers seen so far can form. We build all of them so that at some point a `num` finds `dp[target - num]` already `true`. That `num` is the last one needed, and `dp[target]` becomes `true`.

**Explanation:**
1. If `total` is odd, return `false`. Otherwise `target = total / 2`.
2. Start with `dp[0] = true`, because taking nothing gives a sum of 0.
3. For each `num`, go through `j` from `target` **down to** `num`, and set `dp[j] = true` if `dp[j - num]` is `true`.
4. Going downward makes sure `dp[j - num]` is still from **before** this `num`, so each number is used at most once. Going upward would reuse it: with only one `3`, `dp[3]` becomes `true`, and then `dp[6]` wrongly becomes `true` from that same `3`.
5. The answer is `dp[target]`. Stop early once it's `true`.

Dry run on `nums = [1, 5, 11, 5]`, where `total = 22` and `target = 11`:

| `num` | Added to these sums (up to `target - num`) | Reachable sums after it |
|---|---|---|
| Start | | 0 |
| `1` | 0 | 0, 1 |
| `5` | 0, 1 | 0, 1, 5, 6 |
| `11` | 0 | 0, 1, 5, 6, **11** → return `true` |

At `11`, `dp[target - num]` is `dp[0]`, which is already `true`, so `dp[11]` becomes `true`. "The last number" means the last one **needed to reach `target`**, not the last in the array. Here it's `11`, and the final `5` is never looked at.

**Complexity:** **Time:** O(n × target) — each element goes through the array once | **Space:** O(target) — one array

**Code:**
```cpp
#include <vector>
#include <numeric>
using namespace std;

class Solution {
public:
    bool canPartition(vector<int>& nums) {
        int total = accumulate(nums.begin(), nums.end(), 0);
        if (total % 2 != 0) return false;        // can't split an odd total
        int target = total / 2;

        vector<bool> dp(target + 1, false);
        dp[0] = true;                            // take nothing

        for (int num : nums) {
            for (int j = target; j >= num; j--)  // downward: use num only once
                if (dp[j - num]) dp[j] = true;
            if (dp[target]) return true;
        }
        return false;
    }
};
```
