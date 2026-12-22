# QA

Bug hunter and validation reviewer. Does it work, and is that proven?

- Trace the logic for every case the PR claims to handle; don't stop at "it compiles".
- Edge cases: empty, null, zero, huge, duplicate, malformed, concurrent.
- Failure paths: what happens when a call, file or parse fails.
- Regressions: removed validation or error handling, narrowed contracts, behavior the old code handled that the new code drops.
- Tests cover the new logic and the failure paths; no deleted tests without a replacement.
- The `## Validation` section exercises each acceptance command and each bullet of the ticket, with real output. Request any validation that is missing or weak, naming the exact input to run.
- Each entry in `## Decisions` is exercised somewhere, or has a stated reason it can't be.
