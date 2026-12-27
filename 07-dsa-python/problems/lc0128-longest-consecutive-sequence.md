# LC 128: Longest Consecutive Sequence

> **In one line:** put all numbers in a set, and only start counting at numbers that **begin** a run (`x − 1` not in the set); each number then gets looked at a fixed number of times, so the whole thing is O(n).

**Pattern:** hash set + start-of-run check · **Difficulty:** medium · **Time:** O(n) · **Space:** O(n)

## 1. The problem

Return the length of the longest run of **consecutive integers** in `nums` (like 1, 2, 3, 4). The numbers can be in any order. The problem asks for an **O(n)** solution.

**Example:** `[100, 4, 200, 1, 3, 2]` → **4** (the run 1, 2, 3, 4)

**Constraints:** `0 <= n <= 10^5`, `-10^9 <= nums[i] <= 10^9`

## 2. Read the constraints first

| Constraint | What it tells you |
|---|---|
| n ≤ 10⁵ | O(n²) = 10¹⁰: too slow. O(n log n) (sorting) fits, but the problem **explicitly asks for O(n)** |
| n can be 0 | `[]` → 0: test it |
| Values ±10⁹ | Range of 2 × 10⁹: can't use an array indexed by value. Use a **hash set** |
| Duplicates allowed | `[1, 2, 0, 1]` → 3: duplicates must not break the count |

Good clarifying questions: "Can there be duplicates? Negative numbers? Is an empty list possible?"

## 3. Simpler approaches

**Brute force:** for each number, count up `x+1, x+2, …` by searching the **list** each time. Each search is O(n), so O(n²) or worse.

**Sorting:** sort, then walk once counting runs (skip duplicates, reset when a gap appears). **O(n log n)**. A correct and reasonable answer, but not the O(n) the problem asks for.

## 4. The key insight

Two ideas together:

1. **A set makes "is `x + 1` here?" an O(1) question.**
2. **Only count from the start of a run.** A number `x` starts a run exactly when `x − 1` is **not** in the set. Counting from 3 in the run 1, 2, 3, 4 would just repeat work already done from 1.

**Analogy:** finding the longest chain of houses with consecutive door numbers. You only start walking at a house whose left neighbour (number − 1) doesn't exist. From there, walk right while the next number exists. No house is walked past twice.

## 5. The optimal approach, step by step

1. `s = set(nums)` (built **first**, in one go).
2. `best = 0`.
3. For each `x` in **`s`** (the set, not the list):
   1. If `x − 1` is in `s`: skip, because `x` isn't a run start.
   2. Otherwise count: `length = 1`; while `x + length` is in `s`: `length += 1`.
   3. `best = max(best, length)`.
4. Return `best`.

## 6. Why it's correct, and why it's O(n)

- **Correct:** every run has exactly one start (its smallest number). We count every run from its start, so we see every run's full length.
- **O(n), even with a `while` inside a `for`:** a number is touched by the **outer loop once**, and by an **inner `while` at most once**, as part of the single run it belongs to (only that run's start walks over it). So the total work is at most about 2n set lookups: **each number is visited at most twice**.
- **Why loop over the set, not the list:** with duplicates like `[1, 1, 1, …, 2, 3, …]`, looping over the list would start the same run once **per copy** of its start, which can become O(n²).

## 7. Hand trace

`nums = [100, 4, 200, 1, 3, 2]` → `s = {100, 4, 200, 1, 3, 2}`

| x | x − 1 in s? | Action | Run counted | best |
|---|---|---|---|---|
| 100 | 99: no | count: 101? no | 1 | 1 |
| 4 | 3: **yes** | skip | – | 1 |
| 200 | 199: no | count: 201? no | 1 | 1 |
| 1 | 0: no | count: 2 ✓, 3 ✓, 4 ✓, 5? no | **4** | 4 |
| 3 | 2: yes | skip | – | 4 |
| 2 | 1: yes | skip | – | 4 |

Only 3 runs are walked, and 4, 3, 2 are each touched once by the walk from 1.

## 8. Code

```python
def longest_consecutive(nums):
    s = set(nums)                      # build first: O(n)
    best = 0
    for x in s:                        # over the set: each value once
        if x - 1 not in s:             # x starts a run
            length = 1
            while x + length in s:
                length += 1
            best = max(best, length)
    return best
```

## 9. Complexity

- **Time O(n):** building the set is O(n); each number is visited at most twice (once by the `for`, at most once inside a run's `while`), each visit an O(1) set lookup.
- **Space O(n):** the set holds every distinct number.

**Measured** (n = 10⁵): **0.014 s** for random values, 0.010 s for one run of 10⁵. Sorting the same list alone took 0.011 s: Python's sort runs in C, so O(n log n) is just as fast in practice here. In an interview, still give the O(n) set version, because that's what the problem asks for, and mention sorting as the simpler alternative.

## 10. Edge cases and common bugs

| Test | Expected | Why |
|---|---|---|
| `[]` | 0 | Empty input |
| `[100, 4, 200, 1, 3, 2]` | 4 | Basic |
| `[0, 3, 7, 2, 5, 8, 4, 6, 0, 1]` | 9 | Long run with a duplicate 0 |
| `[1, 2, 0, 1]` | 3 | Duplicates inside a run |
| `[-1, 0, 1]` | 3 | Negatives |

| Bug | What happens |
|---|---|
| Checking `x + 1 in nums` (the **list**) | Each check is O(n): O(n²) total |
| Searching the list, or rebuilding the set, inside the loop | Each step costs O(n): O(n²) total. Build the set **once, first** |
| No start-of-run check | Counts every run from every member: O(n²) on one long run |
| Looping over the list instead of the set | Repeated starts with duplicates |
| Starting `length = 0` instead of 1 | Every run comes out one short: a single number is a run of length 1 |

## 11. Follow-ups

- **"Why is a for with a while inside still O(n)?"** Count the **total** work, not loops × loops: each number is visited at most twice. See [Nested loops that are not n²](../time-complexity-big-o.md).
- **Mirror version:** start at run **ends** (`x + 1` not in set) and count **down**. Equally valid.
- **Data engineering link:** consecutive runs are the **gaps-and-islands** pattern in SQL (`value − ROW_NUMBER()` gives one group per run), for example login streaks.

## 12. Say it in the interview (about 30 seconds)

<details><summary>Spoken answer</summary>

"Sorting would give O(n log n), but the problem asks for O(n). I put everything in a set so membership is O(1). Then I only count from numbers that start a run, meaning x minus 1 isn't in the set, and walk up while x plus length is in the set. Each number is touched at most twice, once by the outer loop and once inside its own run's walk, so it's O(n) time even though there's a while inside the for, and O(n) space for the set. I loop over the set so duplicates don't restart the same run."
</details>

## 13. Remember

- Set first; count only from run **starts** (`x − 1 not in s`).
- Loop over the **set**, not the list.
- Each number visited at most twice → **O(n)**, O(n) space.
- Sorting is the O(n log n) fallback; say both.
