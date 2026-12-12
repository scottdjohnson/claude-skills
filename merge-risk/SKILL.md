---
name: merge-risk
description: Score a PR's merge risk from 1 to 10 (banded Low, Medium, High) with a short explanation. Called by jira-to-pr to write the score into the PR description; otherwise comments on the PR when the score differs from the one in its description. Use when asked "how risky is this PR", "merge risk", "is this safe to merge", or similar.
---

Score how risky it is to merge a change, and record the score where the PR's reader will see it. The PR description holds the designated score under a `## Merge risk` heading; it is the single source of truth.

GitHub calls use the REST API (`gh api`); `{owner}/{repo}` is filled in from the current repo's remote.

## Assess

1. **Get the change.**
   - Before a PR exists (called from `jira-to-pr`): `git diff <default-branch>...HEAD` and `git log <default-branch>...HEAD --oneline`.
   - PR exists: find the number from the argument or the current branch (`gh api "repos/{owner}/{repo}/pulls?head={owner}:$(git branch --show-current)&state=open" --jq '.[0].number'`), then fetch `gh api repos/{owner}/{repo}/pulls/<number> --jq '{body, base: .base.ref, mergeable_state}'` and the diff with `-H "Accept: application/vnd.github.v3.diff"`.
2. **Judge the blast radius**: what breaks, and for whom, if this change is wrong. Weigh each of these:
   - Reach: shared or core code, public contracts, auth, data, config, CI.
   - Size: lines and files changed, and how many areas they span.
   - Reversibility: a revert undoes it cleanly, or it migrates data or state.
   - Verification: tests or a demo run exercise the change, and their results.
   - Conflicts: `mergeable_state` other than `clean` raises the score.
3. **Pick one score from 1 to 10** (10 = most likely to hurt), then name its band:
   - **Low, 1-3**: small, additive or isolated, verified.
   - **Medium, 4-7**: touches shared code or several areas, or is only partly verified.
   - **High, 8-10**: changes core contracts, auth, data, config or CI, or is large, unverified or conflicting.

   Inside a band, add a point for each factor from step 2 that points the wrong way.
4. **Write the explanation**: one or two plain sentences naming the factor that set the score.

The result is `**<n>/10 (<Low|Medium|High>)**: <explanation>`.

## Record

**Called from `jira-to-pr`:** return the section for the PR body and stop. `jira-to-pr` places it:

```
## Merge risk
**<n>/10 (<band>)**: <explanation>
```

**Any other call:** read the designated score from the PR body's `## Merge risk` section.
- Same number: post nothing, and report that the designated score still holds.
- Different number, or no designated score: post one PR comment `Merge risk: **<n>/10 (<band>)**: <explanation>`, opening with "Changed from <old>/10." when a designated score exists.

  ```
  gh api repos/{owner}/{repo}/issues/<number>/comments -f body='<comment>' --jq .html_url
  ```

The PR description stays as written; only the comment records the change.

Report back the score and band, the explanation, and whether a comment was posted (with its URL).
