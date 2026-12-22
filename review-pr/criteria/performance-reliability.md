# Performance and Reliability

Will it hold up under real load and real failures?

- No unbounded loops, queries, memory growth or N+1 calls on hot paths.
- Timeouts, retries and backoff on external calls; retries are safe to repeat.
- Resources are closed and released on every path, including errors.
- Concurrency: races, shared mutable state, ordering assumptions.
- Failures are visible: errors are logged or surfaced, not swallowed.
- Operations that can run twice, or stop halfway, leave a consistent state.
