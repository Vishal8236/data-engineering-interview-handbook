# Time complexity and Big-O

> **In one line:** Big-O describes **how the work grows when the input grows**. It doesn't tell you how many seconds the code takes; it tells you what happens when the data gets 10× or 1000× bigger.

## Why should I care?

- **Every coding round asks it.** After you write a solution, the interviewer says *"What's the time and space complexity?"* A correct answer with a wrong or missing complexity loses points.
- **It's how you pick between two solutions.** Two pieces of code can give the same answer, and one finishes in a second while the other takes a day on real data.
- **Data engineers live with large inputs.** Code that's fine on 1,000 rows can be useless on 1 billion. Big-O is how you spot that *before* it happens in production.

## Words used on this page

| Word | Meaning |
|---|---|
| **n** | The size of the input: how many items are in the list, rows in the table, characters in the string |
| **Step** | One small basic action: compare two numbers, add, look something up in a set |
| **Time complexity** | How the number of steps grows as n grows |
| **Space complexity** | How much **extra** memory the code needs as n grows |
| **Constant** | A number that **stays the same** however big the input gets (3, 26 letters, 7 days) |
| **Big-O, written O(...)** | The short name for the growth shape: O(1), O(log n), O(n), O(n²)... |

## The idea (no jargon)

Picture handing out exam papers in a classroom with **n** students.

| How you do it | Work as the class grows | Big-O |
|---|---|---|
| Put the whole pile on the front desk: "take one each" | The same for 10 or 500 students | **O(1)** |
| Walk to each desk once and hand over one paper | Twice the students, twice the walking | **O(n)** |
| Before handing each paper over, ask **every** other student whether it's theirs | Twice the students, **4×** the questions | **O(n²)** |
| Look for one name in a sorted register by opening it in the middle, then the middle of the correct half, and so on | Twice the students, **one** extra look | **O(log n)** |

Big-O is just a label for **which of these shapes your code follows.**

---

## Step by step: counting steps

### 1. Count the steps for a small input

```python
def total(nums):
    s = 0
    for x in nums:   # runs once per item
        s += x
    return s
```

With `nums = [4, 1, 7]`, the loop body runs 3 times. With 1,000 numbers, it runs 1,000 times. **Steps = n.**

### 2. Use the doubling test

The easiest way to find the Big-O is to ask: **"If I double the input, what happens to the steps?"**

These numbers come from actually running the code (the script is [below](#try-it-yourself)):

| n | O(1) | O(log n) | O(n) | 3n | O(n²) |
|---|---|---|---|---|---|
| 10 | 1 | 4 | 10 | 30 | 100 |
| 20 | 1 | 5 | 20 | 60 | 400 |
| 1,000 | 1 | 10 | 1,000 | 3,000 | 1,000,000 |
| 2,000 | 1 | 11 | 2,000 | 6,000 | 4,000,000 |

When n **doubles**:

| Big-O | What happens to the steps |
|---|---|
| O(1) | Stay the same |
| O(log n) | Go up by **one** |
| O(n) | **Double** |
| O(n²) | **Quadruple** (×4) |

Look at the **3n** column: it doubles, exactly like n. That's why **3n is O(n)**. More on that next.

---

## The four rules for simplifying

You count the steps, then simplify them to a Big-O with these rules.

### Rule 1: Drop constants

**2n, 3n, 5n + 10 and n/2 are all O(n).**

Why? A constant just makes the line steeper or flatter. It doesn't change its **shape**. In the table, 3n goes 30 → 60 → 3,000 → 6,000. Doubling n doubles 3n, which is the same behaviour as n.

Think of a car journey. Driving 2 × 100 km takes twice as long as 100 km. That's still "time proportional to distance", not "distance squared".

### Rule 2: Keep only the biggest term

**n² + n + 5 is O(n²).**

At n = 1,000: n² = 1,000,000, n = 1,000, and 5 is 5. The n² part is 99.9% of the work, so the rest doesn't matter when n is large.

### Rule 3: Loops one after another add up

```python
for x in nums:   # n steps
    ...
for x in nums:   # n steps
    ...
```

That's n + n = 2n, which is **O(n)**.

### Rule 4: Loops inside each other multiply

```python
for x in nums:        # n times
    for y in nums:    # n times, for each x
        ...
```

That's n × n, which is **O(n²)**.

⚠️ **But** only when the inner loop's count **depends on the input**. The next section explains this, because it's the most common source of confusion.

---

## What counts as a "constant"?

Ask this about every number in your code:

> **"If the input gets 1000× bigger, does this number change?"**
> - **No** → it's a constant. Drop it.
> - **Yes** → it grows with the input. Keep it.

### Two nested loops, side by side

```python
# Version A: inner loop over a fixed list
for x in nums:
    for y in [1, 2, 3]:
        ...

# Version B: inner loop over the input
for x in nums:
    for y in nums:
        ...
```

| nums has | A: inner loop runs | A total | B: inner loop runs | B total |
|---|---|---|---|---|
| 10 items | 3 | 30 | 10 | 100 |
| 1,000 items | **3** | 3,000 | 1,000 | 1,000,000 |
| 1,000,000 items | **3** | 3,000,000 | 1,000,000 | 10¹² |

In A, the inner number is **stuck at 3** whatever happens to `nums`, so A is 3n, which is **O(n)**. In B, the inner number **grows** with nums, so B is **O(n²)**.

### Everyday examples

| Code | Constant inner count? | Why | Big-O |
|---|---|---|---|
| For each word, loop over the **26 letters** a–z | ✅ Yes | The alphabet is always 26 letters | O(n) |
| For each customer, loop over the **7 days** of the week | ✅ Yes | A week is always 7 days | O(n) |
| For each grid cell, check its **4 neighbours** | ✅ Yes | A cell has at most 4, however big the grid | O(cells) |
| For each record, **retry up to 3 times** | ✅ Yes | The 3 is fixed in the code | O(n) |
| For each day, process **24 hourly files** | ✅ Yes | A day always has 24 hours | O(days) |
| For each customer, loop over **all orders** | ❌ No | Orders grow as the business grows | O(customers × orders) |
| For each word, loop over **its characters** | ❌ No | Word length is part of the input | O(n × L) |
| For each user, loop over **their friends** | ❌ No | Friend lists differ and grow | see below |

---

## Nested loops that are *not* n²

Rule 4 says "multiply", but sometimes the inner loop **can't** run n times for every outer step. Then you count the **total** work across the whole run instead.

> **The question to ask:** "Across the *whole* program, how many times can the inner loop step **in total**?"

### Example 1: Longest Consecutive Sequence (LeetCode 128)

The task: given unsorted numbers, return the length of the longest run of consecutive values. For example, `[100, 4, 200, 1, 3, 2]` → 4 (the run 1, 2, 3, 4).

**Slow version:** count down from **every** number.

```python
def longest_slow(nums):
    s = set(nums)
    best = 0
    for x in s:
        length = 1
        while x - length in s:   # count down from every x
            length += 1
        best = max(best, length)
    return best
```

Trace with `nums = [1, 2, 3, 4, 5]`:

```
from 5: 5,4,3,2,1 → 5 steps
from 4: 4,3,2,1   → 4 steps
from 3: 3,2,1     → 3 steps
from 2: 2,1       → 2 steps
from 1: 1         → 1 step
total = 15 = n(n+1)/2  → O(n²)
```

**Fast version:** count down only from the **end** of a run (when `x + 1` is **not** in the set).

```python
def longest(nums):
    s = set(nums)
    best = 0
    for x in s:
        if x + 1 not in s:           # x is the end of a run
            length = 1
            while x - length in s:   # count down that run once
                length += 1
            best = max(best, length)
    return best
```

Trace with the same input:

```
5: 6 is not in the set → end of a run → count 5,4,3,2,1 (4 steps down)
4: 5 is in the set     → skip (1 check)
3, 2, 1                → skip (1 check each)
total ≈ 5 (for loop) + 4 (while loop) ≈ 2n → O(n)
```

Measured by running both versions on `1..n`:

| n | Slow (steps) | Fast (steps) |
|---|---|---|
| 5 | 15 | 9 |
| 1,000 | 500,500 | 1,999 |
| 2,000 | 2,001,000 | 3,999 |

Doubling n makes the slow version **4×** slower (O(n²)) and the fast version only **2×** slower (O(n)).

**Why it's O(n), in one sentence for the interview:**
> "The while loop only starts at the end of a run and walks that run once. Runs don't overlap, so each number is visited **at most twice**, once by the for loop and once by the while loop: 2n steps, which is O(n)."

### Example 2: users and their friends

```python
for user in users:              # U users
    for friend in user.friends: # different length for each user
        ...
```

Don't say users × (biggest friend list). Add up all the friend lists: the inner loop runs **once per friendship** in total. So it's **O(U + F)**, where F is the number of friendships. In graph problems, this is the well-known **O(V + E)** (vertices + edges).

---

## The common complexities

Ranked from fastest to slowest:

```
O(1)  <  O(log n)  <  O(n)  <  O(n log n)  <  O(n²)  <  O(2ⁿ)
```

### O(1), constant: the same work whatever the size

```python
first = arr[0]       # read a list item by index
found = 7 in my_set  # set or dict lookup (on average)
d["key"] = 10        # dict insert (on average)
```

### O(log n), logarithmic: the problem is cut in half each step

```python
def binary_search(sorted_nums, target):
    lo, hi = 0, len(sorted_nums) - 1
    while lo <= hi:
        mid = (lo + hi) // 2
        if sorted_nums[mid] == target:
            return mid
        if sorted_nums[mid] < target:
            lo = mid + 1     # throw away the left half
        else:
            hi = mid - 1     # throw away the right half
    return -1
```

How many halvings does it take to get from n down to 1?

| n | Steps (about) |
|---|---|
| 1,000 | 10 |
| 1,000,000 | 20 |
| 1,000,000,000 | 30 |

A billion items take only 30 steps, which is why O(log n) is almost as good as O(1). **Data engineering link:** a database **B-tree index** lookup is O(log n). That's why an indexed lookup is fast and a full table scan, at O(n), is slow.

A loop that **doubles** a counter is also O(log n):

```python
i = 1
while i < n:
    i = i * 2     # 1, 2, 4, 8, 16 ... about log₂(n) times
```

### O(n), linear: touch each item a fixed number of times

```python
total = sum(nums)
counts = {}
for x in nums:
    counts[x] = counts.get(x, 0) + 1
```

### O(n log n): sorting

```python
nums.sort()            # Python's built-in sort
sorted_nums = sorted(nums)
```

Any solution that **sorts first** costs at least O(n log n). **Data engineering link:** a Spark **sort-merge join** must sort both sides, which is part of why it costs more than a broadcast join.

### O(n²), quadratic: compare every item with every other

```python
def two_sum_brute(nums, target):
    for i in range(len(nums)):
        for j in range(i + 1, len(nums)):
            if nums[i] + nums[j] == target:
                return [i, j]
```

Even with `j` starting at `i + 1`, this does about n²/2 steps, and that's still O(n²) by Rule 1. At 1,000,000 items, that's about 500 billion steps.

✅ The usual fix: a **set or dict** turns the inner search into an O(1) lookup, so the whole thing is O(n).

```python
def two_sum(nums, target):
    seen = {}                     # value -> index
    for i, x in enumerate(nums):
        if target - x in seen:    # O(1) lookup instead of a loop
            return [seen[target - x], i]
        seen[x] = i
```

### O(2ⁿ), exponential: try every combination

```python
def all_subsets(items):
    if not items:
        return [[]]
    rest = all_subsets(items[1:])
    return rest + [[items[0]] + s for s in rest]   # each item: in or out
```

Every extra item **doubles** the work. n = 30 already means about a billion subsets. You only see this in backtracking problems, and you should always say it's exponential.

### How the shapes compare at real sizes

| n | log n | n | n log n | n² |
|---|---|---|---|---|
| 10 | 3 | 10 | 33 | 100 |
| 1,000 | 10 | 1,000 | 10,000 | 1,000,000 |
| 1,000,000 | 20 | 1,000,000 | 20,000,000 | 10¹² |

A rough rule: a computer does about **100 million simple steps a second** in a fast language, and fewer in Python. So 10¹² steps means hours or days, while 20 million steps is a fraction of a second.

---

## Big-O is about growth, not about speed today

Big-O **drops constants**, so two O(n) programs can differ hugely in real speed, and an O(n²) program can even beat an O(n) one.

- **Program A:** `for x in nums: for y in range(1_000_000)` → 1,000,000 × n steps → **O(n)**
- **Program B:** `for x in nums: for y in nums` → n × n steps → **O(n²)**

| n | A: 1,000,000 × n | B: n × n | Faster |
|---|---|---|---|
| 10 | 10,000,000 | 100 | **B**, by 100,000× |
| 1,000 | 1,000,000,000 | 1,000,000 | **B**, by 1,000× |
| 1,000,000 | 10¹² | 10¹² | tie |
| 1,000,000,000 | 10¹⁵ | 10¹⁸ | **A**, by 1,000× |

- For **small inputs**, B wins, because A pays a fixed million steps for every item.
- Past the **crossover point**, A wins, and the gap keeps growing forever.

So O(n) promises that A **eventually** wins as the data grows. It doesn't promise that A is faster on your data right now.

**Analogy: walking vs driving.** Driving has a big setup cost (keys, start the car, parking) but high speed. Walking has no setup but low speed. To the shop next door, walk. For 50 km, drive. Big-O only looks at the **speed** and ignores the **setup**.

**Data engineering example:** on a 5-row table, Spark is slower than plain Python because it has a large fixed cost (starting executors, planning, scheduling tasks). On 5 TB, Spark wins by miles. That's the same idea.

**How to say it in an interview:**
> "Both are O(n), but this one has a large constant factor, about a million operations per element. For a few thousand rows the simpler O(n²) version is actually faster. If the data grows to billions, the O(n) version wins."

---

## Space complexity

The same idea, applied to **extra memory** instead of steps.

| Code | Extra memory | Space |
|---|---|---|
| A few variables (`total`, `i`, `best`) | Fixed | **O(1)** |
| `s = set(nums)` | One entry per number | **O(n)** |
| A new list the same size as the input | n items | **O(n)** |
| An n × n grid | n² cells | **O(n²)** |
| Recursion that goes n levels deep | n stack frames | **O(n)** |

⚠️ **Interview convention:** the **output** usually isn't counted. In "Product of Array Except Self", writing the answer into the output list and using nothing else is called **O(1) extra space**, even though the output itself has n items. Say it explicitly: *"O(1) extra space, not counting the output."*

---

## Python costs you must know

Many "O(n)" solutions are secretly O(n²) because of one hidden line.

| Operation | Cost | Note |
|---|---|---|
| `x in my_set`, `x in my_dict` | O(1) average | Hash lookup |
| `x in my_list` | **O(n)** | Scans the list. Inside a loop it becomes O(n²) ❌ |
| `my_list.append(x)` | O(1) | Adds to the end |
| `my_list.pop()` | O(1) | Removes from the end |
| `my_list.pop(0)`, `my_list.insert(0, x)` | **O(n)** | Shifts every item. Use `collections.deque` ✅ |
| `my_list[a:b]` (slicing) | O(b − a) | Makes a copy |
| `sorted(x)`, `x.sort()` | O(n log n) | |
| `len(x)` | O(1) | Stored, not counted |
| `min(x)`, `max(x)`, `sum(x)` | O(n) | Scans everything |
| `s += "a"` inside a loop | Can be **O(n²)** | Strings are immutable. Build a list, then `"".join(...)` ✅ |
| `collections.Counter(nums)` | O(n) | |
| `heapq.heappush` / `heappop` | O(log n) | |

---

## Where Big-O shows up in data engineering

| Situation | Complexity | Why it matters |
|---|---|---|
| Lookup through a B-tree index | O(log n) | Fast lookups on huge tables |
| Full table scan | O(n) | Reads every row |
| Hash join (build a hash table on one side, probe with the other) | O(n + m) | The small side must fit in memory |
| Sort-merge join | O(n log n + m log m) | Sorting costs, but it can spill to disk |
| Nested-loop join (no usable join key) | **O(n × m)** | Why a join without an equality condition can run forever |
| `ORDER BY` on the whole table | O(n log n) | Sorting is the expensive part |
| Incremental load (only new rows) vs full reload | O(new rows) vs O(all rows) | Why incremental pipelines scale |

---

## When it goes wrong

| Trap | What happens | Fix |
|---|---|---|
| `if x in my_list` inside a loop | O(n) inside O(n) → **O(n²)** | Convert to a set first |
| Multiplying nested loops automatically | Calling LC 128 O(n²) | Count the **total** inner steps |
| Using n for two different inputs | Saying O(n) when there are two lists | Use two letters: O(n + m) or O(n × m) |
| Forgetting the sort | Calling a "sort, then scan" solution O(n) | It's O(n log n) |
| Only giving time | The interviewer asks again | Always state **time and space** |
| Saying "O(2n)" | Sounds like you don't know the rules | Say "2n steps, which is O(n)" |
| Assuming O(n) is always faster | Wrong for small inputs | Mention constants and the real data size |

## Compare: the main complexities

| Big-O | Name | Double the input → | Typical code | Fine up to (roughly, per second) |
|---|---|---|---|---|
| O(1) | Constant | Same | Index, set/dict lookup | Any size |
| O(log n) | Logarithmic | +1 step | Binary search, B-tree index | Any size |
| O(n) | Linear | ×2 | One loop over the input | ~100 million |
| O(n log n) | Linearithmic | A bit more than ×2 | Sorting | ~10 million |
| O(n²) | Quadratic | ×4 | Two nested loops over the input | ~10,000 |
| O(2ⁿ) | Exponential | **Squared** (+1 item → ×2) | All subsets | ~25 items |

---

## How to state complexity in an interview

Use this script after every solution:

1. **Name the input sizes:** "Let n be the length of nums."
2. **Walk through the code:** "Building the set is n steps. The for loop is n. The while loop runs n times **in total**, not per item, because it only starts at the end of a run."
3. **Add up, then simplify:** "That's about 2n, so **O(n) time**."
4. **Give space:** "The set holds up to n numbers, so **O(n) extra space**."
5. **Optional, and it scores well:** a trade-off. "Sorting first would use O(1) extra space but cost O(n log n) time."

---

## Try it yourself

Run this and watch what happens to each column when n doubles:

```python
def logarithmic(n):
    steps, i = 0, 1
    while i < n:
        i *= 2
        steps += 1
    return steps

def linear(nums):
    return sum(1 for x in nums)

def nested_fixed(nums):
    return sum(1 for x in nums for y in [1, 2, 3])

def quadratic(nums):
    return sum(1 for x in nums for y in nums)

print(f"{'n':>6} {'log n':>6} {'n':>6} {'3n':>6} {'n^2':>10}")
for n in [10, 20, 1_000, 2_000]:
    nums = list(range(n))
    print(f"{n:>6} {logarithmic(n):>6} {linear(nums):>6} "
          f"{nested_fixed(nums):>6} {quadratic(nums):>10}")
```

Output:

```
     n  log n      n     3n        n^2
    10      4     10     30        100
    20      5     20     60        400
  1000     10   1000   3000    1000000
  2000     11   2000   6000    4000000
```

---

## Interview questions

**1. Your solution does 2n steps. Is it O(2n)?**
<details><summary>Answer</summary>

Say it's **O(n)**. Big-O drops constants because they don't change the growth shape: doubling n still doubles 2n. Phrase it as "about 2n steps, which is O(n)". That shows you counted, then simplified.
</details>

**2. What's the complexity of this code?**
```python
for x in nums:
    for y in [1, 2, 3]:
        print(x * y)
```
<details><summary>Answer</summary>

**O(n).** The inner loop always runs 3 times, so it's 3n steps. 3 doesn't grow with the input, so it's dropped.
</details>

**3. How many times does this loop run, and what's the Big-O?**
```python
i = 1
while i < n:
    i = i * 2
```
<details><summary>Answer</summary>

About **log₂(n)** times (for n = 1,000, about 10), so **O(log n)**. `i` doubles each step: 1, 2, 4, 8... and reaches n after about log₂(n) doublings.
</details>

**4. Longest Consecutive Sequence has a while loop inside a for loop. Why is it O(n), not O(n²)?**
<details><summary>Answer</summary>

The while loop only starts at the start (or end) of a run and walks that run once. Runs don't overlap, so across the whole program each number is visited **at most twice**: once by the for loop and once by the while loop. That's 2n steps, which is O(n).
</details>

**5. You loop over list A (n items), and inside it you loop over list B (m items). What's the complexity? And if the loops are one after the other?**
<details><summary>Answer</summary>

Nested: **O(n × m)**. One after the other: **O(n + m)**. Don't call either of them O(n) or O(n²), because they're two different inputs.
</details>

**6. This looks O(n). Why is it slow on a million items?**
```python
seen = []
for x in nums:
    if x not in seen:
        seen.append(x)
```
<details><summary>Answer</summary>

`x not in seen` scans a **list**, which is O(n) on every pass, so the total is **O(n²)**. Change `seen` to a **set** for an O(1) lookup, and the loop becomes O(n).
</details>

**7. Program A is O(n), Program B is O(n²). Is A always faster?**
<details><summary>Answer</summary>

No. Big-O ignores constants. If A does a million steps per item, B is faster for any input below about a million items. Big-O only guarantees that A wins **eventually** as the input grows. For small, fixed-size inputs, the simpler code can be the better choice.
</details>

**8. What's the space complexity of Product of Array Except Self if you write the answer into the output list and use nothing else?**
<details><summary>Answer</summary>

**O(1) extra space.** By convention the output array isn't counted. Say "O(1) extra, not counting the output".
</details>

**9. Why does a database index make a lookup fast?**
<details><summary>Answer</summary>

A B-tree index lets the database discard most of the remaining data at each level, so a lookup is **O(log n)**. That's about 30 steps for a billion rows, compared with a full scan, which is **O(n)**.
</details>

## Remember

- **Big-O = how the work grows as the input grows**, not seconds. Use the **doubling test**: same → O(1), +1 → O(log n), ×2 → O(n), ×4 → O(n²).
- **Drop constants and smaller terms:** 3n → O(n); n² + n → O(n²). A number is a constant if it doesn't change when the input gets bigger.
- **Nested loops multiply only when the inner count depends on the input.** Otherwise, count the **total** inner work (LC 128 → O(n); friends → O(V + E)).
- **Always give time and space,** use **two letters for two inputs**, and watch for hidden O(n) lines like `x in list`.
- **Big-O isn't real speed:** constants matter for small data. Saying so in an interview shows real understanding.

**Next:** [Reading constraints: from n to the right complexity](constraints-to-complexity.md) shows how to use Big-O to pick an approach from a problem's limits.
