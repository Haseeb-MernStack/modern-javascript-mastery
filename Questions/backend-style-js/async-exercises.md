# Async / Backend — Step-by-step Exercises

Practical async tasks useful for backend JavaScript and Node.js.

1) `sleep` utility (Easy)
- Problem: Implement `sleep(ms)` returning a Promise that resolves after ms.
- Use: `await sleep(1000)` to pause in async functions.

2) Retry wrapper (Medium)
- Problem: Implement a `retry(fn, attempts, delay)` that retries an async function.
- Use-case: transient network calls.

3) Parallel limiter (Hard)
- Problem: Given a list of async tasks, run at most N concurrently and collect results.
- Use-case: rate-limited API calls.

4) Fetch with timeout (Medium)
- Problem: Wrap `fetch` (or a generic Promise) so it rejects if not completed within timeout.

Tips
- Include clear cancellation or cleanup behavior where applicable and test network failure scenarios.
