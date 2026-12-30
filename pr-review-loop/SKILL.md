---
name: pr-review-loop
description: Review a PR and address the review, repeated for a set number of rounds (default 2) — each round runs pr-review in a fresh subagent, then pr-review-respond fixes, replies to and resolves the findings. Ends with a recommendation to answer questions, run more reviews, or merge. Called by jira-pr-start after it opens a PR. Use when asked to "review and fix this PR", "run the review loop", "review loop on PR 12", "review until it's clean", or similar.
---

Runs `pr-review` then `pr-review-respond`, round after round, so findings get fixed without a manual hand-off. Like `pr-review`, it works only on PRs you authored.

**Arguments:** a PR number or URL (default: the open PR for the current branch) and a round count (default 2).

1. **Identify the PR** as `pr-review` step 1 does. Confirm the working directory is on the PR's branch (`pr-review-respond` edits it); if not, stop and ask. Note the worktree path.

2. **Run the rounds, in order, never in parallel.** Each round is:

   a. **Review in a fresh subagent** (the `Agent` tool, `general-purpose`), so the reviewer reads the PR cold, without the author's context: the ticket discussion, the implementation reasoning, earlier rounds and this conversation. Its prompt is self-contained and holds only:
      - the repo and PR number, and the worktree path so it can read full files,
      - the instruction to run the `pr-review` skill on that PR and post its review, with every persona,
      - a reminder that the PR's `## Decisions` section is binding: it checks the code against it, and raises a question instead of contradicting it,
      - a request to report back the finding counts, the verdict and the review's URL.

      The reviewer judges the PR from its description, diff and linked ticket alone. Use a new subagent every round, never a continued one, so it does not inherit an earlier round's view.

   b. **Respond in this thread** with `pr-review-respond`, because fixing and replying needs the author's context.

   Run every round even when an earlier one found nothing, so the last round reviews any fixes the earlier ones pushed.

3. **Final review.** If all review items are addressed and the latest `pr-review` verdict is not **Ready to merge**, or commits to code, tests or written docs were pushed after it, run one more review as in step 2a. It gives the verdict. Respond to its findings only if it says **Needs review** for something fixable, and report that those fixes are not reviewed.

4. **Keep going on failure.** If a round's subagent or response fails, record why and continue with the next round. Collect questions for the report where the work can continue without the answer.

5. **Report back**: the latest `pr-review` verdict in bold on its own line (**Ready to merge** or **Needs review**), the PR URL, and for each round its finding counts by severity, verdict, review URL, and what `pr-review-respond` fixed, declined and left waiting. Then a **Recommendation** from the last round's results (first match wins):
   - **Answer open questions**: a `pr-review-respond` thread is waiting on clarification, or a finding or `decision-concern` needs a decision only the user can make. List each question.
   - **Run more reviews**: the verdict is **Needs review**: the last round's fixes have not been reviewed, or a blocking finding is left. Name it.
   - **Merge**: the verdict is **Ready to merge**. Add the `pr-merge-risk` score.

   Give the reason in one sentence.
