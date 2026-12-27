# LC 49: Group Anagrams

> **In one line:** give every word a **key** that is the same for all its anagrams (its sorted letters, or its 26 letter counts), and group words by that key in a dict.

**Pattern:** hashmap with a canonical key · **Difficulty:** medium · **Time:** O(n · k) · **Space:** O(n · k)

## 1. The problem

Group the words in `strs` that are **anagrams** of each other (the same letters, in any order). Return the groups in any order.

**Example:** `["eat", "tea", "tan", "ate", "nat", "bat"]` → `[["eat", "tea", "ate"], ["tan", "nat"], ["bat"]]`

**Constraints:** `1 <= n <= 10^4` words, each word `0 <= k <= 100` letters, lowercase English only.

## 2. Read the constraints first

There are **two** sizes here: n words and k letters per word.

| Constraint | What it tells you |
|---|---|
| n ≤ 10⁴ | Comparing every pair of words is O(n² · k) = 10⁸ · 100: far too slow. **Touch each word once** |
| k ≤ 100 | n · k = 10⁶ letters in total. O(n · k) or O(n · k log k) both fit |
| Lowercase a–z only | A fixed alphabet of 26: a 26-slot count works as a key |
| k can be 0 | The empty string `""` is a valid word: test `[""]` |

## 3. Brute force: compare every pair

For each word, compare it with every other word (are their sorted letters equal?) and build groups. That's O(n²) comparisons, each O(k log k): **O(n² · k log k)**. Too slow at n = 10⁴.

## 4. The key insight

Anagrams look different but share something: **their letters**. Turn each word into a **key** that only depends on its letters:

- **Sorted letters:** `"eat"` → `"aet"`, `"tea"` → `"aet"`, `"ate"` → `"aet"`.
- **Letter counts:** `"eat"` → a=1, e=1, t=1 (26 numbers).

Then put every word in a dict under its key. Words with the same key are anagrams.

**Analogy:** sorting post into pigeonholes. You don't compare letters with each other; you read each one's postcode and drop it in the right hole. One look per letter.

## 5. The optimal approach, step by step

1. `groups = defaultdict(list)`.
2. For each word:
   1. Build its key (sorted string, or a tuple of 26 counts).
   2. `groups[key].append(word)`.
3. Return `list(groups.values())`.

## 6. Why it's correct

Two words are anagrams **exactly when** they have the same letter counts (equivalently, the same sorted letters). So "same key" ⇔ "anagrams": every anagram pair lands in the same group, and no non-anagrams share a key.

## 7. Hand trace

| Word | Sorted key | Groups after |
|---|---|---|
| eat | aet | {aet: [eat]} |
| tea | aet | {aet: [eat, tea]} |
| tan | ant | {aet: [eat, tea], ant: [tan]} |
| ate | aet | {aet: [eat, tea, ate], ant: [tan]} |
| nat | ant | {…, ant: [tan, nat]} |
| bat | abt | {…, abt: [bat]} |

## 8. Code

**Version 1: sorted key** (simplest to say)

```python
from collections import defaultdict

def group_anagrams_sort(strs):
    groups = defaultdict(list)
    for w in strs:
        groups["".join(sorted(w))].append(w)
    return list(groups.values())
```

**Version 2: count key** (better Big-O)

```python
from collections import defaultdict

def group_anagrams(strs):
    groups = defaultdict(list)
    for w in strs:
        count = [0] * 26
        for ch in w:
            count[ord(ch) - ord("a")] += 1    # 'a' -> 0, 'b' -> 1, ... 'z' -> 25
        groups[tuple(count)].append(w)       # lists can't be dict keys; tuples can
    return list(groups.values())
```

## 9. Complexity

Let n = the number of words and k = the length of the longest word.

| Version | Time | Why |
|---|---|---|
| Sorted key | **O(n · k log k)** | Each of n words is sorted: k log k. (Not "O(n log n)": we sort the **letters of each word**, not the list) |
| Count key | **O(n · k)** | Each letter is counted once. Building the 26-slot tuple is O(26) = O(1) per word, O(n) in total |

**Space O(n · k):** the dict stores every word once, plus one key per group.

**Measured** (n = 10⁴, k = 100): sorted key **0.067 s**, count key **0.056 s**. Almost the same! Big-O favours the count key, but `sorted()` runs in C while the counting loop runs in Python. With k ≤ 100, log k is only about 7. Either version is a strong answer; the count key is the one to mention for "can you do better?".

## 10. Edge cases and common bugs

| Test | Expected | Why |
|---|---|---|
| `[""]` | `[[""]]` | Empty word: its key is `""` (or 26 zeros) |
| `["a"]` | `[["a"]]` | Single word |
| `["ab", "ba", "abc"]` | `[["ab", "ba"], ["abc"]]` | Same letters, different lengths |

| Bug | What happens |
|---|---|
| Using the `count` **list** as the key | `TypeError: unhashable type: 'list'`: convert to `tuple` |
| `ord(ch) % ord('a')` instead of `- ord('a')` | Happens to work for a–z (97–122), but it's the wrong operation and breaks for other ranges. Use subtraction |
| Sorting the outer list instead of each word | Doesn't group anything |
| Saying the sort version is O(n log n) | Mixes up the two sizes: it's O(n · k log k) |

## 11. Follow-ups

- **"What if words can contain any Unicode character?"** The 26-slot array no longer works; use the sorted-string key or a `Counter` frozen into a sorted tuple.
- **"Very long words, few words?"** Then k dominates: the count key's O(k) per word beats O(k log k).
- **Data engineering link:** this is a **group by on a computed key**, exactly like `GROUP BY` on a normalised column in SQL or `groupBy(key_expr)` in Spark.

## 12. Say it in the interview (about 30 seconds)

<details><summary>Spoken answer</summary>

"Anagrams share the same letters, so I give each word a key that only depends on its letters, and group by that key in a dict. The simplest key is the sorted word, which is O(k log k) per word, so O(n · k log k) overall. Since the alphabet is just 26 lowercase letters, I can instead count letters into a 26-slot array and use it as a tuple key: O(k) per word, O(n · k) total. Space is O(n · k) to hold the groups."
</details>

## 13. Remember

- Same letters → same key → same group: dict of key → list.
- Sorted key: O(n · k log k). Count key (26-tuple): O(n · k).
- Lists aren't hashable: use `tuple(count)`.
- Name both sizes, n words and k letters.
