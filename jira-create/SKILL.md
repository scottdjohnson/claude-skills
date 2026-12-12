---
name: jira-create
description: Create a new Jira issue in the user's configured project, asking only for a title and description. Use when asked to "create a Jira", "file a ticket", "add a new issue", "make a JIRA for X", or similar.
---

Create a new issue. Prefer the Atlassian MCP connector; fall back to `curl` only when its tools aren't available (see `jira-list` for the same split). The target site and project come from `$JIRA_SITE_URL` (e.g. `yourcompany.atlassian.net`, no scheme) and `$JIRA_PROJECT_KEY`.

**Defaults — don't ask about these, just use them:**
- Issue type: `Task`
- Component: none — omit the field entirely rather than setting anything, unless the user specifies one.

**What to ask the user for** (if not already given in the request): a **title** (summary) and a **description**. That's it — nothing else is required to file the ticket.

Creating an issue is a real, visible action on the user's Jira account (not easily undone — Jira issues can be deleted but that's an extra step). Confirm the title and description with the user before submitting if either seems incomplete or was only loosely implied, rather than guessing.

## Setup (first run only)

Check that `JIRA_SITE_URL` and `JIRA_PROJECT_KEY` are set: `[ -n "$JIRA_SITE_URL" ] && [ -n "$JIRA_PROJECT_KEY" ]`.

If either is missing, don't fail — ask the user for whichever are missing:
- **`JIRA_SITE_URL`** — their Atlassian site, e.g. `yourcompany.atlassian.net`.
- **`JIRA_PROJECT_KEY`** — the project key to file issues in, e.g. `KAN` (visible in issue keys like `KAN-123`, or under Project Settings).

Then persist them so this only happens once:
- `JIRA_SITE_URL` is the same across projects: detect the shell rc file (`$SHELL` → `~/.zshrc` for zsh, `~/.bashrc` or `~/.bash_profile` for bash) and append an `export` line — append, don't overwrite, and don't duplicate if already set.
- `JIRA_PROJECT_KEY` differs per project: write it under `env` in the current project's `.claude/settings.local.json` (create the file if needed, merge with existing keys). Project settings override a same-named shell export, so a global default in the rc file stays valid for other projects. Don't write it to the rc file.

Also `export` both in the current session so this run can continue immediately, and tell the user what was saved and where.

## Atlassian MCP (preferred)

1. Call `getAccessibleAtlassianResources` once per session and reuse the `cloudId` of the resource whose `url` is `https://$JIRA_SITE_URL`.
2. Call `createJiraIssue` with `cloudId`, `projectKey: "$JIRA_PROJECT_KEY"` (the actual value), `issueType: "Task"`, `summary`, and `description` (plain markdown — no ADF needed).
3. Report back the new issue key and a direct link: `https://$JIRA_SITE_URL/browse/<KEY>`. If the call returns an error or `repairHint`, surface it rather than assuming success.

## curl fallback

Only when the Atlassian MCP tools aren't available. Auth is HTTP Basic with `$JIRA_EMAIL` / `$JIRA_API_TOKEN` env vars; this doesn't work in the cloud workspace.

1. **Verify credentials are set**: `[ -n "$JIRA_EMAIL" ] && [ -n "$JIRA_API_TOKEN" ]`. If missing, stop and tell the user to set them (see `jira-list`).
2. **Build the request body.** The `description` field requires Atlassian Document Format (ADF), not a plain string:
   ```json
   {
     "fields": {
       "project": { "key": "<JIRA_PROJECT_KEY>" },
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
   Substitute the actual `$JIRA_PROJECT_KEY` value for `<JIRA_PROJECT_KEY>`. Write this JSON to a temp file (e.g. in the scratchpad dir) rather than inlining it in the shell command, to avoid quoting/escaping issues with the title or description text.
3. **Create the issue**:
   ```
   curl -s -u "$JIRA_EMAIL:$JIRA_API_TOKEN" -H "Content-Type: application/json" \
     -X POST -d @<tmpfile>.json \
     "https://$JIRA_SITE_URL/rest/api/3/issue"
   ```
4. **Check the response.** Success returns `{"id", "key", "self"}`. Failure returns an `errors` or `errorMessages` object — surface that clearly rather than assuming success.
5. **Report back** the new issue key and link, as above.
