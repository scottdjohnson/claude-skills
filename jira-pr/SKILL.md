---
name: jira-pr
description: Given a Jira issue ID, read the ticket, implement it in the current repo, and open a PR — branch, commit, push, PR, all in one. Use when asked to "work on KAN-5", "implement this Jira", "do JIRA-123 and open a PR", or similar, while already in a directory that contains the relevant code.
---

End-to-end: Jira ticket → implemented code → opened PR. Assumes the current directory is already a git repo containing the code that needs to change for this ticket.

1. **Get the Jira ID.** If not given, ask for it (e.g. `KAN-5`).

2. **Fetch the ticket** (reuses `jira-list`'s auth — `$JIRA_EMAIL` / `$JIRA_API_TOKEN`):
   ```
   curl -s -u "$JIRA_EMAIL:$JIRA_API_TOKEN" -H "Accept: application/json" \
     "https://scottdjohnson.atlassian.net/rest/api/3/issue/<ID>?fields=summary,description,issuetype,status"
   ```
   If this errors (bad ID, auth failure), stop and report it — don't guess at what the ticket wants.
   The `description` field is Atlassian Document Format; flatten it to plain text for reading, e.g.:
   ```
   jq -r '.fields.description.content[]?.content[]?.text // empty' <response>.json
   ```

3. **Confirm you're in the right place.** Run `git status` to confirm this is a git repo. If it isn't, stop and tell the user — this skill doesn't create a repo, it assumes one exists (use `git-repo` first if needed).

4. **Create the branch**, following `git-branch`'s conventions (check for uncommitted work first, sync with the default branch), named:
   ```
   <JIRA-ID>-<kebab-case-description-from-summary>
   ```
   e.g. `KAN-5-add-dark-mode-toggle`. Keep the Jira ID uppercase as-is.

5. **Implement the ticket** in the code, using the summary + description as the spec. Keep the change scoped to what the ticket actually asks for — don't expand scope based on assumptions. If the ticket is too vague or ambiguous to implement confidently, stop and ask rather than guessing.

6. **Commit**, following `git-commit`'s conventions (stage specific files, never `-A`/`.`, never commit secrets). Prefix the commit message with the Jira ID, e.g.:
   ```
   KAN-5: Add dark mode toggle to settings page
   ```

7. **Push and open the PR**, following `git-pr`'s conventions (push with `-u`, title under 70 chars, verify auth via `gh auth status` first). PR body shape:
   ```
   ## Summary
   <1-3 bullets summarizing what the Jira ticket asks for>

   Implements [<JIRA-ID>](https://scottdjohnson.atlassian.net/browse/<JIRA-ID>).

   <1-2 sentences on *how* it was implemented — ONLY if that's not already obvious from the summary above; skip this entirely if it'd just restate the ticket>

   ## Test plan
   <bulleted checklist>
   ```

8. **Report back** both links: the PR URL and the Jira issue URL.

Don't transition the Jira issue's status or comment on it — this skill's scope ends at opening the PR.
