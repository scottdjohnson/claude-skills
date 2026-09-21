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

4. **Create the branch and a worktree for it.** Use the `EnterWorktree` tool — it creates a new git worktree + branch (branched from the up-to-date default branch) and switches the session into it, so there's no need to run `git-branch`'s manual steps separately. Name it:
   ```
   <JIRA-ID>-<kebab-case-description-from-summary>
   ```
   e.g. `KAN-5-add-dark-mode-toggle`, passed as `EnterWorktree`'s `name`. Keep the Jira ID uppercase as-is. Every step from here on runs inside this worktree.

5. **Move the Jira issue to "In Progress"** now that work is starting:
   ```
   curl -s -u "$JIRA_EMAIL:$JIRA_API_TOKEN" -H "Accept: application/json" \
     "https://scottdjohnson.atlassian.net/rest/api/3/issue/<ID>/transitions"
   ```
   Find the transition id whose target status matches, case-insensitively:
   ```
   jq -r '.transitions[] | select(.to.name | test("in progress"; "i")) | .id'
   ```
   Then apply it:
   ```
   curl -s -u "$JIRA_EMAIL:$JIRA_API_TOKEN" -H "Content-Type: application/json" \
     -X POST -d '{"transition": {"id": "<id>"}}' \
     "https://scottdjohnson.atlassian.net/rest/api/3/issue/<ID>/transitions"
   ```
   If no matching transition exists (workflow doesn't have one, or it's already past this status) or the call fails, report it clearly but don't let it block implementation.

6. **Implement the ticket** in the code, using the summary + description as the spec. Keep the change scoped to what the ticket actually asks for — don't expand scope based on assumptions. If the ticket is too vague or ambiguous to implement confidently, stop and ask rather than guessing.

7. **Commit**, following `git-commit`'s conventions (stage specific files, never `-A`/`.`, never commit secrets). Prefix the commit message with the Jira ID, e.g.:
   ```
   KAN-5: Add dark mode toggle to settings page
   ```

8. **Push and open the PR by following `git-pr`'s steps** (auth check, push, UI-screenshot detection/capture/upload, `gh pr create`) rather than repeating them here — this skill only adds the Jira-specific body content, layered into `git-pr`'s body shape:
   ```
   ## Summary
   <1-3 bullets summarizing what the Jira ticket asks for>

   ## Screenshot
   ![UI change](<uploaded image URL>)

   Implements [<JIRA-ID>](https://scottdjohnson.atlassian.net/browse/<JIRA-ID>).

   <1-2 sentences on *how* it was implemented — ONLY if that's not already obvious from the summary above; skip this entirely if it'd just restate the ticket>

   ## Test plan
   <bulleted checklist>
   ```
   (Omit the `## Screenshot` section if `git-pr`'s step didn't produce an image — either the change wasn't UI-affecting, or capture/upload failed.)

9. **Move the Jira issue to "Review"** now that the PR is open, using the same transitions lookup as step 5 but matching `test("review"; "i")` on `.to.name`. Same fallback: report clearly if no matching transition exists or the call fails, without treating it as a fatal error.

   Also **post a comment** noting the PR is open, linking to it. The `body` field needs Atlassian Document Format (same shape as `jira-create`'s description) — write it to a temp file to avoid shell-quoting issues:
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
     "https://scottdjohnson.atlassian.net/rest/api/3/issue/<ID>/comment"
   ```
   Same non-fatal handling if this fails — report it, don't block the rest of the skill on it.

10. **Report back**: the PR URL, the Jira issue URL, which of the two status transitions actually succeeded, and whether the PR-link comment posted. The worktree is left on disk (not cleaned up automatically) — only exit/remove it if asked.
