# LC 347: Top K Frequent Elements

> **In one line:** count each number, then put numbers into **buckets by count** (bucket `c` holds numbers seen `c` times) and read buckets from the highest count down until you have k numbers. No sorting needed.

**Pattern:** counting + bucket sort (or a heap) · **Difficulty:** medium · **Time:** O(n) (bucket) or O(n log k) (heap) · **Space:** O(n)

## 1. The problem

Return the `k` most frequent numbers in `nums`, in any order.

**Example:** `nums = [1, 1, 1, 2, 2, 3]`, `k = 2` → `[1, 2]` (1 appears 3 times, 2 appears twice)

**Constraints:** `1 <= n <= 10^5`, `k` is between 1 and the number of distinct values, and the answer is **unique**. Follow-up: better than O(n log n).

## 2. Read the constraints first

| Constraint | What it tells you |
|---|---|
| n ≤ 10⁵ | O(n log n) (sorting) fits easily. But the follow-up asks for **better than O(n log n)** |
| The answer is unique | No ties at the k-th place to worry about |
| A count can be at most n | Bucket indexes go from 1 to n: an array of n + 1 buckets is enough |

Two sizes matter: **n** numbers and **m** distinct numbers (m ≤ n). Name both.

## 3. Simple approach: count, then sort by count

```python
from collections import Counter

def top_k_sort(nums, k):
    freq = Counter(nums)
    return sorted(freq, key=freq.get, reverse=True)[:k]
```

Counting is O(n); sorting the m distinct values is **O(m log m)**, up to O(n log n). Correct, but the follow-up wants better.

## 4. The key insight

Sorting by count is wasteful because a count is a **small whole number between 1 and n**. When the keys are small integers, you don't need to compare: you can **drop each item into a bucket numbered by its key**. That's bucket sort, O(n).

**Analogy:** a teacher ranking students by how many books they read. Instead of sorting names, put out boxes labelled 1 book, 2 books, … n books, drop each name into its box, then read the boxes from the highest label down.

## 5. The optimal approach, step by step

1. `freq = Counter(nums)`: number → count. O(n).
2. `buckets = [[] for _ in range(n + 1)]`: bucket `c` will hold numbers that appear `c` times.
3. For each `(number, count)`: `buckets[count].append(number)`.
4. Walk `c` from n down to 1; add numbers from `buckets[c]` to the answer until it has k numbers.

## 6. Why it's correct

Bucket `c` contains exactly the numbers that appear `c` times. Reading from the largest `c` downwards visits numbers in order of decreasing frequency, so the first k collected are the k most frequent. The answer is guaranteed unique, so there's no tie to break at the k-th place.

## 7. Hand trace

`nums = [1, 1, 1, 2, 2, 3]`, `k = 2`, n = 6

1. `freq = {1: 3, 2: 2, 3: 1}`
2. Buckets (index = count):

| count | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|---|
| numbers | – | [3] | [2] | [1] | – | – | – |

3. Read from 6 down: 6, 5, 4 empty → count 3: take **1** → count 2: take **2** → we have k = 2 → return **[1, 2]**.

## 8. Code

**Bucket sort, O(n):**

```python
from collections import Counter

def top_k_frequent(nums, k):
    freq = Counter(nums)
    buckets = [[] for _ in range(len(nums) + 1)]   # NOT [[]] * (n + 1): see bugs
    for x, c in freq.items():
        buckets[c].append(x)
    ans = []
    for c in range(len(buckets) - 1, 0, -1):        # highest count first
        for x in buckets[c]:
            ans.append(x)
            if len(ans) == k:
                return ans
```

**Heap, O(n log k):** keep only the k best seen so far.

```python
import heapq
from collections import Counter

def top_k_heap(nums, k):
    freq = Counter(nums)
    return heapq.nlargest(k, freq.keys(), key=freq.get)
```

## 9. Complexity

| Version | Time | Space | Why |
|---|---|---|---|
| Sort by count | O(n + m log m) | O(m) | Count, then sort the m distinct values |
| Heap | O(n + m log k) | O(m + k) | Each of m values goes through a heap of size k |
| Bucket | **O(n)** | O(n) | Count in O(n); n + 1 buckets; each value placed and read once |

**Measured** (n = 10⁵, about 5,000 distinct values, k = 10): heap **0.004 s**, bucket **0.013 s**. The heap was **faster** here, even though bucket has the better Big-O: `Counter` and `heapq.nlargest` run in C, k = 10 makes log k tiny, and the bucket version builds 100,001 Python lists. Big-O tells you how it **grows**; for a fixed size, constants still matter. In an interview: give bucket sort for "better than n log n", and mention the heap as the practical choice when k is small.

## 10. Edge cases and common bugs

| Test | Expected | Why |
|---|---|---|
| `[1, 1, 1, 2, 2, 3]`, k = 2 | `[1, 2]` | Basic |
| `[1]`, k = 1 | `[1]` | Single element |
| `[4, 4, 4, 4]`, k = 1 | `[4]` | Count equals n: needs bucket index n (so n + 1 buckets) |
| `[1, 2]`, k = 2 | `[1, 2]` | All counts equal, k = m |

| Bug | What happens |
|---|---|
| `buckets = [[]] * (n + 1)` | Creates **n + 1 references to the same list**: every append goes into every bucket |
| Only `n` buckets | `IndexError` when a number appears n times |
| Reading buckets from 0 upwards | Returns the **least** frequent numbers |
| Appending the bucket **index** instead of the numbers in it | Returns counts, not numbers |
| Not stopping at k | Returns too many |

## 11. Follow-ups

- **"What if the data doesn't fit in memory, or arrives as a stream?"** Use a heap of size k over a running count; for huge streams, approximate counters (Count-Min Sketch).
- **"Top K Frequent Words (LC 692)"**: same idea, but ties broken alphabetically, so sorting or a heap with `(−count, word)`.
- **Data engineering link:** this is `GROUP BY value ORDER BY COUNT(*) DESC LIMIT k` in SQL; in Spark, a `groupBy().count()` followed by `orderBy().limit(k)`, which Spark runs as a top-k without a full sort.

## 12. Say it in the interview (about 30 seconds)

<details><summary>Spoken answer</summary>

"First count with a hashmap, O(n). Sorting the distinct values by count would be O(m log m). A heap of size k gives O(m log k), good when k is small. To beat n log n, I use bucket sort: a count is between 1 and n, so I make n + 1 buckets, put each number into the bucket for its count, and read from the highest bucket down until I have k numbers. That's O(n) time and O(n) space. I'd create the buckets with a list comprehension, not [[]] times n, which would share one list."
</details>

## 13. Remember

- Count → bucket by count (index 1..n) → read from the top.
- `[[] for _ in range(n + 1)]`, **never** `[[]] * (n + 1)`.
- Sort O(m log m) → heap O(m log k) → bucket **O(n)**.
- Name both sizes: n numbers, m distinct.
