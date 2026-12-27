# LC 238: Product of Array Except Self

> **In one line:** the answer at `i` is (product of everything **left** of i) × (product of everything **right** of i); collect the left products in one pass and multiply in the right products in a second pass, backwards.

**Pattern:** prefix and suffix products · **Difficulty:** medium · **Time:** O(n) · **Space:** O(1) extra (the output list doesn't count)

## 1. The problem

Return `ans` where `ans[i]` is the product of every number in `nums` **except** `nums[i]`. **Without using division**, in O(n) time.

**Example:** `[1, 2, 3, 4]` → `[24, 12, 8, 6]` (for i = 0: 2 × 3 × 4 = 24)

**Constraints:** `2 <= n <= 10^5`, `-30 <= nums[i] <= 30`, and every prefix or suffix product fits in a 32-bit integer.

## 2. Read the constraints first

| Constraint | What it tells you |
|---|---|
| n ≤ 10⁵ | O(n²) = 10¹⁰: too slow. **Target O(n)** |
| "No division" | The obvious trick (total ÷ nums[i]) is banned |
| Values can be 0 | Zeros are the trap for any division idea |
| Products fit in 32 bits | No overflow handling needed (in Java/C++); in Python, numbers have no limit anyway |

## 3. Brute force, and the division idea

**Brute force:** for each `i`, multiply all other numbers. O(n²).

**Division (not allowed, but worth knowing):** compute the total product once, then `ans[i] = total / nums[i]`. It breaks on zeros, which need three cases:

| Zeros in nums | ans |
|---|---|
| None | `total / nums[i]` |
| Exactly one, at position z | Everything 0 except `ans[z]` = product of the non-zeros |
| Two or more | All 0 |

Mentioning this shows you see the edge cases, but the interviewer will say "no division".

## 4. The key insight

Split "everything except i" into two parts:

```
ans[i] = (nums[0] × … × nums[i−1])  ×  (nums[i+1] × … × nums[n−1])
          └── prefix: left of i ──┘      └── suffix: right of i ──┘
```

Each prefix is the previous prefix times one more number, so all prefixes take **one pass**. The same goes for suffixes, walking backwards.

**Analogy:** a row of people each holding a number. One messenger walks left to right, telling each person "the product of everyone before you" and then multiplying in that person's number. A second messenger walks right to left doing the same for "everyone after you". Each person multiplies the two messages.

## 5. The optimal approach, step by step

1. `ans = [1] * n`.
2. **Left pass:** `prefix = 1`. For i = 0 to n − 1: `ans[i] = prefix`, then `prefix *= nums[i]`.
3. **Right pass:** `suffix = 1`. For i = n − 1 down to 0: `ans[i] *= suffix`, then `suffix *= nums[i]`.
4. Return `ans`.

The order inside each pass matters: **use** the running product **before** multiplying in `nums[i]`, so `nums[i]` itself is left out.

## 6. Why it's correct

After the left pass, `ans[i]` = product of `nums[0..i−1]` (an empty product, 1, for i = 0). The right pass multiplies in the product of `nums[i+1..n−1]` (1 for the last index). So `ans[i]` = everything except `nums[i]`. Zeros need no special case: a zero simply makes the products that include it equal 0, which is the right answer.

## 7. Hand trace

`nums = [1, 2, 3, 4]`

**Left pass** (`ans[i] = prefix`, then `prefix *= nums[i]`):

| i | ans[i] = prefix | prefix after | ans |
|---|---|---|---|
| 0 | 1 | 1 | [1, 1, 1, 1] |
| 1 | 1 | 2 | [1, 1, 1, 1] |
| 2 | 2 | 6 | [1, 1, 2, 1] |
| 3 | 6 | 24 | [1, 1, 2, 6] |

**Right pass** (`ans[i] *= suffix`, then `suffix *= nums[i]`):

| i | ans[i] × suffix | suffix after | ans |
|---|---|---|---|
| 3 | 6 × 1 = 6 | 4 | [1, 1, 2, 6] |
| 2 | 2 × 4 = 8 | 12 | [1, 1, 8, 6] |
| 1 | 1 × 12 = 12 | 24 | [1, 12, 8, 6] |
| 0 | 1 × 24 = 24 | 24 | **[24, 12, 8, 6]** |

## 8. Code

```python
def product_except_self(nums):
    n = len(nums)
    ans = [1] * n
    prefix = 1
    for i in range(n):                 # left to right
        ans[i] = prefix                # product of everything left of i
        prefix *= nums[i]
    suffix = 1
    for i in range(n - 1, -1, -1):     # right to left: n-1, n-2, ..., 0
        ans[i] *= suffix               # times product of everything right of i
        suffix *= nums[i]
    return ans
```

## 9. Complexity

- **Time O(n):** two passes, constant work per element.
- **Space O(1) extra:** only `prefix` and `suffix`. The `ans` list is the **output**, which by convention isn't counted. (A version with separate `left[]` and `right[]` lists is O(n) extra; reusing `ans` for the left products is what makes it O(1).)
- **Measured** (n = 10⁵): **0.011 s**.

## 10. Edge cases and common bugs

| Test | Expected | Why |
|---|---|---|
| `[1, 2, 3, 4]` | `[24, 12, 8, 6]` | Basic |
| `[-1, 1, 0, -3, 3]` | `[0, 0, 9, 0, 0]` | One zero: only its position is non-zero |
| `[0, 0, 2]` | `[0, 0, 0]` | Two zeros: everything is 0 |
| `[2, 3]` | `[3, 2]` | Smallest input |

| Bug | What happens |
|---|---|
| Multiplying `prefix *= nums[i]` **before** writing `ans[i]` | Includes `nums[i]` itself: wrong answers |
| Right pass with `range(n − 1, 0, −1)` | Stops before index 0: `ans[0]` never gets its suffix |
| Using division | Not allowed; and crashes on zeros without special cases |
| Saying the space is O(n) | It's O(1) **extra**; the output isn't counted. Say which you mean |

## 11. Follow-ups

- **"Can you do it in O(1) extra space?"** Yes: this version already is, by storing left products in the output and keeping the right product in one variable.
- **"Explain the zero cases for the division version."** The table in section 3.
- **Related:** running totals (prefix **sums**) are the same idea with `+`: in SQL that's `SUM(...) OVER (ORDER BY ...)`, a window running total.

## 12. Say it in the interview (about 30 seconds)

<details><summary>Spoken answer</summary>

"Without division, each answer is the product of everything to the left times everything to the right. I do a left-to-right pass writing the running prefix product into the output before multiplying in the current number, then a right-to-left pass multiplying in a running suffix product. Zeros need no special handling. Two passes: O(n) time, and O(1) extra space because the output array holds the prefixes and the suffix is one variable."
</details>

## 13. Remember

- `ans[i]` = left product × right product.
- **Write first, then multiply** in each pass.
- Right pass: `range(n − 1, −1, −1)` reaches index 0.
- O(n) time, O(1) extra (output not counted).
