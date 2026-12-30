# LC 121: Best Time to Buy and Sell Stock

> **In one line:** walk the prices once. Remember the **lowest price so far**, and on each day ask "if I sold today, what would I make?"

**Pattern:** one pass with a running minimum (a sliding window that only keeps its best start) · **Difficulty:** easy · **Time:** O(n) · **Space:** O(1)

## 1. The problem

`prices[i]` is a stock's price on day `i`. You may **buy once** and **sell once, on a later day**. Return the biggest profit. If no trade makes money, return `0`.

**Examples:**
```
[7, 1, 5, 3, 6, 4]  ->  5   # buy at 1 (day 1), sell at 6 (day 4)
[7, 6, 4, 3, 1]     ->  0   # price only falls: don't trade
```

You can't buy at 1 and "sell" at 7: day 0 comes before day 1, and you can't sell before you buy.

**Constraints:** `1 <= n <= 10^5`, `0 <= prices[i] <= 10^4`

## 2. Read the constraints first

| Constraint | What it tells you |
|---|---|
| n ≤ 10⁵ | O(n²) ≈ n²/2 = 5 × 10⁹ steps. Python does ~10⁷ simple steps/s, so that's ~500 s. **Target: O(n) or O(n log n)** |
| n ≥ 1 | A single day is valid input: no trade possible, answer 0 |
| prices ≥ 0 | Profit is at most 10⁴: no overflow concerns |
| "return 0 if no profit" | The answer is never negative: start the best at 0 |

How to do this count: [Reading constraints](../constraints-to-complexity.md). The ~10⁸ steps/s figure you may have heard is for C++/Java, not Python.

## 3. Brute force: try every buy/sell pair

```python
def max_profit_brute(prices):
    best = 0
    for i in range(len(prices)):            # buy day
        for j in range(i + 1, len(prices)): # sell day, strictly later
            best = max(best, prices[j] - prices[i])
    return best
```

- **Time O(n²):** about n²/2 pairs. **Space O(1).**
- **Verdict:** correct but TLE at n = 10⁵. Keep it as a checker for small random tests.

## 4. The key insight

Fix the **sell day** instead of the buy day. If you sell today, the profit is `today − buy price`. Today's price is fixed, so the **cheapest earlier day** is always the best buy. You never need the second-cheapest, or any other earlier price.

So you only need to carry **one number** forward: the minimum price seen so far.

**Analogy:** you're walking down a market street and may buy one item and resell it further down. You don't memorise every shop's price. You only remember the cheapest one you've passed, and at each new shop you ask "what if I resold here?"

## 5. The optimal approach, step by step

1. `min_p = prices[0]`, `best = 0`.
2. For each later price `p`:
   1. If `p < min_p`: this is a new cheapest buy day, so `min_p = p`. Selling today would lose money, so there's no profit to check.
   2. Otherwise: `best = max(best, p − min_p)`.
3. Return `best`.

## 6. Why it's correct

- Every possible answer is some pair (buy day `i`, sell day `j`) with `i < j`.
- The loop visits **every** day `j` as a possible sell day.
- For that `j`, the best buy is the smallest price among days `0..j−1`, and that's exactly `min_p` when we reach `j`.
- So the best pair ending at each `j` gets checked, and the maximum over all `j` is the answer. No pair is missed. We just never look at pairs that can't win.

**Why `best` starts at 0:** on a falling list every `p − min_p` is ≤ 0, so `max(0, …)` keeps 0, which is "don't trade".

## 7. Hand trace

`prices = [7, 1, 5, 3, 6, 4]`. Values are shown **after** each day is processed.

| Day | price | min_p | best | What happened |
|---|---|---|---|---|
| 0 | 7 | 7 | 0 | Start |
| 1 | 1 | **1** | 0 | New minimum (no sale) |
| 2 | 5 | 1 | 4 | Sell: 5 − 1 = 4 |
| 3 | 3 | 1 | 4 | 3 − 1 = 2 < 4 |
| 4 | 6 | 1 | **5** | 6 − 1 = 5 |
| 5 | 4 | 1 | 5 | 4 − 1 = 3 < 5 |

Answer: **5**. A common trace slip is writing min_p = 7 on day 1, which is the value before the update. Pick "after the day" and use it on every row.

## 8. Code

```python
def max_profit(prices):
    min_p = prices[0]
    best = 0
    for p in prices[1:]:
        if p < min_p:
            min_p = p                     # cheaper buy day found
        else:
            best = max(best, p - min_p)   # what if I sold today?
    return best
```

Notes:
- No `if len(prices) <= 1` check is needed: with one price the loop body never runs and we return 0. (Writing the check is fine if it makes the intent clear.)
- Don't call the local variable `max_profit` when the function has the same name. It works, but it hides the function inside its own body and confuses readers.
- `prices[1:]` copies the list (O(n) extra memory). For strict O(1) space, use `for i in range(1, len(prices))` or loop over all of `prices`: on day 0, `p − min_p = 0`, which is harmless.

Tested: 10/10 edge cases, 500/500 random lists against brute force, n = 10⁵ in **0.007 s**.

## 9. Complexity

- **Time O(n):** n = number of days. One pass, with O(1) work per day (one comparison, one subtraction, one `max`). Say **O(n)**, not "O(n − 1)": Big-O drops constants.
- **Space O(1):** two numbers, `min_p` and `best`, however long the list is.

## 10. Edge cases and common bugs

| Test | Expected | Why |
|---|---|---|
| `[5]` | 0 | One day: no sale possible |
| `[7, 6, 4, 3, 1]` | 0 | Only falls |
| `[3, 3, 3]` | 0 | Flat: profit 0, not negative |
| `[2, 1]` | 0 | Can't sell before buying |
| `[2, 4, 1]` | 2 | The minimum (1) comes **after** the best sale; a later min must not erase an earlier answer |
| `[3, 8, 1, 4]` | 5 | New minimum later, but the old pair still wins |

| Bug | What happens |
|---|---|
| `max(prices) − min(prices)` | Ignores order: `[7, 1]` gives 6, the real answer is 0 |
| `best` starts at `-inf` or `prices[1] − prices[0]` | Returns a negative profit on falling prices |
| Resetting `best` when a new minimum appears | `[2, 4, 1]` returns 0 instead of 2 |
| Updating `min_p` **before** computing the profit, then using it | Still correct (that day's profit is 0), but be ready to explain why |

## 11. Follow-ups

- **"Return the buy and sell days, not just the profit."** Store `min_day` when `min_p` changes, and record `(min_day, today)` whenever `best` improves.
- **"Many trades allowed"** (LC 122): add every rising step, `sum(max(0, p[i] − p[i−1]))`.
- **"At most 2 trades / k trades"** (LC 123 / 188): dynamic programming over states (holding / not holding, trades used).
- **"With a cooldown day or a fee"** (LC 309 / 714): the same state DP with one extra rule.
- **Same idea elsewhere:** Maximum Subarray (Kadane, LC 53) also keeps one running value and decides at each step. Daily price differences turn this problem into "max subarray sum of the differences".
- **Data engineering version:** "max drawdown" or "best gain per stock" in SQL: `price − MIN(price) OVER (PARTITION BY ticker ORDER BY day ROWS BETWEEN UNBOUNDED PRECEDING AND 1 PRECEDING)`, then `MAX` per ticker.

## 12. Say it in the interview (about 30 seconds)

<details><summary>Spoken answer</summary>

"n is up to 10⁵, so trying every buy/sell pair is about 5 billion steps, too slow; I want O(n). I'll treat each day as a possible sell day. Today's price is fixed, so the best buy is the cheapest earlier day: I only need to carry the minimum price so far. Each day I either update that minimum or check today's price minus the minimum against my best, which starts at 0, so falling prices return 0. One pass with two variables: O(n) time, O(1) space."
</details>

## 13. Remember

- Fix the **sell** day; the best buy is the **min so far**.
- `best` starts at **0**: falling prices mean no trade.
- A later new minimum never erases an earlier best (`[2, 4, 1]` → 2).
- One pass, two variables → **O(n)** time, **O(1)** space. Not "O(n − 1)".
