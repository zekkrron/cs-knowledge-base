---
tags: [dsa/prompt, status/done]
created: 2026-12-14
---
# Ratta Sheet Answer Format

This is the single source of truth for how a Ratta Sheet answer is written. The workflow:

1. Paste the prompt below into Gemini, followed by the question.
2. Iterate with Gemini until the answer is correct.
3. Paste the final answer into `temp.md` and ask the agent to add it. The agent transcribes it **as is** (see *Vault Formatting Rules* below).

### Prompt for Gemini (copy everything inside the box)

````text
Answer the DSA question at the end in this Markdown format. Keep this formatting (not format) really clean and readable. Use C++ for all code.

## [Exact Question Name as pasted] ([Source, e.g. Striver A2Z, Array, Medium])

**Problem Statement:** [the problem in 1–4 sentences, with the input/output names used in the code]

### Brute ([approach name])

**Intuition:** [why this approach works, in plain words, 2–5 sentences]

**Explanation:** [ONLY if needed for this approach: numbered steps of the algorithm]

**Complexity:** **Time:** O(...) — [one-line reason] | **Space:** O(...) — [one-line reason]

**Code:**
```cpp
<complete LeetCode-style C++ solution: includes, using namespace std, class Solution>
```

### Better (<approach name>)

<same four parts as Brute. Explanation only if needed.>

### Optimal (<approach name>)

**Intuition:** <the key insight that makes this optimal>

**Explanation:** <ALWAYS present here: numbered steps, plus a short dry run on a small example>

**Complexity:** **Time:** O(...) — <reason> | **Space:** O(...) — <reason>

**Code:**
```cpp
<complete C++ solution with short comments>
```

Rules:
- Keep the headings, their order and the bold labels exactly as above.
- If there is no meaningful Better approach, write "### Better" followed by "Same as Optimal / not applicable" and one sentence why.
- Explanation is supposed to not just explain the approach but also keep the important points that user discussed and during the discussion thought were important.
- Explanation is mandatory for Optimal; for Brute and Better include it only when asked.
- Use `backticks` for variable names and complexities inside sentences.
- No text before the first heading or after the last code block.

Question:
````

### Vivek Gupta style for Sliding Window and Binary Search

Answers to Sliding Window, Two Pointers and Binary Search questions use the templates from Vivek Gupta's course ([[DSA/maang.in/README|maang.in]]) for the Optimal solution, so every answer in these topics reads the same way. Add this to the Gemini prompt's rules for those questions.

- **Sliding Window and Two Pointers:** the `tail` / `head` template, as in *Minimum Window Substring* in `Answers/Sliding Window/Sliding Window 1.md`. The window is `[tail, head]`, starting with `head = -1`. For every start, eat as many elements as possible while the window stays valid, update the answer, then move the start one step forward.

```cpp
int tail = 0, head = -1;
while (tail < n) {                              // for every start
    while (head + 1 < n && /* can eat a[head + 1] */) {
        head++;
        // insert ds(head)
    }
    // update the answer for the current start
    if (tail > head) {                          // empty window: move both
        tail++;
        head = tail - 1;
    } else {
        // erase ds(tail)
        tail++;
    }
}
```

- **Binary Search:** a separate predicate `check(mid)` that is monotone over the search space (false … false true … true), with `lo <= hi`, `ans` saved when `check(mid)` is true, and `mid ± 1` on both sides. This is the loop from his lecture code. It finds the **first true**; to find the **last true** (predicate true … true false … false), save `ans` and move `lo = mid + 1` instead.

```cpp
lli lo = /* smallest possible answer */, hi = /* largest possible answer */;
lli ans = hi;                  // default when nothing smaller passes
while (lo <= hi) {
    lli mid = (lo + hi) / 2;
    if (check(mid)) {          // mid works: save it, look for a smaller one
        ans = mid;
        hi = mid - 1;
    } else {
        lo = mid + 1;
    }
}
```

- **Binary Search on doubles:** a fixed 100 iterations instead of `lo <= hi`, moving `lo = mid` or `hi = mid`, as in *Minimize Max distance to Gas Station* in `Answers/Binary Search/Binary Search 1.md`.

### Vault Formatting Rules (for the agent, not for Gemini)

When adding a pasted answer to an answer file in `Answers/`:

- **Do not reword** the explanation text. The words stay exactly as given.
- **Do impose the structure and formatting** if the paste is missing it:
    + `##` for the question, `###` for Brute / Better / Optimal.
    + Bold labels on their own paragraph: `**Problem Statement:**`, `**Intuition:**`, `**Explanation:**`, `**Complexity:**`, `**Code:**`.
    + Complexity on one line as `**Time:** … | **Space:** …`.
    + Code in a ` ```cpp ` block.
    + Numbered lists for algorithm steps that were written as run-on sentences or plain line breaks.
- Missing parts stay missing (don't invent an Intuition Gemini didn't write); note the gap at the end of the question as `> [!question] Missing: Explanation for Optimal`.
- File placement: `Answers/<Topic>/<Topic> N.md`, with the topic folder taken from the section mapping in [[Ratta Sheet]]. Append to the latest file; start `<Topic> N+1.md` once it holds 20 questions. Never reorder questions or move them between files.
- Then link the answer from its row in [[Ratta Sheet]] and tick the row.

> [!warning] Existing answers need a formatting pass
> Many answers already in `Answers/` have the right headings but no bold `Intuition` / `Explanation` / `Complexity` labels, so the parts run together. They should be reformatted to the rules above, without changing any wording. Not done yet; ask for it per section (e.g. "reformat Answers Arrays").
