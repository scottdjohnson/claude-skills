---
name: jira-create
description: Create a new Jira issue in the user's default project (KAN) on scottdjohnson.atlassian.net, asking only for a title and description. Use when asked to "create a Jira", "file a ticket", "add a new issue", "make a JIRA for X", or similar.
---

Create a new issue. Prefer the Atlassian MCP connector; fall back to `curl` only when its tools aren't available (see `jira-list` for the same split).

**Defaults — don't ask about these, just use them:**
- Project: `KAN` ("Scott's Project") — the only real project. (There's also a `SAM1` example project auto-created by Atlassian; never use it.)
- Issue type: `Task`
- Component: none — `KAN` has no components defined, so omit the field entirely rather than setting anything.

**What to ask the user for** (if not already given in the request): a **title** (summary) and a **description**. That's it — nothing else is required to file the ticket.

Creating an issue is a real, visible action on the user's Jira account (not easily undone — Jira issues can be deleted but that's an extra step). Confirm the title and description with the user before submitting if either seems incomplete or was only loosely implied, rather than guessing.

## Atlassian MCP (preferred)

1. Get the site ID once per session with `getAccessibleAtlassianResources` and reuse the `cloudId`.
2. Call `createJiraIssue` with `cloudId`, `projectKey: "KAN"`, `issueType: "Task"`, `summary`, and `description` (plain markdown — no ADF needed).
3. Report back the new issue key and a direct link: `https://scottdjohnson.atlassian.net/browse/<KEY>`. If the call returns an error or `repairHint`, surface it rather than assuming success.

## curl fallback

Only when the Atlassian MCP tools aren't available. Auth is HTTP Basic with `$JIRA_EMAIL` / `$JIRA_API_TOKEN` env vars; this doesn't work in the cloud workspace.

1. **Verify credentials are set**: `[ -n "$JIRA_EMAIL" ] && [ -n "$JIRA_API_TOKEN" ]`. If missing, stop and tell the user to set them (see `jira-list`).
2. **Build the request body.** The `description` field requires Atlassian Document Format (ADF), not a plain string:
   ```json
   {
     "fields": {
       "project": { "key": "KAN" },
       "issuetype": { "name": "Task" },
       "summary": "<title>",
       "description": {
         "type": "doc",
         "version": 1,
         "content": [
           { "type": "paragraph", "content": [ { "type": "text", "text": "<description>" } ] }
         ]
       }
     }
   }
   ```
   Write this JSON to a temp file (e.g. in the scratchpad dir) rather than inlining it in the shell command, to avoid quoting/escaping issues with the title or description text.
3. **Create the issue**:
   ```
   curl -s -u "$JIRA_EMAIL:$JIRA_API_TOKEN" -H "Content-Type: application/json" \
     -X POST -d @<tmpfile>.json \
     "https://scottdjohnson.atlassian.net/rest/api/3/issue"
   ```
4. **Check the response.** Success returns `{"id", "key", "self"}`. Failure returns an `errors` or `errorMessages` object — surface that clearly rather than assuming success.
5. **Report back** the new issue key and link, as above.
