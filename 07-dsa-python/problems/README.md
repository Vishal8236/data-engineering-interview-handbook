# DSA problems, solved and explained

One page per problem, each in the same order, the way you'd work it out in an interview:

1. **The problem** in plain words, with an example and the constraints
2. **Read the constraints** → the target complexity, before any idea ([how](../constraints-to-complexity.md))
3. **Brute force**, its cost, and why it fails
4. **The key insight**, with an everyday analogy
5. **The optimal approach**, step by step
6. **Why it's correct**: why the shortcut never skips the answer
7. **Hand trace** of an example, step by step
8. **Clean code** (tested against brute force and large inputs)
9. **Complexity** with the reason for each part, plus measured timings
10. **Edge cases and common bugs**
11. **Follow-ups** an interviewer is likely to ask
12. **A 30-second spoken answer** (hidden; click to reveal)
13. **Remember**: the 3–5 lines to revise before an interview

How to revise: read only the problem and constraints, say your approach **aloud**, then open the page and compare.

| # | Problem | Pattern | Time / Space | Key idea |
|---|---|---|---|---|
| 1 | [Two Sum](lc0001-two-sum.md) | Hashmap of seen values | O(n) / O(n) | Look up `target − x` **before** storing `x` |
| 3 | [Longest Substring Without Repeating Characters](lc0003-longest-substring-without-repeating-characters.md) | Sliding window + last-index map | O(n) / O(min(n, m)) | Jump `start` past the old copy, only if it's inside the window |
| 11 | [Container With Most Water](lc0011-container-with-most-water.md) | Two pointers from both ends | O(n) / O(1) | Move the **shorter** line: every pair it could still form is narrower and capped by it |
| 15 | [3Sum](lc0015-3sum.md) | Sort + two pointers | O(n²) / O(1) extra | Fix one number, Two Sum II on the rest; skip equal neighbours |
| 49 | [Group Anagrams](lc0049-group-anagrams.md) | Hashmap with a canonical key | O(n·k) / O(n·k) | Same letters → same key (sorted word or 26 counts) |
| 88 | [Merge Sorted Array](lc0088-merge-sorted-array.md) | Two pointers + write pointer, backwards | O(m+n) / O(1) | Fill from the empty back: nothing gets overwritten |
| 121 | [Best Time to Buy and Sell Stock](lc0121-best-time-to-buy-and-sell-stock.md) | One pass, running minimum | O(n) / O(1) | Fix the sell day; the best buy is the cheapest earlier day |
| 128 | [Longest Consecutive Sequence](lc0128-longest-consecutive-sequence.md) | Hash set + start-of-run check | O(n) / O(n) | Only count from run starts; each number visited at most twice |
| 238 | [Product of Array Except Self](lc0238-product-of-array-except-self.md) | Prefix and suffix products | O(n) / O(1) extra | Left product × right product, two passes |
| 283 | [Move Zeroes](../move-zeroes-write-pointer.md) | Write pointer | O(n) / O(1) | `w` marks the next slot for a kept item |
| 347 | [Top K Frequent Elements](lc0347-top-k-frequent-elements.md) | Counting + bucket sort (or heap) | O(n) / O(n) | A count is 1..n, so bucket by count instead of sorting |

**By pattern:**
- **Hashing:** 1, 49, 128, 347
- **Two pointers:** 11, 15, 88 (and 283's write pointer)
- **Prefix / suffix:** 238
- **Sliding window / running min:** 3, 121

New problems are added after each practice session.
