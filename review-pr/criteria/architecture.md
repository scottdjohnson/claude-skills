# Architecture

Does the change fit the system's structure, do what was asked, and keep what was decided?

- Responsibilities sit in the right module or layer; no logic leaks across a boundary.
- New dependencies, and the direction of dependencies, are justified. No cycles.
- Public interfaces and contracts are small, stable and hard to misuse.
- The change follows the patterns the codebase already uses, or says why it departs.
- No premature abstraction or generalization beyond what the ticket needs.
- State, config and data ownership are clear; no new hidden global state.
- The diff implements the PR description and the linked ticket: every requirement, no more. Unrelated changes are called out.
- Every entry in `## Decisions` is honored by the code, including changes made by earlier review rounds.
- The description and `## Decisions` still match the code after later commits.
- Behavior the ticket leaves open is not decided silently in code; it belongs in `## Decisions`.
