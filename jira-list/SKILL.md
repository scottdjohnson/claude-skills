---
name: jira-list
description: List the user's open Jira issues from the user's configured Jira site. Use when asked to "list my Jira issues", "show my open tickets", "what's on my Jira board", "my assigned JIRAs", or similar.
---

List issues currently assigned to the user that aren't done, from `https://$JIRA_SITE_URL` (see Setup). Prefer the Atlassian MCP connector; fall back to `curl` only when its tools aren't available (e.g. a laptop without the connector).

## Setup (first run only)

Check that `JIRA_SITE_URL` is set (e.g. `yourcompany.atlassian.net`, no scheme): `[ -n "$JIRA_SITE_URL" ]`. If it's missing, ask the user for it, append `export JIRA_SITE_URL=...` to their shell rc file (`~/.zshrc` for zsh, `~/.bashrc` or `~/.bash_profile` for bash — append, don't overwrite or duplicate), `export` it in the current session, and tell them what was saved and where. The other Jira skills (`jira-pr-start`, `jira-pr-finish`) rely on this same setup.

## Atlassian MCP (preferred)

1. **Get the site ID** once per session with `getAccessibleAtlassianResources` and reuse the `cloudId` of the resource whose `url` is `https://$JIRA_SITE_URL`.
2. **Query** with `searchJiraIssuesUsingJql`, passing `cloudId`:
   - `jql`: `assignee = currentUser() AND statusCategory != Done ORDER BY updated DESC`
   - `fields`: `["summary", "status", "priority", "issuetype", "project", "updated"]`
   - `maxResults`: `50`
   Page with `nextPageToken` until `isLast` is true.

## curl fallback

Only when the Atlassian MCP tools aren't available. Auth is HTTP Basic with `$JIRA_EMAIL` / `$JIRA_API_TOKEN` env vars; this doesn't work in the cloud workspace, which blocks outbound requests to Atlassian.

1. **Verify credentials are set**: `[ -n "$JIRA_EMAIL" ] && [ -n "$JIRA_API_TOKEN" ]`. If either is missing, stop and tell the user to set them (env vars live in `~/.zshrc`, same pattern as the git-repo/git-pr skills).
2. **Query** `/rest/api/3/search/jql` — the older `/rest/api/3/search` endpoint was removed by Atlassian (as of 2025):
   ```
   curl -s -u "$JIRA_EMAIL:$JIRA_API_TOKEN" -H "Accept: application/json" -G \
     --data-urlencode 'jql=assignee = currentUser() AND statusCategory != Done ORDER BY updated DESC' \
     --data-urlencode 'fields=summary,status,priority,issuetype,project,updated' \
     --data-urlencode 'maxResults=50' \
     "https://$JIRA_SITE_URL/rest/api/3/search/jql"
   ```
3. **Check for an error response** (an `errorMessages` array on auth/JQL/deprecated-endpoint failures) before treating the output as issue data.
4. **Extract rows** with:
   ```
   jq -r '.issues[] | [.key, .fields.issuetype.name, .fields.status.name, .fields.priority.name // "-", .fields.summary, .fields.updated[:10]] | @tsv'
   ```

## Presenting results

- Render a table: key, type, status, priority, summary, updated. Include the issue count (counted from the returned issues; this endpoint has no reliable `total`).
- Link each key as `https://$JIRA_SITE_URL/browse/<KEY>`.
- Surface any error clearly instead of showing an empty list. If there are genuinely zero issues, say so plainly.
