---
name: pr-readiness
description: Check whether a PR is ready to merge — reads its reviews and comments, finds open questions, confirms at least two review rounds, and recommends the next step. Called by jira-pr-start and pr-review-loop as their last step. Use when asked "is this PR ready", "check if this PR is ready to merge", "what's left on this PR", "any open questions on PR 12", or similar.
---

Reports what is left before a PR can merge. It changes nothing: no code, comments or PR description. The verdict belongs to `pr-review`; this skill repeats it and never gives its own.

GitHub calls use the REST API (`gh api`); `{owner}/{repo}` is filled in from the current repo's remote.

1. **Identify the PR** as `pr-review` step 1 does.

2. **Read everything**: the PR body (`## Merge evaluation`, `## Merge risk`, `## Decisions`), the head sha, the inline review threads with their resolution state (fetched as `pr-review-respond` step 3 does), and:
   ```
   gh api --paginate repos/{owner}/{repo}/pulls/<number>/reviews
   gh api --paginate repos/{owner}/{repo}/issues/<number>/comments
   ```

3. **Count the review rounds**: the reviews whose body starts with the `pr-review` skill's marker line. Note the latest one's verdict and `commit_id`.

4. **Find what is still open**, from people and skills alike:
   - unresolved threads,
   - questions in any comment that have no answer, including `decision-concern` findings and `pr-review-respond` requests for clarification,
   - blockers listed under `## Merge evaluation` or `**Review items outstanding**`.

   A thread declined with a reason is not open unless someone disputed it.

5. **Recommend the next step** (first match wins):
   - **Answer open questions**: something needs a decision only the user can make. List each question.
   - **Address the comments**: actionable feedback has no fix or reply. Next command: `pr-review-respond`.
   - **Run more reviews**: fewer than two rounds, the latest verdict is **Needs review**, or commits to code, tests or written docs came after the latest review's `commit_id`. Next command: `pr-review-loop`, or `pr-review` if only one review is needed.
   - **Merge**: none of the above. Next command: `/jira-pr-finish <ID>` if the PR has a Jira ID.

6. **Report**: the latest `pr-review` verdict in bold on its own line (or that there is none), the PR URL, the round count, the `## Merge risk` score if the PR has one, what is open, and the recommendation with its reason in one sentence. List unresolved `code-quality` and `nit` findings as optional follow-ups.
