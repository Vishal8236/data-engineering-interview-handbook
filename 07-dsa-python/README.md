# DSA in Python

## Pages
| Page | One-line idea |
|---|---|
| [Time complexity and Big-O](time-complexity-big-o.md) | Big-O describes how the work grows when the input grows: drop constants, keep the biggest term, count total work in nested loops |
| [Reading constraints: from n to the right complexity](constraints-to-complexity.md) | Put the largest n into each complexity, count the steps, keep what fits in ~10⁷ (Python); includes counting log n and n log n |
| [Move Zeroes and the write-pointer pattern](move-zeroes-write-pointer.md) | A write pointer marks the next slot for a kept item; one pass, O(1) extra space |

## Solved problems

Every practice problem gets its own page in [problems/](problems/README.md): constraints → brute force → key insight → optimal steps → why it's correct → hand trace → code → complexity → bugs → follow-ups → 30-second answer.

| # | Problem | Pattern | Time / Space |
|---|---|---|---|
| 1 | [Two Sum](problems/lc0001-two-sum.md) | Hashmap of seen values | O(n) / O(n) |
| 3 | [Longest Substring Without Repeating Characters](problems/lc0003-longest-substring-without-repeating-characters.md) | Sliding window + last-index map | O(n) / O(min(n, m)) |
| 11 | [Container With Most Water](problems/lc0011-container-with-most-water.md) | Two pointers from both ends | O(n) / O(1) |
| 15 | [3Sum](problems/lc0015-3sum.md) | Sort + two pointers | O(n²) / O(1) extra |
| 49 | [Group Anagrams](problems/lc0049-group-anagrams.md) | Hashmap with a canonical key | O(n·k) / O(n·k) |
| 88 | [Merge Sorted Array](problems/lc0088-merge-sorted-array.md) | Two pointers, backwards | O(m+n) / O(1) |
| 121 | [Best Time to Buy and Sell Stock](problems/lc0121-best-time-to-buy-and-sell-stock.md) | One pass, running minimum | O(n) / O(1) |
| 128 | [Longest Consecutive Sequence](problems/lc0128-longest-consecutive-sequence.md) | Hash set + start-of-run | O(n) / O(n) |
| 238 | [Product of Array Except Self](problems/lc0238-product-of-array-except-self.md) | Prefix and suffix products | O(n) / O(1) extra |
| 283 | [Move Zeroes](move-zeroes-write-pointer.md) | Write pointer | O(n) / O(1) |
| 347 | [Top K Frequent Elements](problems/lc0347-top-k-frequent-elements.md) | Counting + bucket sort | O(n) / O(n) |

## 5-minute cheat sheet

**The doubling test: double the input, then look at the steps**
| Steps become | Big-O | Typical code |
|---|---|---|
| The same | O(1) | Index into a list, set/dict lookup |
| +1 | O(log n) | Binary search, a doubling counter |
| ×2 | O(n) | One loop over the input |
| a bit more than ×2 | O(n log n) | Sorting |
| ×4 | O(n²) | Two nested loops over the input |

**Simplifying rules**
1. Drop constants: 3n → O(n)
2. Keep the biggest term: n² + n → O(n²)
3. Loops one after another add: n + n → O(n)
4. Nested loops multiply **only if the inner count grows with the input**. Otherwise count the total inner work (LC 128 → O(n)).
5. Two inputs means two letters: O(n + m), O(n × m)

**Hidden costs in Python**
| Looks cheap | Really costs | Use instead |
|---|---|---|
| `x in my_list` | O(n) | A set: O(1) |
| `my_list.pop(0)` | O(n) | `collections.deque.popleft()` |
| `s += "a"` in a loop | Up to O(n²) | `"".join(parts)` |

**Constraints → target complexity (Python budget ≈ 10⁷ steps)**
| n up to | Aim for |
|---|---|
| 20 | O(2ⁿ) |
| 500 | O(n³) |
| 3,000 – 5,000 | O(n²) |
| 10⁵ – 10⁶ | O(n log n) or O(n) |
| 10⁹ | O(log n) or O(1) |

log₂ anchors: 10³ → 10, 10⁶ → 20, 10⁹ → 30.

**Always say:** time **and** space, which variable is which, and "not counting the output" when relevant.
