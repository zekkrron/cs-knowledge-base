---
tags: [dsa/ratta-sheet, status/draft]
created: 2026-08-05
---
# Stack and Queue

> [!abstract] Standard questions for stacks and queues — memorise the patterns, don't reinvent during interviews.

## Largest Rectangle in a Histogram (Striver A2Z, Stack n Queue, Monotonic)

**Problem Statement:** Given an array of integers `heights` representing a histogram where the width of each bar is 1, return the area of the largest rectangle that can be formed within the bounds of the histogram.

### Brute

For every bar, treat it as the minimum height. Expand left and right linearly until you hit a bar strictly smaller. Calculate area = height × width. Track the max.

**Time:** O(N²) | **Space:** O(1)

### Better (Two-Pass Stack)

Use a monotonic stack to precompute two arrays:
- `leftSmall[i]` — index of Previous Smaller Element
- `rightSmall[i]` — index of Next Smaller Element

Then one final pass: `area = heights[i] * (rightSmall[i] - leftSmall[i] - 1)`.

```cpp
int n = heights.size();
vector<int> leftSmall(n, -1);
vector<int> rightSmall(n, n);
stack<int> st;

// 1. Find Previous Smaller Element (leftSmall)
for (int i = 0; i < n; i++) {
    while (!st.empty() && heights[st.top()] >= heights[i]) {
        st.pop();
    }
    if (!st.empty()) leftSmall[i] = st.top();
    st.push(i);
}

while (!st.empty()) st.pop();

// 2. Find Next Smaller Element (rightSmall)
for (int i = n - 1; i >= 0; i--) {
    while (!st.empty() && heights[st.top()] >= heights[i]) {
        st.pop();
    }
    if (!st.empty()) rightSmall[i] = st.top();
    st.push(i);
}

// 3. Calculate Max Area
// maxArea = max(maxArea, heights[i] * (rightSmall[i] - leftSmall[i] - 1));
```

**Time:** O(N) | **Space:** O(N)

### Optimal (One-Pass Stack)

Combine  both passes into one. Maintain a stack of indices representing a strictly increasing sequence of heights.

- If current bar is shorter than stack top → current bar is the **NSE** for the top.
- Pop the top. After popping, the new stack top is the **PSE** for the popped element.
- Width = `i - stack.top() - 1` (or just `i` if stack is empty, meaning it extends to the start).
- Area = height × width. Update max.
- After the loop, flush remaining stack elements (their NSE is effectively index N).

```cpp
int largestRectangleArea(vector<int>& heights) {
    int n = heights.size();
    stack<int> st;
    int maxArea = 0;

    for (int i = 0; i <= n; i++) {
        int currentHeight = (i == n) ? 0 : heights[i];

        while (!st.empty() && currentHeight < heights[st.top()]) {
            int height = heights[st.top()];
            st.pop();
            int width = st.empty() ? i : i - st.top() - 1;
            maxArea = max(maxArea, height * width);
        }
        st.push(i);
    }
    return maxArea;
}
```

**Time:** O(N) | **Space:** O(N)

## Trapping Rainwater (Striver A2Z, Stack n Queue, Monotonic)

**Problem Statement:** Given an array of n non-negative integers `height` representing an elevation map where the width of each bar is 1, compute how much water it can trap after raining.

### Brute

Water trapped above any bar `i` is `min(leftMax, rightMax) - height[i]`. For every index, run a loop left to find `leftMax` and a loop right to find `rightMax`, then compute water.

**Time:** O(N²) | **Space:** O(1)

### Better (Prefix/Suffix Arrays)

Precompute `leftMax[]` and `rightMax[]` in two O(N) passes. Then a third pass computes `min(leftMax[i], rightMax[i]) - height[i]` for each index in O(1).

**Time:** O(N) | **Space:** O(N)

### Optimal (Two Pointers)

Track `leftMax` and `rightMax` dynamically with two pointers from both ends — eliminates the O(N) arrays. Always move the pointer at the smaller height.

**Why this works — the "stuck pointer" proof:**
- If `height[left] <= height[right]`: evaluate the left side. Since we always move the smaller side, `leftMax` is guaranteed to be ≤ the true right-side maximum — it can never be greater, because if it were, the left pointer would still be stuck on that peak while the right pointer moved instead. So `leftMax` is the real bottleneck here.
  - If it's a new peak (`height[left] >= leftMax`), update `leftMax`, no water trapped.
  - Otherwise, water trapped = `leftMax - height[left]`.
- If `height[left] > height[right]`: symmetric case. `rightMax` is guaranteed ≤ the true left maximum, so it's the bottleneck.
  - If new peak, update `rightMax`.
  - Otherwise, water trapped = `rightMax - height[right]`.

```cpp
int trap(vector<int>& height) {
    int n = height.size();
    if (n == 0) return 0;

    int left = 0, right = n - 1;
    int leftMax = 0, rightMax = 0;
    int trappedWater = 0;

    while (left < right) {
        if (height[left] <= height[right]) {
            if (height[left] >= leftMax) {
                leftMax = height[left];
            } else {
                trappedWater += leftMax - height[left];
            }
            left++;
        } else {
            if (height[right] >= rightMax) {
                rightMax = height[right];
            } else {
                trappedWater += rightMax - height[right];
            }
            right--;
        }
    }
    return trappedWater;
}
```

**Time:** O(N) | **Space:** O(1)

## Implement Min Stack (Striver A2Z, Stack n Queue, Learning)

**Problem Statement:** Design a stack that supports `push(val)`, `pop()`, `top()` and `getMin()`, where `getMin()` returns the smallest value currently in the stack. Every operation must take `O(1)` time. `pop`, `top` and `getMin` are only called on a non-empty stack. ([LC 155](https://leetcode.com/problems/min-stack/))

### Brute (Scan for the minimum)

**Intuition:** Use a normal stack, and look through every element whenever the minimum is asked for. It works, but `getMin()` is slow.

**Complexity:** **Time:** O(n) for `getMin()`, O(1) for the rest — the scan visits every element | **Space:** O(n) — the stack

**Code:**
```cpp
#include <vector>
#include <algorithm>
using namespace std;

class MinStack {
    vector<int> st;
public:
    void push(int val) { st.push_back(val); }
    void pop() { st.pop_back(); }
    int top() { return st.back(); }
    int getMin() { return *min_element(st.begin(), st.end()); }
};
```

### Better (Store the minimum with each element)

**Intuition:** One `min` variable isn't enough, because when the minimum is popped we don't know what the previous one was. So with every element, also store **the minimum of the stack at the time it was pushed**. Everything below an element stays the same until that element is popped, so its stored minimum is always correct. After a pop, the new top already holds the right minimum.

**Complexity:** **Time:** O(1) for every operation — only the top is touched | **Space:** O(2n) — two values per element

**Code:**
```cpp
#include <stack>
#include <algorithm>
using namespace std;

class MinStack {
    stack<pair<int, int>> st;   // {value, minimum up to here}
public:
    void push(int val) {
        int mn = st.empty() ? val : min(val, st.top().second);
        st.push({val, mn});
    }
    void pop() { st.pop(); }
    int top() { return st.top().first; }
    int getMin() { return st.top().second; }
};
```

### Optimal (One value per element, encode the old minimum)

**Intuition:** The minimum changes only when a new smaller value is pushed. So only at those moments do we need to remember the old minimum. We hide it inside the stack: instead of `val`, push `2 * val - mn`, where `mn` is the old minimum. The real value isn't lost, because it's now in `mn`.

**Explanation:**
1. **Push:** if the stack is empty, push `val` and set `mn = val`. If `val >= mn`, push it normally. If `val < mn`, push `2 * val - mn`, then set `mn = val`.
2. **How we recognise an encoded value:** since `val < mn`, `2 * val - mn` is always smaller than `val`, which is the new minimum. A normal value is never smaller than the minimum. So **anything on top that is smaller than `mn` is encoded**.
3. **Top:** if the top is encoded, the real value is `mn`. Otherwise it's the top itself.
4. **Pop:** if the top is encoded, the minimum is leaving, so get the old one back: `mn = 2 * mn - top`. Then pop.
5. Use `long long`, because `2 * val - mn` can go beyond the `int` range.

Dry run:

| Operation | Pushed or popped | Stack | `mn` |
|---|---|---|---|
| `push(5)` | 5 | 5 | 5 |
| `push(3)` | 2×3 − 5 = 1 | 5, 1 | 3 |
| `push(7)` | 7 | 5, 1, 7 | 3 |
| `push(1)` | 2×1 − 3 = −1 | 5, 1, 7, −1 | 1 |
| `pop()` | −1 < 1, so encoded: `mn` = 2×1 − (−1) = 3 | 5, 1, 7 | 3 |
| `pop()` | 7, normal | 5, 1 | 3 |
| `top()` | 1 < 3, so encoded: return `mn` = **3** | 5, 1 | 3 |

**Complexity:** **Time:** O(1) for every operation — only the top is touched | **Space:** O(n) — one value per element, plus `mn`

**Code:**
```cpp
#include <stack>
using namespace std;

class MinStack {
    stack<long long> st;
    long long mn;
public:
    void push(int val) {
        if (st.empty()) {
            st.push(val);
            mn = val;
        } else if (val >= mn) {
            st.push(val);
        } else {
            st.push(2LL * val - mn);     // hide the old minimum
            mn = val;
        }
    }
    void pop() {
        if (st.top() < mn)               // encoded: restore the old minimum
            mn = 2 * mn - st.top();
        st.pop();
    }
    int top() {
        return st.top() < mn ? mn : st.top();
    }
    int getMin() { return mn; }
};
```

In an interview, start with the **Better** version. It's simple and already `O(1)` for everything. Use the Optimal one if they ask you to avoid the extra value per element.
