# LC 3: Longest Substring Without Repeating Characters

> **In one line:** keep a window `[start, i]` with no repeats, and remember where each character was last seen; when `s[i]` is already **inside** the window, jump `start` to one past its earlier copy.

**Pattern:** sliding window + hashmap of last index · **Difficulty:** medium · **Time:** O(n) · **Space:** O(min(n, m))

## 1. The problem

Given a string `s`, return the **length** of the longest **substring** (consecutive characters) with no character repeated.

| Input | Output | Why |
|---|---|---|
| `"abcabcbb"` | 3 | `"abc"` |
| `"bbbbb"` | 1 | `"b"` |
| `"pwwkew"` | 3 | `"wke"`; `"pwke"` is a subsequence (not consecutive), so it doesn't count |

**Constraints:** `0 <= len(s) <= 5 × 10^4`; `s` has English letters, digits, symbols and spaces.

## 2. Read the constraints first

| Constraint | What it tells you |
|---|---|
| n ≤ 5 × 10⁴ | O(n²) = 2.5 × 10⁹ steps: far over the ~10⁷ Python budget. **Target: O(n)** |
| Letters, digits, symbols, space | These are the printable ASCII characters: **m = 95** distinct at most. Any window without repeats is at most 95 long |
| n can be 0 | `""` → 0: no special case needed if the loop just doesn't run |

How to do this count: [Reading constraints](../constraints-to-complexity.md).

## 3. Brute force: grow a window from every start

```python
def brute(s):
    best = 0
    for i in range(len(s)):
        seen = set()
        for c in s[i:]:
            if c in seen:
                break          # first repeat ends this window
            seen.add(c)
        best = max(best, len(seen))
    return best
```

- **Naive count:** O(n²) = 2.5 × 10⁹ → TLE.
- **Real count:** the inner loop stops at the first repeat, and a set with no repeats holds at most m = 95 characters. So the inner loop runs at most ~95 steps: **O(n · m)** = 5 × 10⁴ × 95 ≈ **4.75 million** steps. That passes here.
- **Why the interviewer still wants better:** if `s` can be any Unicode, m can be huge and this is O(n²) again. O(n) does not depend on the alphabet.
- **Space:** O(m), the set, not O(n).

## 4. The key insight

When you hit a repeat, brute force throws the whole window away and restarts one place to the right. But everything **after** the earlier copy of that character is still repeat-free. So don't restart: just **move the left edge past the earlier copy** and keep going.

**Analogy:** a queue of people where no two may wear the same colour. A new person in red joins the back, and there's already someone in red in the queue. You don't send everyone home. You remove people from the **front** up to and including the old red person, and the rest of the queue stays.

To do the jump in one step (not one-by-one), store **where each character was last seen**.

## 5. The optimal approach, step by step

1. `last = {}` (character → last index seen), `start = 0`, `best = 0`.
2. For each index `i` with character `ch`:
   1. If `ch` is in `last` **and** `last[ch] >= start` (the old copy is inside the window), set `start = last[ch] + 1`.
   2. Set `last[ch] = i`.
   3. `best = max(best, i - start + 1)`.
3. Return `best`.

## 6. Why it's correct (and why the `>= start` check matters)

**Why the jump is safe:** the window `[start, i-1]` had no repeats. Adding `s[i]` creates exactly one repeat: the old copy at `last[ch]`. Any window ending at `i` that still contains that old copy is invalid, so the left edge must be at least `last[ch] + 1`. Nothing between `start` and `last[ch]` can be a better left edge.

**Why `last[ch] >= start`:** the map remembers characters that have already **left** the window. If you jump on those, `start` can move **backwards**.

Counter-example `"abba"`, **without** the check:

| i | ch | start before | jump? | start after | length |
|---|---|---|---|---|---|
| 0 | a | 0 | – | 0 | 1 |
| 1 | b | 0 | – | 0 | 2 |
| 2 | b | 0 | last[b] = 1 → 2 | 2 | 1 |
| 3 | a | 2 | last[a] = 0 → **1** | **1** ✗ | 3 (`"bba"`) ✗ |

Correct answer is **2**. With the check, at i = 3: `last[a] = 0 < start = 2`, so the old `a` is already outside the window; `start` stays 2 and the length is 2.

**Rule:** `start` only ever moves **right**.

Note `"dvdf"` does *not* expose this bug (no character reappears after leaving the window), so it's not a good test for it.

## 7. Hand trace

`s = "pwwkew"`

| i | ch | in window? | start | last (after) | window | length | best |
|---|---|---|---|---|---|---|---|
| 0 | p | no | 0 | p:0 | p | 1 | 1 |
| 1 | w | no | 0 | w:1 | pw | 2 | 2 |
| 2 | w | yes (1 ≥ 0) | **2** | w:2 | w | 1 | 2 |
| 3 | k | no | 2 | k:3 | wk | 2 | 2 |
| 4 | e | no | 2 | e:4 | wke | 3 | **3** |
| 5 | w | yes (2 ≥ 2) | **3** | w:5 | kew | 3 | 3 |

Answer **3**.

## 8. Code

```python
class Solution:
    def lengthOfLongestSubstring(self, s: str) -> int:
        last = {}            # char -> index where we last saw it
        start = 0            # left edge of the current window
        best = 0
        for i, ch in enumerate(s):
            if ch in last and last[ch] >= start:
                start = last[ch] + 1     # jump past the earlier copy
            last[ch] = i
            best = max(best, i - start + 1)
        return best
```

Tested: 16 edge cases + 500 random strings against brute force, all pass.

## 9. Complexity

Let **n** = `len(s)`, **m** = number of distinct characters possible (95 here).

- **Time O(n):** `i` visits each character once. Each step does a dict lookup and insert (O(1) average) and moves `start` at most once, and only forward. No inner loop.
- **Space O(min(n, m)):** the dict holds one entry per **distinct** character seen, at most m = 95 here, and never more than n.

**Measured** (Python, laptop): n = 5 × 10⁴ in about **0.007 s** for three different inputs (all-distinct cycle, random, all `"a"`).

## 10. Edge cases and common bugs

| Test | Expected | Why |
|---|---|---|
| `""` | 0 | Empty |
| `" "` | 1 | Space is a character |
| `"au"` | 2 | Answer is the whole string; `best` must update every step, not only on repeats |
| `"abba"` | 2 | Old copy already outside the window (needs `>= start`) |
| `"tmmzuxt"` | 5 | `t` repeats but its old copy is already outside the window (`"mzuxt"`) |
| `"dvdf"` | 3 | Jump to `last + 1`, not to `i` (jumping to `i` gives 2) |

| Bug | What happens |
|---|---|
| No `last[ch] >= start` check | `start` moves backwards: `"abba"` → 3 |
| `start = i` instead of `last[ch] + 1` | Drops valid characters: `"dvdf"` → 2 |
| Updating `best` only when `ch not in last` | Misses windows that grow past a character whose old copy already left: `"tmmzuxt"` → 4, not 5. Update every step |
| Not updating `last[ch]` on a repeat | Next jump uses the stale older index |

## 11. Follow-ups

- **"Return the substring, not the length":** also store `best_start` whenever `best` improves; return `s[best_start : best_start + best]`.
- **"Fixed alphabet":** replace the dict with an array of size 128 (or 26), initialised to −1. Same O(n), smaller constant.
- **"Set instead of map":** the classic shrink-while version: `while s[i] in window: remove s[start]; start += 1`. Still O(n) because each character is added once and removed once (at most 2n steps), but it moves `start` one by one instead of jumping.
- **Related (same window family, Striver 30–34):** Longest Substring With At Most K Distinct Characters, Longest Repeating Character Replacement (LC 424), Max Consecutive Ones III (LC 1004), Minimum Window Substring (LC 76).

## 12. Say it in the interview (about 30 seconds)

<details><summary>Spoken answer</summary>

"Brute force grows a window from every start and stops at the first repeat. Because the alphabet is about 95 characters, that's O(n·m), around 5 million steps here, but it degrades to O(n²) for a large alphabet, so I'll do O(n). I keep a window from start to i with no repeats, and a map from each character to the last index I saw it. When the current character's last index is inside the window, I move start to one past it. I check 'inside the window' because the map also holds characters that already left, and jumping on those would move start backwards, for example 'abba'. Each character is processed once, so O(n) time, and the map holds at most min(n, m) entries."
</details>

## 13. Remember

- Window `[start, i]`, map `char → last index`.
- Jump only if `last[ch] >= start`; jump to `last[ch] + 1`. `start` never moves left.
- Test `"abba"` (needs the check) and `"dvdf"` (needs the +1).
- O(n) time, O(min(n, m)) space; brute force is really O(n·m), not O(n²).
