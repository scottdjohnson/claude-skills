---
name: pr-review-comments
description: Read the review comments on an open PR, fix what's clearly actionable, and reply on the thread when something won't be fixed or needs clarification — then push. Use when asked to "address the PR comments", "handle the review feedback", "fix what the reviewer flagged", "apply PR feedback", or similar.
---

1. **Identify the PR.** If given a number/URL, use it. Otherwise infer from the current branch:
   ```
   gh pr view --json number,headRefName,url
   ```
   If none is associated with the current branch and none was given, stop and ask.

2. **Make sure the working directory is on the PR's branch.** Compare `git branch --show-current` to the PR's `headRefName`. If they don't match, stop and ask how to proceed (e.g. switch to the worktree `jira-pr` created for that branch) rather than editing the wrong checkout.

3. **Fetch all the feedback.** The plain REST comment endpoints don't expose thread-resolution status, so use GraphQL for inline review threads — otherwise there's no way to tell an already-resolved thread from an open one:
   ```
   gh api graphql -f query='
     query($owner: String!, $repo: String!, $number: Int!) {
       repository(owner: $owner, name: $repo) {
         pullRequest(number: $number) {
           reviewThreads(first: 100) {
             nodes {
               isResolved
               isOutdated
               comments(first: 20) {
                 nodes { databaseId body path line author { login } }
               }
             }
           }
         }
       }
     }' -f owner=<owner> -f repo=<repo> -F number=<number>
   ```
   Each thread's first comment's `databaseId` is the id to reply to later (matches the REST id used by the `/replies` endpoint in step 6). Also fetch the non-threaded feedback, which has no resolution concept:
   ```
   gh api repos/{owner}/{repo}/issues/<number>/comments   # general PR discussion
   gh pr view <number> --json reviews                     # review-level summaries (APPROVE/CHANGES_REQUESTED/COMMENT bodies)
   ```
   Get `{owner}/{repo}` from `gh repo view --json owner,name` (or parse `git remote get-url origin`).

4. **Triage every comment.** Skip threads where `isResolved` is true, and non-actionable content (acknowledgments, "LGTM", bot noise). For everything else, decide one of three outcomes — don't leave any actionable comment without one:
   - **Fix** — the ask is clear and you can implement it confidently.
   - **Decline** — the ask is clear, but out of scope for this PR, already handled elsewhere, or you disagree with the suggestion (and can say why).
   - **Needs clarification** — too ambiguous to act on confidently; don't guess.

5. **Make the "Fix" changes**, scoped to what each comment actually asks for — don't use review feedback as license to refactor unrelated code nearby.

6. **Reply on the thread for every "Decline" or "Needs clarification" comment** — the decision has to be visible where the reviewer will see it, not just in the final chat report:
   - Inline review comment (has a `databaseId` from step 3): reply in the same thread:
     ```
     gh api repos/{owner}/{repo}/pulls/<number>/comments/<databaseId>/replies -f body="<reply>"
     ```
   - General discussion comment or review-summary body (no threading in the REST API): post a new PR comment that quotes or references what it's responding to:
     ```
     gh pr comment <number> --body "<reply, referencing the point being addressed>"
     ```
   Keep replies short and specific: for a decline, say why (scope, disagreement + reasoning, already covered); for clarification, ask the precise question blocking you.

7. **Commit and push**, only if step 5 produced any code changes. Follow `git-commit`'s conventions (stage specific files, never `-A`/`.`, concise why-focused message — e.g. summarizing which review feedback it addresses) then:
   ```
   git push
   ```
   (branch already tracks its remote from when the PR was opened, so no `-u` needed). If nothing was fixed (everything was declined, needed clarification, or was skipped), don't push — say so instead.

8. **Report back**: which comments were fixed, which were declined (with reason) and replied to, which needed clarification and were replied to, and which were skipped as non-actionable/already-resolved. Include the PR URL.
