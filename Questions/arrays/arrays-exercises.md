# Arrays — Step-by-step Exercises

These exercises build from practical interview-style problems to real-world array manipulations. Each task includes difficulty, constraints, example I/O, and hints.

1) Unique counts (Medium)
- Problem: Given an array of values (numbers or strings), return an object with each unique value as a key and its occurrence count.
- Input: `["a", "b", "a", 2, 2, "b"]`
- Output: `{ a: 2, b: 2, 2: 2 }`
- Constraints: O(n) time, O(n) space.
- Hint: Use a single pass with an object or Map.

2) Maximum subarray sum of fixed window (Medium)
- Problem: Given an array of numbers and window size k, return the max sum of any contiguous subarray of length k.
- Input: `[2,1,5,1,3,2]`, k=3 -> Output: `9` (5+1+3)
- Hint: Use sliding window and keep running sum.

3) Rotate array in-place (Medium)
- Problem: Rotate the array to the right by k steps in-place.
- Input: `[1,2,3,4,5]`, k=2 -> Output: `[4,5,1,2,3]`
- Constraints: Try to do it with O(1) extra space.
- Hint: Reverse parts of the array.

4) Merge two sorted arrays (Easy)
- Problem: Merge two sorted arrays into one sorted array (without using built-in sort if possible).
- Input: `[1,3,5]`, `[2,4,6]` -> Output: `[1,2,3,4,5,6]`

5) Group anagrams (Hard)
- Problem: Given an array of strings, group anagrams together.
- Input: `['eat','tea','tan','ate','nat','bat']` -> Output: `[['eat','tea','ate'],['tan','nat'],['bat']]`
- Hint: Use canonical key (sorted chars) or frequency signature.

Tips
- For each exercise, write a small test snippet and document edge cases (empty arrays, very large k, nulls).

See solutions in `Answers/arrays/arrays-exercises-answers.md` for sample implementations and explanations.
