Batch flow for `jira-pr-start`, used when the argument is a status name, e.g. `To Do`. It finds every issue in that status for the project and runs the single-ticket flow in `SKILL.md` on each, in dependency order.

**Project:** `$JIRA_PROJECT_KEY` (e.g. `V80`), set under `env` in the repo's `.claude/settings.local.json`. If it is unset, stop and tell the user to set it; don't guess a project. Jira access (site, `cloudId`, MCP vs curl) follows `SKILL.md`.

1. **List the issues in the status.** Query with `searchJiraIssuesUsingJql`, passing `cloudId`:
   - `jql`: `project = $JIRA_PROJECT_KEY AND status = "<status>" ORDER BY created ASC` (substitute the actual key and the status given)
   - `fields`: `["summary", "description", "comment", "issuelinks"]`
   - `maxResults`: `50`; page with `nextPageToken` until `isLast` is true.

   curl fallback: `GET https://$JIRA_SITE_URL/rest/api/3/search/jql` with the same `jql` and `fields`, as in `jira-list`.

2. **Find the blockers** of each issue, from both:
   - `issuelinks` of type `Blocks` where this issue "is blocked by" the other (`inwardIssue`),
   - instructions in the description or comments, such as "blocked by", "depends on" or "after V80-3".

3. **Plan the order and stacking.** Every issue comes after its blockers; otherwise keep oldest first. For each blocker:
   - `Done`: ignore it.
   - In this batch, or with an open PR: stack on its branch.
   - Anything else: skip the issue and say which blocker has no PR.

   A PR has one base. If an issue has several unmerged blockers, stack on the last one in their chain; if they are not in one chain, skip the issue. Skip issues in a dependency cycle.

4. **Confirm the plan.** Show the keys and summaries in order, what each stacks on and what is skipped, then ask before starting. This opens one PR per issue. If the list is empty, say so and stop.

5. **Run the single-ticket flow for each issue, sequentially**, in the planned order. Never in parallel. For a stacked issue, give it the blocker's PR branch as the base branch. After each one, leave its worktree with `ExitWorktree` and `action: "keep"`.

6. **Don't stop on failure.** If the single-ticket flow fails or stops on an issue, record why, skip the issues stacked on it, and continue with the rest. Collect questions for the final report where the work can continue without the answer.

7. **Report** every issue in the batch, with the PRs in the order to review and merge them: blockers first.

   | Order | Issue | PR | Base | What was done | Merge risk | Next step |
   |---|---|---|---|---|---|---|

   - **What was done**: one sentence.
   - **Next step**: the recommendation from the single-ticket flow (answer open questions, run more reviews, or merge with `/jira-pr-finish <ID>`), with the question or finding it names.

   Below the table, state which PRs form a stack (e.g. `#12 → #13 → #14`, merge left to right) and which are independent and can merge in any order. List skipped and failed issues separately, each with its reason and next step.
