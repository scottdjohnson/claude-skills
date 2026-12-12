---
name: jira-pr-finish
description: Merge an open PR (squash, delete branch) and move its linked Jira issue to Done — the closing counterpart to jira-to-pr. Use when asked to "finish this PR", "close out KAN-5", "this PR is done, merge it", "wrap up the ticket", or similar.
---

Closing counterpart to `jira-to-pr`: merges the PR and marks the Jira issue Done. Assumes the PR already exists and has been reviewed — this skill doesn't request review or wait for one.

GitHub calls use the REST API (`gh api`), not `gh pr view`/`gh pr merge`, because those use GraphQL, which is blocked in the cloud workspace. `gh api` fills in `{owner}/{repo}` from the current repo's remote.

If `$JIRA_SITE_URL` is unset, do the Setup in `jira-list` before step 6.

1. **Identify the PR.** If given a PR number/URL, use it. Otherwise infer the number from the current branch:
   ```
   gh api "repos/{owner}/{repo}/pulls?head={owner}:$(git branch --show-current)&state=open" --jq '.[0].number'
   ```
   If no PR is associated with the current branch and none was given, stop and ask. Then fetch its details (the list endpoint omits `mergeable`):
   ```
   gh api repos/{owner}/{repo}/pulls/<number> --jq '{number, title, url: .html_url, branch: .head.ref, sha: .head.sha, state, merged, mergeable, mergeable_state}'
   ```

2. **Identify the linked Jira ID**, needed for step 6. Parse it from the PR title's `<JIRA-ID>:` prefix, or from the branch name (`<JIRA-ID>-...` — strip a leading `worktree-` if the branch was created by `jira-to-pr`'s `EnterWorktree` step). If neither yields a clear ID, ask for it rather than skipping the Jira transition silently.

3. **Verify it's actually mergeable** before touching anything:
   - `state` must be `open` (not already merged/closed).
   - `mergeable` must be `true` — if `false` or `mergeable_state` is `dirty` (conflicts), stop and report; don't attempt to resolve conflicts as part of this skill. If `mergeable` is `null`, GitHub is still computing it — re-fetch after a few seconds.
   - No reviewer's latest review may be `CHANGES_REQUESTED`:
     ```
     gh api repos/{owner}/{repo}/pulls/<number>/reviews --jq 'group_by(.user.login) | map(last | {user: .user.login, state})'
     ```
   - No check runs on the head `sha` may be failing or still running:
     ```
     gh api repos/{owner}/{repo}/commits/<sha>/check-runs --jq '[.check_runs[] | select(.status != "completed" or (.conclusion | IN("success", "skipped", "neutral") | not)) | {name, status, conclusion}]'
     ```
     An empty list is fine (no checks configured).
   If any of these fail, stop and report the specific reason rather than forcing the merge.

4. **Merge it** (squash), then delete the branch:
   ```
   gh api -X PUT repos/{owner}/{repo}/pulls/<number>/merge -f merge_method=squash
   gh api -X DELETE repos/{owner}/{repo}/git/refs/heads/<branch>
   ```
   If the merge call is rejected (branch protection, not mergeable), report GitHub's message and stop. If only the branch deletion fails, report it but treat the merge as done.

5. **Clean up the worktree**, if the session is currently inside one for this branch: use `ExitWorktree` with `action: "remove"`. If it refuses because of uncommitted changes or unmerged commits, stop and confirm with the user before retrying with `discard_changes: true` — never silently discard work. If the session isn't in a worktree for this branch, skip this step.

6. **Move the Jira issue to "Done"**. If no matching transition exists or the call fails, report it clearly — the merge has already happened and isn't undone because of this.

   **Atlassian MCP (preferred):** get the `cloudId` once per session with `getAccessibleAtlassianResources` (the resource whose `url` is `https://$JIRA_SITE_URL`; see Setup in `jira-list`). List the issue's transitions with `listJiraIssueTransitions` (if it isn't directly callable, find it with `discover` and run it via `executeRead`). Pick the transition whose target status name matches "done" case-insensitively, then apply it with `transitionJiraIssue` using that `transitionId`.

   **curl fallback** (only when the MCP tools aren't available; needs `$JIRA_EMAIL` / `$JIRA_API_TOKEN`, see `jira-list`):
   ```
   curl -s -u "$JIRA_EMAIL:$JIRA_API_TOKEN" -H "Accept: application/json" \
     "https://$JIRA_SITE_URL/rest/api/3/issue/<ID>/transitions"
   ```
   Find the transition id whose `.to.name` matches case-insensitively:
   ```
   jq -r '.transitions[] | select(.to.name | test("done"; "i")) | .id'
   ```
   Then apply it:
   ```
   curl -s -u "$JIRA_EMAIL:$JIRA_API_TOKEN" -H "Content-Type: application/json" \
     -X POST -d '{"transition": {"id": "<id>"}}' \
     "https://$JIRA_SITE_URL/rest/api/3/issue/<ID>/transitions"
   ```

7. **Report back**: the merged PR's URL, the Jira issue URL, and confirmation of both the merge and the Done transition (or which one failed, if any).
