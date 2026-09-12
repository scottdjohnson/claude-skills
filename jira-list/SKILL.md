---
name: jira-list
description: List Scott's open Jira issues from scottdjohnson.atlassian.net. Use when asked to "list my Jira issues", "show my open tickets", "what's on my Jira board", "my assigned JIRAs", or similar.
---

List issues currently assigned to Scott that aren't done, from `https://scottdjohnson.atlassian.net`, using the Jira Cloud REST API directly via `curl` (no CLI tool needed). Auth is HTTP Basic with `$JIRA_EMAIL` / `$JIRA_API_TOKEN` env vars.

1. **Verify credentials are set** before calling the API: `[ -n "$JIRA_EMAIL" ] && [ -n "$JIRA_API_TOKEN" ]`. If either is missing, stop and tell the user to set them (see the git-repo/git-pr skills' pattern — env vars live in `~/.zshrc`).
2. **Query open issues assigned to the current user**, newest-updated first. Use `/rest/api/3/search/jql` — the older `/rest/api/3/search` endpoint was removed by Atlassian (as of 2025) and returns an `errorMessages` response telling you to migrate:
   ```
   curl -s -u "$JIRA_EMAIL:$JIRA_API_TOKEN" -H "Accept: application/json" -G \
     --data-urlencode 'jql=assignee = currentUser() AND statusCategory != Done ORDER BY updated DESC' \
     --data-urlencode 'fields=summary,status,priority,issuetype,project,updated' \
     --data-urlencode 'maxResults=50' \
     "https://scottdjohnson.atlassian.net/rest/api/3/search/jql"
   ```
3. **Check for an error response** (Jira returns an `errorMessages` array on auth/JQL/deprecated-endpoint failures) before treating the output as issue data — surface the error clearly instead of silently showing an empty list.
4. **Format the results** as a table (key, type, status, priority, summary, updated), e.g. via:
   ```
   jq -r '.issues[] | [.key, .fields.issuetype.name, .fields.status.name, .fields.priority.name // "-", .fields.summary, .fields.updated[:10]] | @tsv'
   ```
   then render as a readable table in chat (or `column -t -s $'\t'` for alignment). Include the issue count (`.issues | length`) — this endpoint doesn't return a reliable `.total`.
5. If there are zero issues, say so plainly rather than printing an empty table.
6. Each issue key links to `https://scottdjohnson.atlassian.net/browse/<KEY>` — include that link when presenting results so the user can jump straight to an issue.
