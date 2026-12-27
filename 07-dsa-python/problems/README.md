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
| 11 | [Container With Most Water](lc0011-container-with-most-water.md) | Two pointers from both ends | O(n) / O(1) | Move the **shorter** line: every pair it could still form is narrower and capped by it |
| 15 | [3Sum](lc0015-3sum.md) | Sort + two pointers | O(n²) / O(1) extra | Fix one number, Two Sum II on the rest; skip equal neighbours |
| 283 | [Move Zeroes](../move-zeroes-write-pointer.md) | Write pointer | O(n) / O(1) | `w` marks the next slot for a kept item |

New problems are added after each practice session.
