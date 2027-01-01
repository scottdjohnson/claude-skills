---
name: git-pr
description: Open a GitHub pull request from the current (or a specified) branch against the repo's default branch, using the gh CLI under Scott's account. Use when asked to "open a PR", "create a pull request", "make a PR from this branch", "submit this for review", or similar.
---

Open a pull request from a branch using the authenticated `gh` CLI (auth via `GH_TOKEN`). PRs are created through the REST API (`gh api`) rather than `gh pr create`, because `gh pr create` uses GraphQL, which is blocked in the cloud workspace; the REST call works everywhere.

1. **Verify auth**: run `gh auth status`. If it fails, stop and tell the user `GH_TOKEN` isn't set or is invalid.
2. Run in parallel: `git status`, `git diff` (staged + unstaged), whether the current branch tracks a remote and is up to date, and `git log [default-branch]...HEAD` plus `git diff [default-branch]...HEAD` to see the **full** set of commits going into the PR — not just the latest commit.
3. If there are uncommitted changes relevant to the PR, stop and suggest running `git-commit` first rather than opening a PR with a dirty tree.
4. Push the branch if it isn't already pushed or is behind: `git push -u origin <branch-name>`.
5. **If the change affects the UI, capture a screenshot for the PR description.** Check whether the diff (from step 2) touches any UI-relevant file: `.html`, `.css`/`.scss`/`.sass`/`.less`, `.jsx`/`.tsx`/`.vue`/`.svelte`, or anything under a directory like `components/`, `views/`, `pages/`, `templates/`, `public/`, `static/`, `styles/`, `ui/`. Use judgment on top of the heuristic — a `.css` change to a build comment isn't UI-affecting; a markup/style/component change is. If nothing UI-relevant changed, skip straight to step 6.
   - Launch the app using the `run` skill (it already knows how to find and start this project's app). Launch the pushed head with the same input as the test plan (step 6), and confirm the page comes from the process you started, not an older copy still listening on the port.
   - Use the Chrome browser tools to navigate to the changed view and take a screenshot capturing the change. Retake it whenever the test plan's input or the changed view changes later.
   - Upload it so it can be embedded in the PR body:
     ```
     REPO_ID=$(gh api repos/{owner}/{repo} --jq .id)
     curl -s -w '\nHTTP %{http_code}\n' -X POST \
       "https://uploads.github.com/user-attachments/assets?name=<screenshot>.png&content_type=image/png&repository_id=$REPO_ID" \
       -H "Authorization: Bearer $GH_TOKEN" \
       -H "Content-Type: application/octet-stream" \
       --data-binary @<screenshot>.png
     ```
     Success is `201` with a `url` field. All three query parameters are required (without them: `Invalid name for request`), and `name` and `content_type` must match the file (`.jpg` is `image/jpeg`).

     A UI change must not ship without a screenshot. If the upload fails:
     - Read the error, fix the request, and retry. Retry a network or `5xx` error up to twice.
     - If it still fails, commit the image to the branch (e.g. under `docs/`), push, and link it as `https://github.com/<owner>/<repo>/blob/<commit-sha>/<path>?raw=true`.
     - Only if both fail, open the PR without it, and tell the user right away with the exact error.
   - Stop whatever the `run` skill started once the screenshot is captured (or upload has failed and been abandoned) — don't leave a dev server running behind this skill.
6. Draft the PR:
   - Title: under 70 characters, summarizing the change (not the branch name verbatim).
   - Body via heredoc, using this shape (omit the `## Screenshot` section entirely if step 5 didn't produce an image):
     ```
     ## Summary
     <1-3 bullet points, from ALL commits in the branch, not just the last one>

     ## Merge evaluation: Needs review
     Not reviewed yet.

     ## Screenshot
     ![UI change](<uploaded image URL>)

     ## Test plan
     <what the reviewer runs to try the change themselves, as copy-and-paste `sh` blocks>
     ```
     `## Merge evaluation` is kept current by `pr-review` and `pr-review-respond`; don't edit it by hand. The test plan is for the reviewer, not a record of what you ran, and it tries the change in the running app:
     - Leave the test suite and linter out, unless the ticket names one as its acceptance command.
     - Start by telling them to stop any copy of the app already running and close its tab, then name one visible sign that shows the new code is running.
     - Use the project's documented example (README quickstart or sample program) as input. Write your own only when no documented one exercises the change, and then say what they will see it do, including how it ends or loops.
     - Before posting the plan, and after any edit to it, run it exactly as written from a fresh clone.

     Then the steps: check out the branch detached (`git fetch origin <branch> && git checkout --detach FETCH_HEAD`, since the author's worktree may already have the branch), start the app, run the program with the exact input to give, and what they should see. Name any setup they need (env vars, seed data). Create environments with the interpreter version the project requires (`requires-python`, `.nvmrc`, `engines`), such as `python3.12 -m venv --clear .venv`, never a bare `python3`, which may be an older system Python. Give exact commands and expected output, not "verify it works". Make it copy-and-paste: put the commands in fenced `sh` blocks, one block per terminal and a new block wherever the reviewer must stop and look at something. Inside a block write only commands, one per line, with no `$` prompt, no `#` comments (zsh rejects them when pasted) and no placeholders left to fill in. Say which terminal to use and what they should see in plain sentences before or after a block, never inside it.
7. Create it (`{owner}/{repo}` are filled in by `gh api` from the current repo's remote; use the repo's default branch as `base`):
   ```
   gh api repos/{owner}/{repo}/pulls -f title="<title>" -f head="<branch-name>" -f base="<default-branch>" -f body="$(cat <<'EOF'
   <body>
   EOF
   )" --jq .html_url
   ```
8. Report the PR URL that the command prints, and whether a screenshot was attached (or why not, if the change looked UI-affecting but capture/upload failed).
9. Do not merge, close, or push `--force` as part of this skill — it only opens the PR.
