---
name: pr-review
description: Self-review a PR you authored through reviewer personas (Architecture, Clean Code, Security, QA, Performance and Reliability), checking that the PR's recorded decisions are kept — reports severity-tagged findings in chat and posts them to the PR (inline on the diff where possible). Runs every persona by default, or one if named. Use when asked to "review this PR", "review PR #12", "review KAN-5's PR", "security review of this PR", "self-review before merging", or similar.
---

Scoped to reviewing your **own** PRs — a second pass before merging, not a review of someone else's work.

**Personas.** The review is run through personas, each with its own file of criteria in `personas/` next to this file:

| Persona | Criteria file |
|---|---|
| Architecture | `personas/architecture.md` |
| Clean Code | `personas/clean-code.md` |
| Security | `personas/security.md` |
| QA | `personas/qa.md` |
| Performance and Reliability | `personas/performance-reliability.md` |

Run all of them by default. If the request names one (e.g. "security review of PR 12"), run only that persona. To add a criterion, edit the persona's file; to add a persona, add a file and a row here. Criteria live only in those files, not in this one.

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
   - The PR title + body — the stated intent, i.e. what the diff is supposed to do. Its `## Decisions` section lists the decisions and expectations settled with the ticket author and the user. They are binding: see step 5.
   - The linked Jira ticket, if the PR title/branch carries a `<JIRA-ID>` prefix (same auth pattern as `jira-pr-start`) — fetch it so "does this match the description" checks against the real ticket, not just the PR's own summary of itself.
   - The full diff, with real line numbers: `gh api repos/{owner}/{repo}/pulls/<number> -H "Accept: application/vnd.github.v3.diff"`. Also `git log <base>...<head> --oneline` for the commit sequence.
   - The base branch's version of any changed file when judging a possible regression requires seeing what existed before: `git show <base-branch>:<path>`.

4. **Review once per persona.** For each persona in scope, read its persona file and review the whole PR through that lens only, reading full files (not just the diff hunk) whenever correctness or ripple effects depend on surrounding code. Tag each finding with the persona that raised it. When several personas raise the same defect, report it once and name them all.

5. **Severity-tag every finding**, most to least serious:
   - `security` — exploitable vulnerability.
   - `decision-violation` — the code contradicts an entry in `## Decisions`, or a later commit drifted from it.
   - `incorrect-implementation` — the diff doesn't do what it claims to do.
   - `bug` — a functional defect or regression, independent of the stated intent.
   - `needs-validation` — behavior the ticket or `## Decisions` requires that `## Validation` does not prove. Name the input to run.
   - `decision-concern` — a question about whether a decision is right, or the risk it carries. It never asks the code to change and is for the user to answer.
   - `code-quality` — real maintainability concern, nothing functionally broken.
   - `nit` — minor/stylistic, no functional impact.

   **Decisions are kept, not overridden.** Never report code as wrong because it follows a decision. If a decision looks mistaken or risky, raise a `decision-concern` instead.

6. **Report in chat first**: findings ordered most-to-least severe, each with `file:line`, its severity tag, its persona, a one-sentence summary of the defect, and — for `security`/`decision-violation`/`incorrect-implementation`/`bug` — the concrete failure scenario (what input/state triggers it). If there's nothing to flag, say so plainly rather than manufacturing nits.

7. **Write a summary and a merge verdict.** The summary is a few sentences on what the PR does and the overall state of the review (not a restatement of the findings list). There are only two verdicts, and only this skill gives them; the author and `pr-review-respond` never declare a PR ready:
   - **Ready to merge** — no `security`, `decision-violation`, `incorrect-implementation`, `bug`, or `needs-validation` findings outstanding, and no open question. `code-quality`/`nit` findings don't block this by default — call them out as optional follow-ups.
   - **Needs review** — anything else: a blocking finding, or an open question (a `decision-concern` from this review, or an earlier one the user hasn't answered). Name what blocks, and list each question.

   Write the verdict in bold, alone on its own line, with exactly that wording: `**Ready to merge**` or `**Needs review**`. No label, punctuation or reason on that line; reasons go in the lines after it.

   If a finding is technically a bug/security tag but trivial enough that it doesn't actually warrant blocking (or the reverse — a pile-up of code-quality issues serious enough to block), say so explicitly with the reasoning rather than applying the default mechanically.

8. **Post the findings, summary, and verdict to the PR** as a single review (not one comment per finding, so it lands as one event):
   - **Mark every post.** The skill posts under the author's GitHub account, so the review body and every inline comment starts with this line, followed by a blank line:
     ```
     🤖 **Automated comment from the `pr-review` skill (Claude Code), not written by the author.**
     ```
   - For each finding whose `file:line` falls inside a changed diff hunk, add it as an inline comment: `path`, `line`, `side` (`"RIGHT"` for a line in the new version, `"LEFT"` for a regression pointing at removed code), body prefixed with its tag and persona, e.g. `**[security · Security]** ...`.
   - Findings that can't be anchored to a diff line (cross-cutting concerns, or a line outside any hunk) go in the review's overall body instead — never dropped. Give each the same `**[tag · Persona]**` header, one per line, so every finding names its persona wherever it lands. When several personas raised one defect, list them all in the header, e.g. `**[bug · QA, Architecture]**`.
   - Submit with `event: "COMMENT"` always — GitHub doesn't allow approving or requesting changes on your own PR, and a self-review shouldn't gate merge on its own anyway:
     ```
     gh api repos/{owner}/{repo}/pulls/<number>/reviews --method POST --input <tmpfile>.json
     ```
     Body shape (write to a temp file rather than inlining, to avoid quoting issues):
     ```json
     {
       "commit_id": "<headSha>",
       "body": "<marker line>\n\n**<Ready to merge | Needs review>**\n\n<summary + what blocks + any unanchored findings>",
       "event": "COMMENT",
       "comments": [
         { "path": "<file>", "line": <n>, "side": "RIGHT", "body": "<marker line>\n\n**[tag · Persona]** <finding>" }
       ]
     }
     ```
   - If GitHub rejects a specific inline comment (422 — line not actually part of the diff), don't fail the whole review over it: move that finding into the body text instead, note why, and resubmit.

9. **Update `## Merge evaluation` in the PR description** so it matches this verdict. Read the body with `gh api repos/{owner}/{repo}/pulls/<number> --jq .body`, replace the section (or add it after `## Summary` if missing), and write it back with `gh api -X PATCH repos/{owner}/{repo}/pulls/<number> -F body=@<tmpfile>.md`. Change nothing else in the body. The verdict is part of the heading, on one line: `## Merge evaluation: Ready to merge` or `## Merge evaluation: Needs review`. Below it is the reason: what blocks and each open question, or `Nothing blocking.` when ready:
   ```
   ## Merge evaluation: <Ready to merge | Needs review>
   <one line per blocker or open question, or "Nothing blocking.">
   ```

10. **Report back**: the PR URL, a one-line count summary by severity (e.g. "4 findings posted: 1 security, 1 bug, 2 nit"), the personas run, and the verdict.
