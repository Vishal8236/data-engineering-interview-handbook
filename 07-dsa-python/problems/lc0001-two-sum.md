# LC 1: Two Sum

> **In one line:** walk the list once; for each number, ask a hashmap "have I already seen `target − x`?" **before** storing `x` in it.

**Pattern:** hashmap of seen values · **Difficulty:** easy · **Time:** O(n) · **Space:** O(n)

## 1. The problem

Return the **indices** of the two numbers in `nums` that add up to `target`. There is exactly one answer, and you can't use the same element twice.

**Example:** `nums = [2, 7, 11, 15]`, `target = 9` → `[0, 1]` (2 + 7 = 9)

**Constraints:** `2 <= n <= 10^4`, `-10^9 <= nums[i], target <= 10^9`, exactly one valid answer.

## 2. Read the constraints first

| Constraint | What it tells you |
|---|---|
| n ≤ 10⁴ | O(n²) ≈ 5 × 10⁷ pair checks. Fine in C++, but at the edge in Python (**measured 2.2 s**). The follow-up asks for better: **target O(n)** |
| Values up to 10⁹ | Can't use an array indexed by value: use a **hashmap** |
| Exactly one answer | Return as soon as you find it |
| Return **indices** | Sorting would scramble the positions (see follow-ups) |

## 3. Brute force: every pair

```python
def two_sum_brute(nums, target):
    for i in range(len(nums)):
        for j in range(i + 1, len(nums)):     # j starts after i: no pair twice, no self-pair
            if nums[i] + nums[j] == target:
                return [i, j]
```

- **Time O(n²)**, space O(1). Measured at n = 10⁴: **2.2 s** in Python.

## 4. The key insight

For each number `x`, the partner you need is fixed: `need = target − x`. Instead of searching the list for it (O(n)), **remember every number you've passed** in a dict `{value: index}`. Looking up a dict is O(1).

**Analogy:** a dance where every pair must add to a number. Each new person asks the room, "is my exact partner already here?" If yes, done. If not, they write their name on the board and wait.

## 5. The optimal approach, step by step

1. `seen = {}` (value → index).
2. For each index `i` and value `x`:
   1. `need = target − x`.
   2. If `need` is in `seen`: return `[seen[need], i]`.
   3. Otherwise store `seen[x] = i`.

**Order matters:** check **first**, then store.

## 6. Why it's correct

- When we reach the second number of the answer pair, the first one is already in `seen` (it came earlier), so we find the pair at that moment.
- **Check before store** stops an element pairing with itself. With `[3, 2, 4]`, `target = 6`: at `x = 3`, `need = 3`. If we stored 3 first, we'd "find" 3 and return `[0, 0]`, using one element twice.
- It also handles **duplicate values** correctly: `[3, 3]`, `target = 6`. At i = 0, `seen` is empty, so we store `{3: 0}`. At i = 1, `need = 3` is in `seen` at index 0, giving `[0, 1]`. If you store first and then add an `!= i` guard to stop self-pairs, the second 3 overwrites the index (`{3: 1}`), the guard rejects it, and you return `None`.

## 7. Hand trace

`nums = [3, 2, 4]`, `target = 6`

| i | x | need = 6 − x | `need` in seen? | seen after |
|---|---|---|---|---|
| 0 | 3 | 3 | no ({} is empty) | {3: 0} |
| 1 | 2 | 4 | no | {3: 0, 2: 1} |
| 2 | 4 | 2 | **yes**, at index 1 | return **[1, 2]** |

## 8. Code

```python
def two_sum(nums, target):
    seen = {}                       # value -> index, only for numbers BEFORE i
    for i, x in enumerate(nums):
        need = target - x
        if need in seen:            # check first...
            return [seen[need], i]
        seen[x] = i                 # ...then store
```

No `seen[need] != i` check is needed: `seen` only holds earlier indices, so it can never be `i`.

## 9. Complexity

- **Time O(n):** one pass; each step does one dict lookup and one insert, both O(1) on average.
- **Space O(n):** in the worst case the dict holds almost every number.
- **Measured** at n = 10⁴: **0.001 s**, versus 2.2 s for brute force.

**Trade-off:** we spend O(n) memory to save O(n) time per lookup.

## 10. Edge cases and common bugs

| Test | Expected | Why |
|---|---|---|
| `[2, 7, 11, 15]`, 9 | `[0, 1]` | Basic |
| `[3, 2, 4]`, 6 | `[1, 2]` | Must not use 3 twice |
| `[3, 3]`, 6 | `[0, 1]` | Duplicate values |
| `[-1, -2, -3, -4, -5]`, -8 | `[2, 4]` | Negatives |

| Bug | What happens |
|---|---|
| **Store before check** | `[3, 2, 4]`, 6 returns `[0, 0]` (3 pairs with itself). Adding an `!= i` guard then breaks `[3, 3]` (returns `None`) |
| Two passes (fill the whole map, then search) | Works only with an extra `!= i` check, and does two passes when one is enough |
| `if seen[need]:` instead of `if need in seen:` | KeyError when missing, and index 0 looks "false" |
| Sorting first | Indices no longer match the original list |

## 11. Follow-ups

- **"Can you do it without extra memory?"** Sort pairs of `(value, original index)`, then two pointers: O(n log n) time, still O(n) for the pairs. Plain O(1)-space only works if the input is **already sorted**: that's Two Sum II (LC 167).
- **"What if there are many answers?"** Collect them all instead of returning; watch duplicate pairs.
- **Related:** [3Sum](lc0015-3sum.md) (fix one number, then Two Sum II on the rest), Two Sum II (LC 167).

## 12. Say it in the interview (about 30 seconds)

<details><summary>Spoken answer</summary>

"Brute force checks every pair, O(n²). Better: for each number, the partner I need is target minus it, so I keep a dict from value to index of everything I've already passed. For each element I check the dict first, and only then store the current number. That order stops an element from pairing with itself and handles duplicates like [3, 3]. One pass with O(1) lookups: O(n) time, O(n) space."
</details>

## 13. Remember

- `need = target − x`; dict of **earlier** values → index.
- **Check, then store.**
- O(n) time, O(n) space: memory traded for speed.
- Sorting loses indices; sorted input → two pointers (LC 167).
