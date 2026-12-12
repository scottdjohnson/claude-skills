---
name: review-pr
description: Self-review a PR you authored for code quality, correctness, regressions, and security — reports severity-tagged findings in chat and posts them to the PR (inline on the diff where possible). Use when asked to "review this PR", "review PR #12", "review KAN-5's PR", "self-review before merging", or similar.
---

Scoped to reviewing your **own** PRs — a second pass before merging, not a review of someone else's work.

GitHub calls use the REST API (`gh api`), not `gh pr view`/`gh pr diff`/`gh repo view`, because those use GraphQL, which is blocked in the cloud workspace. `gh api` fills in `{owner}/{repo}` from the current repo's remote.

1. **Identify the PR.** If given a number/URL, use it. Otherwise infer the number from the current branch:
   ```
   gh api "repos/{owner}/{repo}/pulls?head={owner}:$(git branch --show-current)&state=open" --jq '.[0].number'
   ```
   If none is associated with the current branch and none was given, stop and ask. Then fetch its details:
   ```
   gh api repos/{owner}/{repo}/pulls/<number> --jq '{number, url: .html_url, title, body, branch: .head.ref, headSha: .head.sha, base: .base.ref, author: .user.login}'
   ```

2. **Confirm it's yours.** Compare `.author` to `gh api user --jq .login`. If they don't match, stop and tell the user — this skill only self-reviews.

3. **Gather full context:**
   - The PR title + body — the stated intent, i.e. what the diff is supposed to do.
   - The linked Jira ticket, if the PR title/branch carries a `<JIRA-ID>` prefix (same auth pattern as `jira-to-pr`) — fetch it so "does this match the description" checks against the real ticket, not just the PR's own summary of itself.
   - The full diff, with real line numbers: `gh api repos/{owner}/{repo}/pulls/<number> -H "Accept: application/vnd.github.v3.diff"`. Also `git log <base>...<head> --oneline` for the commit sequence.
   - The base branch's version of any changed file when judging a possible regression requires seeing what existed before: `git show <base-branch>:<path>`.

4. **Review along four axes**, reading full files (not just the diff hunk) whenever correctness or ripple effects depend on surrounding code:
   - **Code quality** — clean-code fundamentals: simple, clear, appropriately modular, easy to refactor. Flag needless complexity, duplication, poor naming, mixed concerns, over-engineering, dead code.
   - **Correctness** — does the diff actually do what the PR description (and linked Jira ticket) claims? Trace the logic for the cases it claims to handle — don't stop at "it compiles."
   - **Regressions** — does anything that worked before this diff now break or silently degrade? Removed validation/error handling, narrowed function contracts, deleted tests with no replacement, edge cases the old code handled that the new code drops.
   - **Security** — injection (SQL/command/template/XSS), authn/authz gaps, secrets or sensitive-data exposure, spoofing/identity confusion, SSRF, path traversal, unsafe deserialization, missing input validation at trust boundaries — standard OWASP-class issues.

5. **Severity-tag every finding**, most to least serious:
   - `security` — exploitable vulnerability.
   - `incorrect-implementation` — the diff doesn't do what it claims to do.
   - `bug` — a functional defect or regression, independent of the stated intent.
   - `code-quality` — real maintainability concern, nothing functionally broken.
   - `nit` — minor/stylistic, no functional impact.

6. **Report in chat first**: findings ordered most-to-least severe, each with `file:line`, its severity tag, a one-sentence summary of the defect, and — for `security`/`incorrect-implementation`/`bug` — the concrete failure scenario (what input/state triggers it). If there's nothing to flag, say so plainly rather than manufacturing nits.

7. **Write a summary and a merge verdict.** The summary is a few sentences on what the PR does and the overall state of the review (not a restatement of the findings list). The verdict is one of:
   - **Ready to merge** — no `security`, `incorrect-implementation`, or `bug` findings outstanding. `code-quality`/`nit` findings don't block this by default — call them out as optional follow-ups.
   - **Needs further work** — at least one `security`, `incorrect-implementation`, or `bug` finding. Name which ones are blocking.
   If a finding is technically a bug/security tag but trivial enough that it doesn't actually warrant blocking (or the reverse — a pile-up of code-quality issues serious enough to block), say so explicitly with the reasoning rather than applying the default mechanically.

8. **Post the findings, summary, and verdict to the PR** as a single review (not one comment per finding, so it lands as one event):
   - For each finding whose `file:line` falls inside a changed diff hunk, add it as an inline comment: `path`, `line`, `side` (`"RIGHT"` for a line in the new version, `"LEFT"` for a regression pointing at removed code), body prefixed with its tag, e.g. `**[security]** ...`.
   - Findings that can't be anchored to a diff line (cross-cutting concerns, or a line outside any hunk) go in the review's overall body instead — never dropped.
   - Submit with `event: "COMMENT"` always — GitHub doesn't allow approving or requesting changes on your own PR, and a self-review shouldn't gate merge on its own anyway:
     ```
     gh api repos/{owner}/{repo}/pulls/<number>/reviews --method POST --input <tmpfile>.json
     ```
     Body shape (write to a temp file rather than inlining, to avoid quoting issues):
     ```json
     {
       "commit_id": "<headSha>",
       "body": "<summary + verdict (Ready to merge / Needs further work) + any unanchored findings>",
       "event": "COMMENT",
       "comments": [
         { "path": "<file>", "line": <n>, "side": "RIGHT", "body": "**[tag]** <finding>" }
       ]
     }
     ```
   - If GitHub rejects a specific inline comment (422 — line not actually part of the diff), don't fail the whole review over it: move that finding into the body text instead, note why, and resubmit.

9. **Report back**: the PR URL, a one-line count summary by severity (e.g. "4 findings posted: 1 security, 1 bug, 2 nit"), and the verdict.
