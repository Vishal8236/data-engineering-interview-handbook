# Move Zeroes and the write-pointer pattern

> **In one line:** keep a **write pointer** `w` that marks where the next kept item should go. Walk the list with `i`, and every time you find an item to keep, put it at `w` and move `w` forward. Everything after `w` is what you threw away.

## Why should I care?

The write pointer solves a whole family of "change the list in place" problems: Move Zeroes (LeetCode 283), Remove Element (27), Remove Duplicates from Sorted Array (26), and Merge Sorted Array (88, filled from the back). Interviewers use these to check that you can work **in place** (O(1) extra space) and handle index edge cases.

## Words used on this page

| Word | Meaning |
|---|---|
| **In place** | Change the input list itself; no second list |
| **Write pointer (`w`)** | Index of the next slot for an item you keep |
| **Read pointer (`i`)** | Index of the item you're looking at now |
| **Stable** | Kept items stay in their original order |

## The problem

Move every `0` to the end of `nums`, keeping the order of the other numbers. Do it in place.

```
Input:  [0, 1, 0, 3, 12]
Output: [1, 3, 12, 0, 0]
```

## The idea (no jargon)

You're tidying a bookshelf with gaps in it. Your **left hand** marks the next free spot at the front. Your **right hand** walks along the shelf. Each time it finds a book, it swaps the book into the left hand's spot, and the left hand moves one place right. The gaps drift to the end on their own.

## Step by step

```python
def moveZeroes(nums):
    w = 0                                   # next slot for a non-zero
    for i in range(len(nums)):
        if nums[i] != 0:
            nums[w], nums[i] = nums[i], nums[w]   # swap into place
            w += 1
```

Trace on `[0, 1, 0, 3, 12]`:

| i | nums[i] | Action | nums after | w after |
|---|---|---|---|---|
| 0 | 0 | skip | [0, 1, 0, 3, 12] | 0 |
| 1 | 1 | swap positions 0 and 1 | [1, 0, 0, 3, 12] | 1 |
| 2 | 0 | skip | [1, 0, 0, 3, 12] | 1 |
| 3 | 3 | swap positions 1 and 3 | [1, 3, 0, 0, 12] | 2 |
| 4 | 12 | swap positions 2 and 4 | [1, 3, 12, 0, 0] | 3 |

At the end, `w = 3` = the number of non-zeros, and positions 3 onwards are all zeros.

**Why a swap and not two separate writes?** When `w == i` (for example `[4, 0, 5]` at i = 0), a swap with itself changes nothing. With `nums[w] = nums[i]; nums[i] = 0`, you would write the 4 and then **erase it**.

### Version 2: copy forward, then fill

```python
def moveZeroes(nums):
    w = 0
    for x in nums:
        if x != 0:
            nums[w] = x
            w += 1
    for k in range(w, len(nums)):
        nums[k] = 0
```

No count of zeros is needed: after the first loop, `w` tells you where the zeros start.

## Complexity

- **Time O(n)**, where n = the length of the list: one pass, constant work per item.
- **Space O(1) extra**: only two integer variables; the list is changed in place.

## When it goes wrong

| Bug | What you see |
|---|---|
| Loop starts at `i = 1` | The first element is never moved: `[1, 2, 3]` becomes `[2, 3, 0]` |
| Moving `w` only when `nums[w] == 0` | If the list starts with a non-zero, `w` gets stuck and nothing moves |
| `nums[w] = nums[i]; nums[i] = 0` without checking `w != i` | Non-zeros already in place get erased |
| `<>` for "not equal" | SyntaxError: Python uses `!=` (`<>` is SQL) |
| `nums.remove(0)` + `append(0)` in a loop | Works, but O(n²): each `remove` shifts the list |
| Returning a new list | The problem says in place: return nothing |

**Test with these before you run:** `[0, 1, 0, 3, 12]`, `[1, 2, 3]` (no zeros), `[0, 0, 0]`, `[0, 0, 1]`, `[1, 0, 0]`, `[]`.

## Compare with: other write-pointer problems

| Problem | Keep an item when… | Notes |
|---|---|---|
| Move Zeroes (283) | `x != 0` | Then fill the tail with zeros |
| Remove Element (27) | `x != val` | Return `w` (the new length) |
| Remove Duplicates from Sorted Array (26) | `x != nums[w - 1]` | Start `w` at 1 |
| Merge Sorted Array (88) | Larger of the two tails | Write pointer starts at the **end** and moves left |

## Interview questions

<details><summary>What does w mean, and what is its value at the end?</summary>

`w` is the next slot for a non-zero. At the end, it equals the number of non-zeros, so positions w to the end are zeros.
</details>

<details><summary>Why does the swap version not need a special case for w == i?</summary>

Swapping an element with itself does nothing. Two separate writes would overwrite the value with 0.
</details>

<details><summary>Time and space?</summary>

O(n) time, with n the list length (one pass). O(1) extra space, because it works in place.
</details>

## Remember

- `w` = next slot for a kept item. Every kept item goes to `w`, then `w += 1`.
- Start `i` at **0**.
- Swap to stay safe when `w == i`.
- Trace two steps by hand before the first run.
