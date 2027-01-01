---
name: pr-merge-risk
description: Score a PR's merge risk by rating five criteria from 1 to 10 and reporting their average (banded Low, Medium, High) with a short explanation. Called by jira-pr-start after its review rounds to write the score into the PR description; otherwise comments on the PR when the score differs from the one in its description. Use when asked "how risky is this PR", "merge risk", "is this safe to merge", or similar.
---

Score how risky it is to merge a change, and record the score where the PR's reader will see it. The PR description holds the designated score under a `## Merge risk` heading; it is the single source of truth.

GitHub calls use the REST API (`gh api`); `{owner}/{repo}` is filled in from the current repo's remote.

## Assess

1. **Get the change.**
   - No PR yet: `git diff <default-branch>...HEAD` and `git log <default-branch>...HEAD --oneline`.
   - PR exists: find the number from the argument or the current branch (`gh api "repos/{owner}/{repo}/pulls?head={owner}:$(git branch --show-current)&state=open" --jq '.[0].number'`), then fetch `gh api repos/{owner}/{repo}/pulls/<number> --jq '{body, base: .base.ref, mergeable_state}'` and the diff with `-H "Accept: application/vnd.github.v3.diff"`.
2. **Rate each criterion from 1 to 10** (10 = most likely to hurt), with a few words of evidence from the diff:

   | Criterion | 1-3 | 4-7 | 8-10 |
   |---|---|---|---|
   | Reach | new files, docs or tests only | shared code or several areas | core contracts, auth, data, config or CI |
   | Size | under about 100 lines in one area | up to about 500 lines, or a few areas | larger or sprawling |
   | Reversibility | a revert undoes it cleanly | a revert needs follow-up work | migrates data or state, or cannot be undone |
   | Verification | the acceptance command and tests exercise the change | partly exercised | not exercised |
   | Conflicts | `mergeable_state` is `clean`, or no PR exists yet | `unstable`, `behind` or `blocked` | `dirty` |

3. **Average the five ratings**, rounded to one decimal. That average is the score. Name its band:
   - **Low**: below 4.
   - **Medium**: 4 up to 8.
   - **High**: 8 or above.
4. **Write the explanation**: one or two plain sentences naming the highest-rated criterion.

The result is the section below.

## Record

**Called from `jira-pr-start`:** add this section to the PR body after `## Merge evaluation`, changing nothing else. Read the body with `gh api repos/{owner}/{repo}/pulls/<number> --jq .body` and write it back with `gh api -X PATCH repos/{owner}/{repo}/pulls/<number> -F body=@<tmpfile>.md`.

```
## Merge risk
**<average>/10 (<band>)**: <explanation>

| Criterion | Score | Why |
|---|---|---|
| Reach | <n> | <evidence> |
| Size | <n> | <evidence> |
| Reversibility | <n> | <evidence> |
| Verification | <n> | <evidence> |
| Conflicts | <n> | <evidence> |
```

**Any other call:** read the designated score from the PR body's `## Merge risk` section.
- Same average: post nothing, and report that the designated score still holds.
- Different average, or no designated score: post one PR comment that starts with the line `🤖 **Automated comment from the pr-merge-risk skill (Claude Code), not written by the author.**` (the comment appears under the author's GitHub account), then a blank line, then the same section content, headed `Merge risk:` and opening with "Changed from <old>/10." when a designated score exists.

  ```
  gh api repos/{owner}/{repo}/issues/<number>/comments -f body='<comment>' --jq .html_url
  ```

The PR description stays as written; only the comment records the change.

Report back the score and band, the per-criterion ratings, the explanation, and whether a comment was posted (with its URL).
