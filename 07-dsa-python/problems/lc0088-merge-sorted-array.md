# LC 88: Merge Sorted Array

> **In one line:** fill `nums1` **from the back**, always writing the larger of the two last unread values; the empty space at the end of `nums1` means you never overwrite anything you still need.

**Pattern:** two pointers + a write pointer, moving backwards · **Difficulty:** easy · **Time:** O(m + n) · **Space:** O(1)

## 1. The problem

`nums1` has `m` sorted numbers followed by `n` empty slots (zeros). `nums2` has `n` sorted numbers. Merge `nums2` into `nums1` **in place**, so `nums1` ends up sorted.

**Example:** `nums1 = [1, 2, 3, 0, 0, 0]`, `m = 3`, `nums2 = [2, 5, 6]`, `n = 3` → `nums1 = [1, 2, 2, 3, 5, 6]`

**Constraints:** `0 <= m, n <= 200`, `1 <= m + n <= 200`. Follow-up: can you do it in O(m + n)?

## 2. Read the constraints first

| Constraint | What it tells you |
|---|---|
| m + n ≤ 200 | Tiny. Even "copy nums2 in, then sort" (O((m+n) log(m+n))) passes. **The real test is the follow-up: O(m + n), in place** |
| m or n can be 0 | Test `m = 0` (nums1 is all slots) and `n = 0` (nothing to do) |
| "In place" | Don't return a new list; change `nums1` |

This is a case where the constraints say "anything passes", so the interviewer is testing **how** you merge, not whether it fits.

## 3. Simple approach: copy and sort

```python
def merge_simple(nums1, m, nums2, n):
    nums1[m:] = nums2
    nums1.sort()
```

O((m + n) log(m + n)) time. It works, but it ignores that both inputs are already sorted.

## 4. The key insight

Merging from the **front** fails: writing `nums2[0]` into `nums1[0]` would overwrite a value of `nums1` you haven't placed yet.

The **back** of `nums1` is empty. The largest value overall must go in the last slot, and it's either the last real value of `nums1` or the last value of `nums2`. Write it there, step left, repeat. The write position always stays at or ahead of the unread part of `nums1`, so nothing is overwritten.

**Analogy:** two queues of people sorted by height, filling a row of seats from the tallest end. Each time, the taller of the two people at the back of the queues takes the last free seat.

## 5. The optimal approach, step by step

1. `i = m − 1` (last real value in nums1), `j = n − 1` (last in nums2), `w = m + n − 1` (last slot).
2. While `j >= 0` (nums2 still has values):
   1. If `i >= 0` and `nums1[i] > nums2[j]`: write `nums1[i]` at `w`, `i −= 1`.
   2. Else: write `nums2[j]` at `w`, `j −= 1`.
   3. `w −= 1`.
3. Done. If `nums1` still has values left, they're **already in the right place**.

## 6. Why it's correct

- Each step writes the **largest unplaced value** into the **last free slot**, so the tail of `nums1` is always correct and sorted.
- `w = i + j + 1` at every step, so `w > i`: the write never lands on an unread `nums1` value.
- When `nums2` is used up, the remaining `nums1[0..i]` are the smallest values and are already sorted in place, which is why the loop only runs **while `j >= 0`**.

## 7. Hand trace

`nums1 = [1, 2, 3, 0, 0, 0]`, `nums2 = [2, 5, 6]`

| Step | i (nums1[i]) | j (nums2[j]) | w | Write | nums1 after |
|---|---|---|---|---|---|
| 1 | 2 (3) | 2 (6) | 5 | 6 from nums2 | [1, 2, 3, 0, 0, **6**] |
| 2 | 2 (3) | 1 (5) | 4 | 5 from nums2 | [1, 2, 3, 0, **5**, 6] |
| 3 | 2 (3) | 0 (2) | 3 | 3 from nums1 | [1, 2, 3, **3**, 5, 6] |
| 4 | 1 (2) | 0 (2) | 2 | 2 from nums2 (tie → nums2) | [1, 2, **2**, 3, 5, 6] |
| | | j = −1 | | stop | **[1, 2, 2, 3, 5, 6]** |

`nums1[0..1] = [1, 2]` were never moved: they were already in place.

## 8. Code

```python
def merge(nums1, m, nums2, n):
    i, j, w = m - 1, n - 1, m + n - 1
    while j >= 0:                                  # stop when nums2 is used up
        if i >= 0 and nums1[i] > nums2[j]:
            nums1[w] = nums1[i]
            i -= 1
        else:
            nums1[w] = nums2[j]
            j -= 1
        w -= 1
```

## 9. Complexity

- **Time O(m + n):** each element is written **once**, and `w` moves left one slot per step.
- **Space O(1):** three integer pointers; the merge happens inside `nums1`.

## 10. Edge cases and common bugs

| Test | Expected | Why |
|---|---|---|
| `[1, 2, 3, 0, 0, 0]`, `[2, 5, 6]` | `[1, 2, 2, 3, 5, 6]` | Basic, with a tie |
| `[0]`, m = 0, `[1]` | `[1]` | nums1 has no real values |
| `[1]`, m = 1, `[]` | `[1]` | Nothing to merge |
| `[4, 5, 6, 0, 0, 0]`, `[1, 2, 3]` | `[1, 2, 3, 4, 5, 6]` | All of nums2 goes in front |

| Bug | What happens |
|---|---|
| `while i >= 0 and j >= 0` with nothing after it | Leftover `nums2` values are dropped (`[4,5,6]` + `[1,2,3]` fails). Loop on `j >= 0` instead |
| Wrong start values (`w = m − 1`, `i = n − 1`) | Writes into the wrong slots; most tests fail |
| Moving `i` when you took from nums2 | Skips a nums1 value and duplicates another |
| Merging from the front | Overwrites unread nums1 values |

**Before the first run:** trace two steps of the first test by hand. Most bugs here show up within two steps.

## 11. Follow-ups

- **"Why not from the front?"** You'd need a copy of nums1 first: O(m) extra space.
- **Related:** Merge Two Sorted Lists (LC 21), the merge step of **merge sort**, and the [write-pointer pattern](../move-zeroes-write-pointer.md).
- **Data engineering link:** this is the merge step of a **sort-merge join** and of external sorting: two sorted streams combined in one pass.

## 12. Say it in the interview (about 30 seconds)

<details><summary>Spoken answer</summary>

"Both arrays are sorted and nums1 has empty space at the end, so I merge from the back. Three pointers: the last real value of nums1, the last of nums2, and the last slot. Each step I write the larger of the two values into the last free slot and move that pointer. I loop while nums2 has values; whatever is left in nums1 is already in place. Each element is written once, so O(m + n) time and O(1) space."
</details>

## 13. Remember

- Fill from the **back**: the empty tail means no overwrites.
- `i = m − 1`, `j = n − 1`, `w = m + n − 1`.
- Loop **while `j >= 0`**; leftover nums1 is already in place.
- O(m + n) time, O(1) space.
