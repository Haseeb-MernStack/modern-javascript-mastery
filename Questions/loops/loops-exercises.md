# Loops — Step-by-step Exercises

Practical loop problems that focus on iteration patterns and performance.

1) Flatten nested arrays (Medium)
- Problem: Flatten an arbitrarily nested array into a single-level array.
- Input: `[1,[2,[3,4]],5]` -> Output: `[1,2,3,4,5]`
- Hint: Use iterative stack approach or recursion with depth-control.

2) Two-sum pairs (Easy)
- Problem: Given array and target, return indices or values of two numbers summing to target.
- Input: `[2,7,11,15]`, target=9 -> Output: `[0,1]` or `[2,7]`

3) Moving average (Medium)
- Problem: For a stream (array) of numbers produce moving average of window k.
- Input: `[1,3,5,7,9]`, k=3 -> Output: `[null, null, 3,5,7]` (or only output from full windows)

4) Generate permutations (Hard)
- Problem: Return all permutations of an input array of unique values.
- Constraints: Beware factorial explosion for large n.

Tips
- Prefer iterative solutions for very deep nesting to avoid call stack limits.
