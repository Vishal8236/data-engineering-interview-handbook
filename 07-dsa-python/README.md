# DSA in Python

## Pages
| Page | One-line idea |
|---|---|
| [Time complexity and Big-O](time-complexity-big-o.md) | Big-O describes how the work grows when the input grows: drop constants, keep the biggest term, count total work in nested loops |
| [Move Zeroes and the write-pointer pattern](move-zeroes-write-pointer.md) | A write pointer marks the next slot for a kept item; one pass, O(1) extra space |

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

**Always say:** time **and** space, which variable is which, and "not counting the output" when relevant.
