---
tags: [dsa/ratta-sheet, status/draft]
created: 2026-08-05
---
# Sliding Window

> [!abstract] Standard questions for sliding window / two pointer — memorise the patterns, don't reinvent during interviews.

## Minimum Window Substring (Striver A2Z, Sliding, Hard)

**Problem Statement:** Given two strings s and t, return the minimum window substring of s such that every character in t (including duplicates) is included in the window. If there is no such substring, return the empty string "".

### Brute

Intuition: Generate every possible substring of s. For each substring, count its characters and check if it contains all the characters required by t. Keep track of the minimum length among all valid substrings.

Complexity: Time: O(N^3) | Space: O(1)

### Better

Intuition: Instead of checking all substrings from scratch, fix the starting point i and expand a right pointer j. Increment character counts dynamically as j moves, stopping as soon as the substring from i to j satisfies the condition, recording its length, and then moving i to the next starting position.

Complexity: Time: O(N^2) | Space: O(1)

### Optimal (Sliding Window using standard Template)

Intuition: Use the standard sliding window template with head and tail pointers. We expand the head to "eat" elements as long as our window is invalid (missing required characters). Once valid, we record the minimum window size, and then shrink by moving the tail forward to check for smaller valid windows.

Explanation:

Frequency Map & Required Count: We map the characters of string t to a frequency array. We keep a required integer representing the total count of characters we still need to match.

Expand the Window (Inner While): Unlike max-window problems that expand while valid, here we expand while invalid (required > 0). We keep eating elements until the window is finally satisfied. Because the loop breaks the exact moment the required condition is met, head rests precisely on the final boundary element that made the window valid. This is why the length formula remains exactly head - tail + 1 without needing any offsets.
- We increment head and insert s[head] into our current window data structure.
- If map[s[head]] > 0, it means we just swallowed a character we actually need, so we decrement required.
- We unconditionally decrement map[s[head]].

Update Answer: Once the inner loop breaks, we check if required == 0 (which confirms the window broke because it became valid, not because it reached the end of the string). If valid, we update minLen and startIndex.

Shrink the Window (Else block): We move the tail pointer forward.
- To remove s[tail] from our window, we increment its value in the map.
- If its value becomes > 0, it means we just lost a character that was crucial for string t, so we must increment required back up.
- Increment tail and repeat the entire process.

Complexity: Time: O(N + M) | Space: O(1) (Array size is fixed to 256)

Coding Implementation:

```cpp
#include <string>
#include <vector>
#include <climits>

using namespace std;

class Solution {
public:
    string minWindow(string s, string t) {
        if (s.empty() || t.empty()) return "";
        
        vector<int> map(256, 0);
        for (char c : t) {
            map[c]++;
        }
        
        int n = s.length();
        int tail = 0, head = -1;
        int required = t.size();
        
        int minLen = INT_MAX;
        int startIndex = -1;
        
        // for every start
        while (tail < n) {
            
            // eat as many elements as possible till its valid (in this case, until required == 0)
            while (head + 1 < n && required > 0) {
                head++;
                // insert ds(head)
                if (map[s[head]] > 0) {
                    required--;
                }
                map[s[head]]--;
            }
            
            // update the answer for current start
            if (required == 0) {
                if (head - tail + 1 < minLen) {
                    minLen = head - tail + 1;
                    startIndex = tail;
                }
            }
            
            // move start one step forward
            if (tail > head) {
                tail++;
                head = tail - 1;
            } else {
                // erase from ds(tail)
                map[s[tail]]++;
                if (map[s[tail]] > 0) {
                    required++;
                }
                tail++;
            }
        }
        
        return startIndex == -1 ? "" : s.substr(startIndex, minLen);
    }
};
```

## Longest Substring Without Repeating Characters (Striver A2Z, Sliding, Medium)

**Problem Statement:** Given a string `s`, return the length of the longest substring (contiguous) that has no repeated characters. For `s = "abcabcbb"` the answer is 3 (`"abc"`).

### Brute (Every start, extend until a repeat)

**Intuition:** Try every start index `i`. From there, keep extending the end `j` while the characters seen so far are all different, tracking them in a seen array. The first repeat ends every substring that starts at `i`, so stop and move to the next start.

**Complexity:** **Time:** O(n²) — every start can extend up to `n` characters | **Space:** O(k) — at most `k` distinct characters (256 for ASCII)

**Code:**
```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
public:
    int lengthOfLongestSubstring(string s) {
        int n = s.size(), best = 0;
        for (int i = 0; i < n; i++) {
            vector<bool> seen(256, false);
            for (int j = i; j < n; j++) {
                if (seen[(unsigned char)s[j]]) break;   // first repeat: no longer substring from i
                seen[(unsigned char)s[j]] = true;
                best = max(best, j - i + 1);
            }
        }
        return best;
    }
};
```

### Better

Same as Optimal / not applicable. The brute restarts from scratch at every start; the sliding window keeps the work already done, and nothing sits usefully between the two.

### Optimal (Sliding Window, tail/head template)

**Intuition:** If `[tail, head]` has no repeats, so does every smaller window inside it. So the window never needs to restart: for each start `tail`, eat characters into the window as long as the next one isn't already inside, record the length, then drop `s[tail]` and move the start forward. `head` never moves back, so each character is eaten once and erased once.

**Explanation:**
1. `freq[c]` counts how many times `c` is in the window `[tail, head]`. Start with `tail = 0`, `head = -1` (empty window).
2. **Eat (inner while):** while `head + 1 < n` and `freq[s[head + 1]] == 0`, move `head` forward and add `s[head]` to `freq`. The loop stops just before the first character that would repeat, so the window is valid and `head - tail + 1` is its length.
3. **Update the answer** for this start: `best = max(best, head - tail + 1)`.
4. **Move the start forward:** if the window is empty (`tail > head`), move both: `tail++`, `head = tail - 1`. Otherwise erase `s[tail]` from `freq` and `tail++`.
5. Return `best`.

Dry run on `"abcabcbb"` (window after eating):

| tail | head | window | why eating stopped | best |
|---|---|---|---|---|
| 0 | 2 | abc | next `a` is inside | 3 |
| 1 | 3 | bca | next `b` is inside | 3 |
| 2 | 4 | cab | next `c` is inside | 3 |
| 3 | 5 | abc | next `b` is inside | 3 |
| 4 | 5 | bc | next `b` is inside | 3 |
| 5 | 6 | cb | next `b` is inside | 3 |
| 6 | 6 | b | next `b` is inside | 3 |
| 7 | 7 | b | end of string | 3 |

Answer: 3. Here an empty window can always eat one character, so the `tail > head` branch never runs; it stays because it is part of the template.

**Complexity:** **Time:** O(2n) = O(n) — `head` and `tail` each move at most `n` times | **Space:** O(k) — the frequency array (256 for ASCII)

**Code:**
```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
public:
    int lengthOfLongestSubstring(string s) {
        int n = s.size();
        vector<int> freq(256, 0);
        int tail = 0, head = -1, best = 0;

        // for every start
        while (tail < n) {

            // eat as many elements as possible while the window stays valid (no repeats)
            while (head + 1 < n && freq[(unsigned char)s[head + 1]] == 0) {
                head++;
                // insert ds(head)
                freq[(unsigned char)s[head]]++;
            }

            // update the answer for current start
            best = max(best, head - tail + 1);

            // move start one step forward
            if (tail > head) {
                tail++;
                head = tail - 1;
            } else {
                // erase from ds(tail)
                freq[(unsigned char)s[tail]]--;
                tail++;
            }
        }

        return best;
    }
};
```
