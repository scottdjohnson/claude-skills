---
name: pr-review-respond
description: Read the review comments on an open PR, fix what's clearly actionable, reply on the thread when something won't be fixed or needs clarification, confirm/resolve threads already addressed by a prior pass, post whether all review items are addressed, and then get a final review for the verdict. Use when asked to "address the PR comments", "handle the review feedback", "fix what the reviewer flagged", "apply PR feedback", "check if this PR is ready to merge", or similar.
---

GitHub calls use the REST API (`gh api`), not `gh pr view`/`gh pr comment`/`gh repo view`, because those use GraphQL, which is blocked in the cloud workspace. `gh api` fills in `{owner}/{repo}` from the current repo's remote.

1. **Identify the PR.** If given a number/URL, use it. Otherwise infer the number from the current branch:
   ```
   gh api "repos/{owner}/{repo}/pulls?head={owner}:$(git branch --show-current)&state=open" --jq '.[0] | {number, branch: .head.ref, url: .html_url}'
   ```
   If none is associated with the current branch and none was given, stop and ask.

2. **Make sure the working directory is on the PR's branch.** Compare `git branch --show-current` to the PR's `branch` (`.head.ref`). If they don't match, stop and ask how to proceed (e.g. switch to the worktree `jira-pr-start` created for that branch) rather than editing the wrong checkout.

3. **Fetch all the feedback.** The plain REST comment endpoints don't expose thread-resolution status, so inline review threads need either GraphQL or, in the cloud workspace (where GraphQL is blocked), the `ccr` route — otherwise there's no way to tell an already-resolved thread from an open one.

   **Cloud workspace:**
   ```
   gh api repos/{owner}/{repo}/pulls/<number>/ccr/review_threads
   ```
   Read the response for each thread's resolution state and its comments' ids; use the first comment's id as the `<databaseId>` below. (Field names weren't verified — the route returned an empty list on a PR with no threads — so inspect the JSON before relying on specific keys.)

   **Where GraphQL works (e.g. a laptop):**
   ```
   gh api graphql -f query='
     query($owner: String!, $repo: String!, $number: Int!) {
       repository(owner: $owner, name: $repo) {
         pullRequest(number: $number) {
           reviewThreads(first: 100) {
             nodes {
               id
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
   Each thread's `id` is needed to resolve it (step 4); the first comment's `databaseId` is the id to reply to (matches the REST id used by the `/replies` endpoint in steps 4 and 6). Also fetch the non-threaded feedback, which has no resolution concept:
   ```
   gh api repos/{owner}/{repo}/issues/<number>/comments   # general PR discussion
   gh api repos/{owner}/{repo}/pulls/<number>/reviews     # review-level summaries (APPROVED/CHANGES_REQUESTED/COMMENTED bodies)
   ```

**Mark every post.** The skill posts under the author's GitHub account, so every reply and PR comment in steps 4, 7 and 9 starts with this line, followed by a blank line:
```
🤖 **Automated comment from the `pr-review-respond` skill (Claude Code), not written by the author.**
```

4. **Reconcile threads a prior pass already fixed but never confirmed.** Before triaging anything new: for each still-open (`isResolved: false`) inline thread, check whether the *current* code on this branch already addresses what it's asking for (e.g. a previous run of this skill made the fix and pushed it, but the thread was left open). If so:
   - Reply confirming it, naming the commit that fixed it:
     ```
     gh api repos/{owner}/{repo}/pulls/<number>/comments/<databaseId>/replies -f body="<marker line>

Fixed in <sha> — <one line on what changed>."
     ```
   - Resolve the thread. Cloud workspace:
     ```
     gh api -X POST repos/{owner}/{repo}/pulls/<number>/ccr/comments/<databaseId>/resolve
     ```
     Where GraphQL works:
     ```
     gh api graphql -f query='mutation($id: ID!) { resolveReviewThread(input: {threadId: $id}) { thread { id isResolved } } }' -f id="<thread id>"
     ```
   Threads that aren't already addressed move on to step 5 for fresh triage. Never resolve a thread whose concern the code doesn't actually address yet.

5. **Triage every remaining comment.** Skip non-actionable content (acknowledgments, "LGTM", bot noise). For everything else, decide one of three outcomes — don't leave any actionable comment without one:
   - **Fix** — the ask is clear and you can implement it confidently.
   - **Decline** — the ask is clear, but out of scope for this PR, already handled elsewhere, or you disagree with the suggestion (and can say why).
   - **Needs clarification** — too ambiguous to act on confidently; don't guess.

   **Decisions are binding.** The PR body's `## Decisions` section lists what was settled with the ticket author and the user. A `decision-violation` finding is a **Fix**: bring the code back in line. A `decision-concern` finding, or any comment whose fix would contradict a decision, is **Needs clarification**: reply asking the user to confirm or change the decision, and leave the code as it is. When the user changes a decision, update that section of the PR body in the same commit round, so later reviews check the new decision.

6. **Make the "Fix" changes**, scoped to what each comment actually asks for — don't use review feedback as license to refactor unrelated code nearby. A change to the PR's test plan or screenshot follows `git-pr`'s test plan and screenshot rules (steps 5 and 6).

7. **Reply on the thread for every "Decline" or "Needs clarification" comment** — the decision has to be visible where the reviewer will see it, not just in the final chat report:
   - Inline review comment (has a `databaseId` from step 3): reply in the same thread:
     ```
     gh api repos/{owner}/{repo}/pulls/<number>/comments/<databaseId>/replies -f body="<marker line>

<reply>"
     ```
   - General discussion comment or review-summary body (no threading in the REST API): post a new PR comment that quotes or references what it's responding to:
     ```
     gh api repos/{owner}/{repo}/issues/<number>/comments -f body="<marker line>

<reply, referencing the point being addressed>"
     ```
   Keep replies short and specific: for a decline, say why (scope, disagreement + reasoning, already covered); for clarification, ask the precise question blocking you. Don't resolve these threads — resolution here is the reviewer's call, not this skill's (contrast with step 4, which only resolves threads whose fix is already verifiably in the code).

8. **Commit and push**, only if step 6 produced any code changes. Follow `git-commit`'s conventions (stage specific files, never `-A`/`.`, concise why-focused message — e.g. summarizing which review feedback it addresses) then:
   ```
   git push
   ```
   (branch already tracks its remote from when the PR was opened, so no `-u` needed). If nothing was fixed (everything was declined, needed clarification, or was skipped), don't push — say so instead.

9. **Post the status**, every run, as a PR comment. This skill acts for the author, so it never gives a verdict: don't write "Ready to merge" or "Needs review". Say one of these in bold, alone on its own line, directly after the marker line:
   - **All review items addressed** — every item was fixed or declined with a reason, and every fix is pushed.
   - **Review items outstanding** — list each one, such as a question waiting on the user.

   Then briefly list what was fixed (with commit sha) and what was declined (with reasoning):
   ```
   gh api repos/{owner}/{repo}/issues/<number>/comments -f body="<marker line>

**<All review items addressed | Review items outstanding>**

<summary>"
   ```

   **Update `## Merge evaluation` in the PR description** too, so it is as current as the comment: read the body with `gh api repos/{owner}/{repo}/pulls/<number> --jq .body`, change only the reason lines under the heading to list what is still outstanding (or `Nothing blocking.` when all items are addressed), and write it back with `gh api -X PATCH repos/{owner}/{repo}/pulls/<number> -F body=@<tmpfile>.md`. Leave the heading, with its verdict, as `pr-review` last wrote it; only `pr-review` changes it.

   **Then get a final review.** When all items are addressed and the latest `pr-review` verdict is not **Ready to merge**, or commits to code, tests or written docs were pushed after it, run `pr-review` on the PR in a fresh `general-purpose` subagent, which posts the new verdict. Give it only the repo, PR number and worktree path. Run one final review; if it finds something, report that and stop. When `pr-review-loop` called this skill, the loop runs the reviews, so skip this.

10. **Report back to the caller**: which comments were fixed, which were already-fixed-and-now-confirmed/resolved, which were declined (with reason), which needed clarification, and which were skipped as non-actionable. Then give the status from step 9 and the latest `pr-review` verdict, each in bold on its own line, followed by what is outstanding, if anything (e.g. "waiting on clarification for X"). Include the PR URL.
