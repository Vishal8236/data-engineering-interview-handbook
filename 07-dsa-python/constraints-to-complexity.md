# Reading constraints: from n to the right time complexity

> **In one line:** put the largest n from the constraints into each complexity, count the steps, and keep only the ones under about **10 million steps in Python** (about 100 million in C++/Java). That tells you the target complexity **before** you think of a solution.

## Why should I care?

- It stops you wasting interview time on an approach that can never pass.
- It also tells you when you **don't** need to optimise: if O(n²) fits, a simple solution is the right answer.
- Saying it out loud at the start ("n is 10⁵, so O(n²) is 10¹⁰ steps, too slow; I'm aiming for O(n log n) or better") shows the interviewer you think about scale first. That is exactly what a Data Engineer does with a 1 TB table.

New to Big-O itself? Read [Time complexity and Big-O](time-complexity-big-o.md) first. This page is about **using** it.

## Words used on this page

| Word | Meaning |
|---|---|
| **Constraints** | The limits printed under a problem, like `1 <= n <= 10^5` |
| **n** | The size of the input, usually the length of the list |
| **Step** | One small piece of work: a comparison, an addition, reading `nums[i]` |
| **Step budget** | Roughly how many steps fit in the time limit (1 to 2 seconds) |
| **TLE** | "Time Limit Exceeded": the answer may be right, but it was too slow |
| **log n** | How many times you can cut n in half until you reach 1 (always base 2 in coding) |

## The idea (no jargon)

**Planning food for a party.** Before you decide *how* to cook, you ask *how many guests*.
- 10 guests: cook at home, any recipe works.
- 500 guests: you need a bigger kitchen and a simpler menu.
- 10,000 guests: home cooking is impossible; you need a caterer with a different process.

The constraints are the guest count. They tell you which "process" (complexity) can possibly work before you look at any recipe (algorithm).

## Step by step

### 1. What a complexity actually counts

Big-O counts **how many times the innermost line runs**.

```python
for i in range(n):          # runs n times
    for j in range(n):      # for EACH i, runs n times
        do_something()      # runs n × n = n² times in total
```

With n = 4, `do_something()` runs 4 × 4 = **16** times. Now grow n:

| n | One loop, O(n) | Two nested loops, O(n²) |
|---|---|---|
| 10 | 10 | 100 |
| 1,000 | 1,000 | 1,000,000 |
| 100,000 | 100,000 | 10,000,000,000 |

When n becomes 100× bigger, one loop does 100× more work, but two nested loops do **10,000× more**.

### 2. The step budget: how fast is a computer?

Measured on a laptop with the simplest possible Python loop (`c += 1`):

```
   100,000 steps: 0.003 s
 1,000,000 steps: 0.025 s
10,000,000 steps: 0.235 s      ← 10 million simple steps ≈ a quarter of a second
```

Real code does more per step (list reads, comparisons, `min()`), so plan for about **5 to 10 million real steps per second in Python**. C++ and Java do roughly 10 times more.

| Language | Safe budget for a 1–2 s limit |
|---|---|
| Python | about **10⁷** (10 million) steps |
| C++ / Java | about **10⁸** (100 million) steps |

Measure your own machine:

```python
import time
for k in (10**5, 10**6, 10**7):
    t = time.perf_counter(); c = 0
    for _ in range(k):
        c += 1
    print(f"{k:>12,} steps: {time.perf_counter() - t:.3f} s")
```

### 3. The method: put n in, count, compare

Example: **Container With Most Water (LeetCode 11)**, with `2 <= n <= 10^5`.

**Brute force** checks every pair of lines: two nested loops, about n² steps.
1. Put n in: 100,000 × 100,000 = **10,000,000,000** (10 billion) steps.
2. Convert to time: 10,000,000,000 ÷ 10,000,000 per second = **1,000 seconds ≈ 17 minutes**.
3. Compare: the limit is about 2 seconds. **TLE.**

**An O(n) solution** (one pass): 100,000 steps, about **0.01 seconds**. Passes easily.

So before thinking of any idea, you already know LC 11 needs **O(n) or O(n log n)**.

### 4. Counting log n and n log n

**log n: count the halvings.** With n = 16:

```
16 → 8 → 4 → 2 → 1      4 halvings  →  log₂(16) = 4
```

Everyday version: guess a number from 1 to 100, and I say "higher" or "lower". Always guess the middle:

```
100 → 50 → 25 → 13 → 7 → 4 → 2 → 1      about 7 guesses  →  log₂(100) ≈ 7
```

That is **binary search**. A loop that **doubles** a counter (`i = i * 2`) runs the same number of times: doubling up from 1 to n takes as many steps as halving n down to 1.

You never need a calculator. Remember three anchors:

| n | log₂ n (about) | Why |
|---|---|---|
| 1,000 (10³) | **10** | 2¹⁰ = 1,024 |
| 1,000,000 (10⁶) | **20** | 2²⁰ ≈ 1 million |
| 1,000,000,000 (10⁹) | **30** | 2³⁰ ≈ 1 billion |
| 100,000 (10⁵) | **17** | between the 10³ and 10⁶ anchors |

Each "× 1,000" in n adds only **10** to log n.

**n log n: about log n work for each of the n items.** The everyday case is **sorting**: Python's `sort()` is O(n log n).

- n = 100,000: 100,000 × 17 = **1.7 million** steps. Fine.
- n = 1,000,000: 1,000,000 × 20 = **20 million** steps. A Python loop doing 20 million steps would take about 2 seconds, but `sort()` runs in C inside Python, so sorting a million numbers measured just **0.14 s** on a laptop.

**All of them at n = 100,000:**

| Complexity | Steps | Python time (about 10M/s) | Passes? |
|---|---|---|---|
| O(log n) | 17 | instant | ✅ |
| O(n) | 100,000 | 0.01 s | ✅ |
| O(n log n) | 1,700,000 | 0.17 s | ✅ |
| O(n²) | 10,000,000,000 | about 17 minutes | ❌ |

n log n is only about **17× slower** than n here. n² is **100,000× slower**. That's why "sort first, then one pass" is a common winning pattern for big n, and two nested loops are not.

### 5. The cheat sheet is the same sum, done backwards

Ask: "how big can n be before I hit about 10 million steps?"

| Complexity | Solve: steps ≈ 10,000,000 | Largest safe n |
|---|---|---|
| O(n) | n = 10,000,000 | about 10⁶ – 10⁷ |
| O(n log n) | n × log n = 10,000,000 → n ≈ 500,000 | about 10⁵ – 10⁶ |
| O(n²) | n × n = 10,000,000 → n ≈ **3,000** | about 3,000 – 5,000 |
| O(n³) | n × n × n = 10,000,000 → n ≈ **200** | about 200 – 500 |

### 6. Read every constraint line, not just n

Each line is a clue. For LC 11:

| Constraint | What it tells you |
|---|---|
| `2 <= n` | There are always 2 lines: no empty-input check needed |
| `0 <= height[i]` | Heights can be **0**: test `[0, 0]` (answer 0) |
| `height[i] <= 10^4` and `n <= 10^5` | Largest answer is 10⁴ × 10⁵ = 10⁹. It fits a 32-bit int in Java/C++ (max ≈ 2.1 × 10⁹). Python has no limit, but say you checked |

Other common clues:
- **A small value range** (for example `0 <= nums[i] <= 100`) lets you count values in an array of size 101 instead of sorting: O(n + k).
- **"The array is sorted"** hints at two pointers or binary search.
- **n ≤ 20** hints at trying every subset (2²⁰ ≈ 1 million).

## In code: recognise the shapes

```python
# O(log n): the search range halves every step
lo, hi = 0, len(nums) - 1
while lo <= hi:
    mid = (lo + hi) // 2
    if nums[mid] < target:
        lo = mid + 1
    else:
        hi = mid - 1

# O(n log n): sort, then one pass
nums.sort()            # n log n
for x in nums:         # + n
    ...                # total: n log n (the bigger term wins)

# O(n²): every pair
for i in range(n):
    for j in range(i + 1, n):
        ...
```

## Worked examples

| Problem constraint | Count | Verdict |
|---|---|---|
| **3Sum (LC 15)**, n ≤ 3,000 | O(n³) = 2.7 × 10¹⁰ ❌. O(n²) = 9 × 10⁶ ✅ | Target **O(n²)**: sort + two pointers. Measured: n = 3,000 took about 2 s in Python, right at the edge, as the sum predicts |
| n ≤ 2,000 | O(n²) = 4 × 10⁶ | ✅ About 0.4 to 0.8 s in Python. No need to optimise further |
| n ≤ 10⁵ | O(n²) = 10¹⁰ ❌. O(n log n) = 1.7 × 10⁶ ✅ | Target **O(n)** or **O(n log n)**: hashmap, two pointers, sliding window, sort |
| n ≤ 20 | O(2ⁿ) = 2²⁰ ≈ 10⁶ | ✅ Trying every subset (backtracking) is allowed |
| n ≤ 10⁹ | Even O(n) = 10⁹ ❌ | Target **O(log n)** or **O(1)**: binary search or a formula |

## When it goes wrong

- **Forgetting Python is slower.** A solution with 5 × 10⁷ steps may pass in C++ and TLE in Python. Use the 10⁷ budget for Python.
- **Hidden loops.** `if x in my_list:` inside a loop is a second loop. One `for` plus `in list` is O(n²), not O(n). Use a set.
- **Near the boundary, constants matter.** 3Sum at n = 3,000 is "allowed" O(n²), yet took about 2 s in Python because each step does several operations. Big-O picks the shape; the constant decides how close to the edge you are.
- **Many test cases.** If a problem says "up to 10⁴ test cases, sum of n ≤ 10⁵", budget against the **sum**, not one n.
- **The output can be big.** 3Sum can return thousands of triplets. Space is "O(1) extra, not counting the output".

## Compare with: n → target complexity

| If n is at most… | Highest complexity that passes | Typical approach |
|---|---|---|
| 10 – 12 | O(n!) | Try every ordering (permutations) |
| 20 – 25 | O(2ⁿ) | Try every subset (backtracking) |
| 200 – 500 | O(n³) | Three nested loops |
| 3,000 – 5,000 | O(n²) | Two nested loops; or sort + two pointers inside one loop |
| 10⁵ – 10⁶ | O(n log n) or O(n) | Sorting, hashmap, two pointers, sliding window |
| 10⁹ or more | O(log n) or O(1) | Binary search, a math formula |

## Interview questions

<details>
<summary>1. A problem says n ≤ 2,000. Would an O(n²) solution pass in Python?</summary>

Yes. 2,000 × 2,000 = 4 million steps, under the ~10 million Python budget, so about 0.4 to 0.8 seconds. Say: "n² is 4 × 10⁶, that fits, so I'll keep the simple solution."
</details>

<details>
<summary>2. You sort 1,000,000 numbers. About how many steps is that?</summary>

n log n = 10⁶ × 20 (the 10⁶ anchor) = **2 × 10⁷**, 20 million steps. Fine in practice: Python's built-in sort runs in C, and sorting a million numbers takes about 0.15 s.
</details>

<details>
<summary>3. n ≤ 10⁵. What complexity do you aim for, and why?</summary>

O(n) or O(n log n). O(n²) would be 10¹⁰ steps, about 1,000 seconds in Python at 10⁷ steps/s, so TLE. O(n log n) is about 1.7 × 10⁶ steps.
</details>

<details>
<summary>4. Why is O(log n) almost as good as O(1)?</summary>

log₂ of a billion is only about 30. Doubling the input adds just **one** step. This is why a database B-tree index lookup (O(log n)) is fast and a full table scan (O(n)) is slow.
</details>

<details>
<summary>5. The constraints say n ≤ 20. What does that hint?</summary>

That an exponential approach is allowed: 2²⁰ ≈ 1 million subsets. The problem probably expects backtracking or bitmasks, not a clever O(n) trick.
</details>

<details>
<summary>6. Your solution sorts (n log n) and then runs two nested loops (n²). What is the total?</summary>

O(n²). Costs that come one after another add up, and the bigger term wins: n log n + n² → O(n²). This is 3Sum.
</details>

## Remember

- **Budget:** about 10⁷ steps in Python, 10⁸ in C++/Java, for a 1–2 s limit.
- **Method:** put the largest n into each complexity, count, compare with the budget. Do it before designing anything.
- **log anchors:** 10³ → 10, 10⁶ → 20, 10⁹ → 30. n log n at 10⁵ ≈ 1.7 million.
- **Quick map:** n ≈ 3,000 → O(n²) is fine; n ≈ 10⁵ → need O(n log n) or O(n).
- **Say it out loud:** "n is ___, so ___ is ___ steps, so I'm aiming for ___."
