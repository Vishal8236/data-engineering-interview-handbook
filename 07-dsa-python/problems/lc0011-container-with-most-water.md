# LC 11: Container With Most Water

> **In one line:** start with the widest container (one pointer at each end), and always move the pointer at the **shorter** line inward, because the shorter line can never do better with a narrower width.

**Pattern:** two pointers from both ends · **Difficulty:** medium · **Time:** O(n) · **Space:** O(1)

## 1. The problem

`height[i]` is the height of a vertical line at position `i`. Pick **two** lines. With the ground, they form a container. Return the **most water** a container can hold.

```
water between lines i and j  =  min(height[i], height[j]) × (j − i)
                                 └── the shorter line ──┘   └ width ┘
```

The water level can't go above the **shorter** line, or it spills over.

**Example:** `height = [1, 8, 6, 2, 5, 4, 8, 3, 7]` → **49**
Lines at position 1 (height 8) and position 8 (height 7): min(8, 7) × (8 − 1) = 7 × 7 = **49**.

**Constraints:** `2 <= n <= 10^5`, `0 <= height[i] <= 10^4`

## 2. Read the constraints first

| Constraint | What it tells you |
|---|---|
| n ≤ 10⁵ | O(n²) = 10¹⁰ steps, about 1,000× over the ~10⁷ Python budget (≈ 17 minutes). **Target: O(n) or O(n log n)** |
| n ≥ 2 | There's always at least one container: no empty-input check |
| height can be 0 | Test `[0, 0]` → 0 |
| height ≤ 10⁴, n ≤ 10⁵ | Largest answer = 10⁴ × 10⁵ = 10⁹: fits a 32-bit int in Java/C++ |

How to do this count: [Reading constraints](../constraints-to-complexity.md).

## 3. Brute force: check every pair

```python
def max_area_brute(height):
    best = 0
    for i in range(len(height)):
        for j in range(i + 1, len(height)):
            best = max(best, min(height[i], height[j]) * (j - i))
    return best
```

- **Time O(n²):** about n²/2 pairs. **Space O(1).**
- **Verdict:** correct, but TLE at n = 10⁵. Useful as a checker for small random tests.

## 4. The key insight

Start with the **widest** container: `left = 0`, `right = n − 1`. Every move after that makes the width **smaller by 1**. So the only way to find more water is a **taller** limiting line.

Which pointer should move?

**Analogy:** two people hold the ends of a rope, and the water level is set by the **shorter** person. If the taller person steps inward, the level still can't rise above the shorter one, and the rope got shorter: strictly worse. Only replacing the **shorter** person gives any chance of a higher level.

## 5. The optimal approach, step by step

1. `left = 0`, `right = n − 1`, `best = 0`.
2. While `left < right`:
   1. `area = min(height[left], height[right]) × (right − left)`
   2. `best = max(best, area)`
   3. Move the pointer at the **shorter** line inward. On a **tie**, move either one.
3. Return `best`.

## 6. Why it's correct (why skipping pairs is safe)

Say `height[left] = 3` is shorter than `height[right] = 8`, and the width is 6. Current area = min(3, 8) × 6 = **18**.

Moving `left` skips the pairs **(left, right−1), (left, right−2), …**: line `left` with every line in between. For each of them:

- **Width is smaller** than 6 (the right end is further left).
- **Height is at most 3**, because `min(3, anything) ≤ 3`, however tall the other line is.
- So area < 3 × 6 = **18**, which we've already counted.

None can win, so line `left` is finished: drop it.

**Why moving the taller line is wrong:** it would skip pairs that use *other* lines, which might be taller than 3. Example `[3, 9, 8]`: at left = 0, right = 2 the area is 3 × 2 = 6. Moving `right` (the taller) skips the pair (1, 2) = min(9, 8) × 1 = **8**, which is bigger.

**On a tie** (both heights equal, say h): every skipped pair has height ≤ h and a smaller width, so no skipped pair beats the current area. Moving either pointer is safe.

## 7. Hand trace

`height = [1, 8, 6, 2, 5, 4, 8, 3, 7]` (positions 0–8)

| Step | left (h) | right (h) | area = min × width | best | Move |
|---|---|---|---|---|---|
| 1 | 0 (1) | 8 (7) | 1 × 8 = 8 | 8 | left (1 < 7) |
| 2 | 1 (8) | 8 (7) | 7 × 7 = **49** | 49 | right (7 < 8) |
| 3 | 1 (8) | 7 (3) | 3 × 6 = 18 | 49 | right |
| 4 | 1 (8) | 6 (8) | 8 × 5 = 40 | 49 | tie → right |
| 5 | 1 (8) | 5 (4) | 4 × 4 = 16 | 49 | right |
| 6 | 1 (8) | 4 (5) | 5 × 3 = 15 | 49 | right |
| 7 | 1 (8) | 3 (2) | 2 × 2 = 4 | 49 | right |
| 8 | 1 (8) | 2 (6) | 6 × 1 = 6 | 49 | right → left == right, stop |

8 steps for 9 lines: exactly n − 1. Brute force would check 36 pairs.

## 8. Code

```python
def max_area(height):
    left, right = 0, len(height) - 1
    best = 0
    while left < right:
        area = min(height[left], height[right]) * (right - left)
        best = max(best, area)
        if height[left] < height[right]:
            left += 1        # the shorter line is finished
        else:
            right -= 1       # shorter (or tie): drop the right line
    return best
```

## 9. Complexity

- **Time O(n):** n = the number of lines. Every loop step moves **one** pointer one place inward, and they start n − 1 apart, so the loop runs at most n − 1 times. It's a `while` loop, but it's **one pass**, not a nested loop.
- **Space O(1):** three integer variables; no extra lists.

**Measured** (Python, laptop): n = 100,000 in **0.03 s**; doubling n roughly doubled the time (×1.7 to ×2.4), which is the O(n) signature. Brute force at that size would take about 17 minutes.

## 10. Edge cases and common bugs

| Test | Expected | Why |
|---|---|---|
| `[1, 1]` | 1 | Smallest input (n = 2) |
| `[0, 0]` | 0 | Zero heights |
| `[4, 3, 2, 1, 4]` | 16 | Best pair is the two ends |
| `[1, 2, 1]` | 2 | Best pair is the ends, not the tall middle |
| `[10000, 1, 1, 1, 10000]` | 40000 | Tall ends, tiny middle |

| Bug | What happens |
|---|---|
| Moving the **taller** pointer | Misses answers (see `[3, 9, 8]` above) |
| `while left <= right` | Computes a width-0 "container"; harmless but sloppy |
| Using `max(height[l], height[r])` | Overestimates: water spills over the shorter line |
| Width as `right − left + 1` | Off by one: width is the distance between the lines |

## 11. Follow-ups

- **"Prove it's correct"**: the argument in section 6. This is the question that separates a memorised answer from an understood one.
- **"Can you skip faster?"** After moving the shorter pointer, keep moving while the new line is not taller than the old one (it can't help). Same O(n), fewer area calculations.
- **Related:** Trapping Rain Water (LC 42) uses the same two pointers, but sums water over **every** position instead of picking one pair. Two Sum II (LC 167) uses the same "move the side that can't help" logic on a sorted array.

## 12. Say it in the interview (about 30 seconds)

<details><summary>Spoken answer</summary>

"n is up to 10⁵, so checking all pairs is 10¹⁰ steps, too slow; I'm aiming for O(n). I'll start with the widest container, one pointer at each end. The area is the shorter height times the width. Every move shrinks the width, so I always move the pointer at the shorter line: every pair it could still form has a smaller width and its height is capped by that same short line, so none can beat what I already have. Each step moves one pointer, so it's O(n) time and O(1) space."
</details>

## 13. Remember

- Start widest, move the **shorter** line inward. Ties: either.
- Why: every skipped pair has a smaller width and is capped by the same short line.
- One pointer moves per step → at most n − 1 steps → **O(n)**, O(1) space.
- Area uses **min**, width is `right − left` (no +1).
