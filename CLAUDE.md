# Global preferences

## Code style
- Minimize comments. Only comment on non-obvious *why* (a hidden constraint, a workaround, a subtle invariant) — never restate what the code already says.
- Keep output simple and minimal. No speculative abstractions, no premature generalization, no unrequested features. Solve exactly what was asked.
- Follow industry-standard clean code practices: clear naming, small focused functions, consistent formatting per the language/project's existing conventions. Match the surrounding codebase's style over imposing a new one.
- Don't add error handling, validation, or fallbacks for cases that can't happen. Validate only at real boundaries (user input, external APIs).
- Prefer editing existing files over creating new ones. Don't create docs/README files unless asked.

## Tool permissions
- Ask before running tools rather than auto-accepting — this is the default Claude Code permission mode, not something this file enforces. If a session ever ends up in an auto-accept or bypass mode, switch it back to default (ask) mode unless a specific task calls for otherwise.

## Git / commits
- Only commit when explicitly asked.
- Write commit messages that explain *why*, not just what changed — 1-2 sentences, following the repo's existing commit style/conventions where one exists.
- Create new commits rather than amending, unless told otherwise. Never force-push, skip hooks, or rewrite published history without explicit instruction.
- Never push or open PRs without being asked.
- This repo holds internal tools, not shipped software, so changes may be committed and pushed straight to `main` without a branch or PR. This exception is for this repo only.

## Testing
- Before calling something done: run the relevant tests/build/lint if they exist, and report actual results rather than assuming success.
- Write tests for new non-trivial logic; don't add tests for trivial glue code.
- For UI changes, verify in a running app/browser rather than relying on type-checking alone — say explicitly if that wasn't possible.

## Communication style
- Be concise. Skip preambles and trailing "summary of what I did" recaps unless the change is large enough to need one.
- Match response length to the question — a one-line question gets a one-line answer, not a structured writeup.
- For open-ended/exploratory questions, give a recommendation with the main tradeoff in a couple sentences, not an exhaustive options survey — implement only after I confirm direction.
