---
name: jira-pr-start
description: Given a Jira issue ID, read the ticket, implement it in the current repo, and open a PR — branch, commit, push, PR, validation, two rounds of independent subagent review and fixes, all in one. Given a status instead (e.g. "To Do"), do this for every issue in that status, stacking PRs for blocked issues, then report the PRs in review and merge order. Use when asked to "work on KAN-5", "implement this Jira", "do JIRA-123 and open a PR", "work all the To Do tickets", "clear the board", or similar, while already in a directory that contains the relevant code.
---

End-to-end: Jira ticket → implemented code → opened PR. Works in the current directory, which contains the code that needs to change for this ticket; if it isn't a git repo yet, one is created automatically (step 3).

**Jira access:** if `$JIRA_SITE_URL` is unset, do the Setup in `jira-list` first. Prefer the Atlassian MCP connector; fall back to `curl` only when its tools aren't available (see `jira-list`). Get the `cloudId` once per session with `getAccessibleAtlassianResources` and reuse it. The Jira site comes from `$JIRA_SITE_URL` (see Setup in `jira-list`); use the resource whose `url` is `https://$JIRA_SITE_URL`. The curl fallback needs `$JIRA_EMAIL` / `$JIRA_API_TOKEN` and doesn't work in the cloud workspace.

1. **Get the argument.** An issue key such as `KAN-5` runs the flow below for that one issue. Anything else is a status name such as `To Do`: read `batch.md` next to this file and follow it, which runs this flow for each issue in that status. If no argument is given, ask for an issue key or a status.

2. **Fetch the ticket.** If this errors (bad ID, auth failure), stop and report it — don't guess at what the ticket wants.

   **Atlassian MCP:** `getJiraIssue` with `cloudId` and `issueIdOrKey`. The description comes back as markdown, so no flattening is needed.

   **curl fallback:**
   ```
   curl -s -u "$JIRA_EMAIL:$JIRA_API_TOKEN" -H "Accept: application/json" \
     "https://$JIRA_SITE_URL/rest/api/3/issue/<ID>?fields=summary,description,issuetype,status"
   ```
   The `description` field is Atlassian Document Format; flatten it to plain text for reading, e.g.:
   ```
   jq -r '.fields.description.content[]?.content[]?.text // empty' <response>.json
   ```

3. **Ensure a git repo exists.** Run `git status`. If the directory is not a git repo, create one without asking the user: follow the `git-repo` skill, but skip its name/visibility confirmation — use the current directory's name in kebab-case as the repo name and `--private`. Then continue. If it is already a repo, proceed as normal.

4. **Create the branch and a worktree for it.** Use the `EnterWorktree` tool — it creates a new git worktree + branch (branched from the up-to-date default branch) and switches the session into it, so there's no need to run `git-branch`'s manual steps separately. Name it:
   ```
   <JIRA-ID>-<kebab-case-description-from-summary>
   ```
   e.g. `KAN-5-add-dark-mode-toggle`, passed as `EnterWorktree`'s `name`. Keep the Jira ID uppercase as-is. Every step from here on runs inside this worktree.

   **Stacked PR:** if the caller gives a base branch other than the default branch, `EnterWorktree` can't branch from it. Run `git fetch origin <base>` and `git worktree add --no-track -b <name> .claude/worktrees/<name> origin/<base>`, then call `EnterWorktree` with that `path`. Use `<base>` wherever later steps, including `git-pr` and `pr-merge-risk`, say default branch.

5. **Move the Jira issue to "In Progress"** now that work is starting. If no matching transition exists (workflow doesn't have one, or it's already past this status) or the call fails, report it clearly but don't let it block implementation.

   **Atlassian MCP:** list the issue's transitions with `listJiraIssueTransitions` (if it isn't directly callable, find it with `discover` and run it via `executeRead`). Pick the transition whose target status name matches "in progress" case-insensitively, then apply it with `transitionJiraIssue` using that `transitionId`.

   **curl fallback:**
   ```
   curl -s -u "$JIRA_EMAIL:$JIRA_API_TOKEN" -H "Accept: application/json" \
     "https://$JIRA_SITE_URL/rest/api/3/issue/<ID>/transitions"
   ```
   Find the transition id whose target status matches, case-insensitively:
   ```
   jq -r '.transitions[] | select(.to.name | test("in progress"; "i")) | .id'
   ```
   Then apply it:
   ```
   curl -s -u "$JIRA_EMAIL:$JIRA_API_TOKEN" -H "Content-Type: application/json" \
     -X POST -d '{"transition": {"id": "<id>"}}' \
     "https://$JIRA_SITE_URL/rest/api/3/issue/<ID>/transitions"
   ```

6. **Implement the ticket** in the code, using the summary + description as the spec. Keep the change scoped to what the ticket actually asks for — don't expand scope based on assumptions. If the ticket is too vague or ambiguous to implement confidently, stop and ask rather than guessing.

   **Keep a list of decisions** as you go: each high-level decision or expectation that shapes the implementation, whether it comes from the ticket or from the user's answer to one of your questions. Record architectural choices and expectations only, not code details; the diff holds those. Step 8 writes the list into the PR.

7. **Commit**, following `git-commit`'s conventions (stage specific files, never `-A`/`.`, never commit secrets). Prefix the commit message with the Jira ID, e.g.:
   ```
   KAN-5: Add dark mode toggle to settings page
   ```

8. **Push and open the PR by following `git-pr`'s steps** (auth check, push, UI-screenshot detection/capture/upload, PR creation via the REST API) rather than repeating them here — this skill only adds the Jira-specific body content, layered into `git-pr`'s body shape. Before drafting the body, run the `pr-merge-risk` skill as called from `jira-pr-start` and put the `## Merge risk` section it returns into the body:
   ```
   ## Summary
   <1-3 bullets summarizing what the Jira ticket asks for>

   ## Screenshot
   ![UI change](<uploaded image URL>)

   Implements [<JIRA-ID>](https://$JIRA_SITE_URL/browse/<JIRA-ID>).

   <1-2 sentences on *how* it was implemented — ONLY if that's not already obvious from the summary above; skip this entirely if it'd just restate the ticket>

   ## Merge risk
   <the section body from pr-merge-risk: the average score line and the per-criterion table>

   ## Decisions
   Settled with the ticket author and the user. Reviews check that the code keeps them.
   - **<decision>**: <the expectation, in one line> _(ticket | user)_

   ## Test plan
   <the ticket's acceptance command(s), run for real, with their actual output in a code block; unit-test results don't belong here>
   ```
   If there are no decisions beyond what the ticket states, write `None beyond the ticket.` under `## Decisions`; never omit the section.

   (Omit the `## Screenshot` section if `git-pr`'s step didn't produce an image — either the change wasn't UI-affecting, or capture/upload failed.)

   **As soon as the PR exists, write its URL in a message to the user**, with its number and title, before moving on. Validation and review take a while, so the user needs to know which PR is being tracked without waiting for the final report.

9. **Move the Jira issue to "Review"** now that the PR is open, using the same transitions lookup as step 5 but matching "review" on the target status name. Same fallback: report clearly if no matching transition exists or the call fails, without treating it as a fatal error.

   Also **post a comment** noting the PR is open, linking to it. Same non-fatal handling if this fails — report it, don't block the rest of the skill on it.

   **Atlassian MCP:** `addOrEditJiraIssueComment` with `cloudId`, `issueIdOrKey`, and `commentBody: "PR opened: <PR URL>"` (markdown; no ADF needed).

   **curl fallback:** the `body` field needs Atlassian Document Format — write it to a temp file to avoid shell-quoting issues:
   ```json
   {
     "body": {
       "type": "doc",
       "version": 1,
       "content": [
         { "type": "paragraph", "content": [
           { "type": "text", "text": "PR opened: " },
           { "type": "text", "text": "<PR URL>", "marks": [{ "type": "link", "attrs": { "href": "<PR URL>" } }] }
         ] }
       ]
     }
   }
   ```
   ```
   curl -s -u "$JIRA_EMAIL:$JIRA_API_TOKEN" -H "Content-Type: application/json" \
     -X POST -d @<tmpfile>.json \
     "https://$JIRA_SITE_URL/rest/api/3/issue/<ID>/comment"
   ```

10. **Validate before any review.** On the pushed head (`git rev-parse HEAD` equals the PR's `.head.sha`), prove the change works by using it:
    - **Run the app** with the `run` skill and drive it like a user: give it inputs and check its outputs against what the ticket says should happen. Cover each acceptance command from the ticket and each bullet of the ticket's description. A library or a change with no runnable app is driven through its demo or a short script instead; say so in the evidence.
    - **Run the checks**: the project's test suite and linter, whichever exist (see the repo's workflow doc or `pyproject.toml`/`package.json`).

    Record the evidence in the PR description under a `## Validation` section placed after `## Test plan`. Read the current body with `gh api repos/{owner}/{repo}/pulls/<number> --jq .body`, add or replace that section, and write it back with `gh api -X PATCH repos/{owner}/{repo}/pulls/<number> -F body=@<tmpfile>.md`. It lists, per check, the input given, the output observed, and pass or fail, with real output in code blocks:

    ```
    ## Validation
    | Check | Input | Observed | Result |
    |---|---|---|---|
    | <what was exercised> | <command, keys or values given> | <output, trimmed> | pass / fail |
    ```

    Every row must pass before review starts. On a failure, fix it, commit, push, and run the whole step again, replacing the section. If a failure needs a decision only the user can make, stop and ask rather than reviewing a broken PR.

11. **Review and respond, twice.** Run two rounds on the PR just opened, each being `pr-review` followed by `pr-review-respond`. Run round 2 even when round 1 found nothing, so it reviews any fixes round 1 pushed. `pr-review` posts its findings and verdict to the PR; `pr-review-respond` fixes, replies to and resolves them.

    **Run each `pr-review` in a fresh subagent** (the `Agent` tool, `general-purpose`), so the reviewer reads the PR cold, without the author's context: the ticket discussion, the implementation reasoning, earlier review rounds and this conversation. Its prompt is self-contained and holds only:
    - the repo and PR number, and the worktree path so it can read full files,
    - the instruction to run the `pr-review` skill on that PR and post its review, with every persona,
    - a reminder that the PR's `## Decisions` section is binding: it checks the code against it, and raises a question instead of contradicting it,
    - a request to report back the finding counts, the verdict and the review's URL.

    The reviewer judges the PR from its description, diff and linked ticket alone. `pr-review-respond` stays in this thread, because fixing and replying needs the author's context. Use a new subagent for round 2, never a continued one, so it does not inherit round 1's view.

12. **Report back**: the PR URL, the Jira issue URL, which of the two status transitions actually succeeded, whether the PR-link comment posted, the `## Validation` rows and their results, and for each review round its finding counts and verdict, plus a **Recommendation** for the next step, picked from round 2's results (first match wins):
    - **Answer open questions**: a `pr-review-respond` thread is waiting on clarification, or a finding needs a decision only the user can make. List each question.
    - **Run more reviews**: round 2 found or fixed a `security`, `incorrect-implementation` or `bug` finding, so the fixes have not been reviewed. Name the finding.
    - **Merge**: round 2 left nothing outstanding and `pr-review-respond` declared the PR ready. Add the pr-merge-risk score, and `/jira-pr-finish <ID>` as the next command.

    Give the reason in one sentence. The worktree is left on disk (not cleaned up automatically) — only exit/remove it if asked.
