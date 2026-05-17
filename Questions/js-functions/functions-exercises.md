# Functions — Step-by-step Exercises

Exercises focusing on higher-order functions, composition, and utility helpers.

1) Curry a function (Medium)
- Problem: Implement a `curry(fn)` that converts a function with multiple args into chained calls.
- Example: `const add = (a,b,c) => a+b+c; curry(add)(1)(2)(3) // 6`

2) Debounce (Medium)
- Problem: Implement `debounce(fn, wait)` for browser-friendly behavior.

3) Memoize (Medium)
- Problem: Implement a simple memoize for pure functions using a cache key.

4) Compose (Hard)
- Problem: Implement `compose(...fns)` to build a pipeline of synchronous functions.

Tips
- Handle variable arguments thoughtfully and document edge cases (no args, non-function inputs).
