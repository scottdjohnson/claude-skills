---
name: git-commit
description: Stage and commit the current changes with a clear, conventional commit message that explains why the change was made. Use when asked to "commit this", "create a commit", "save these changes", "commit with a good message", or similar.
---

Stage and commit the current working-tree changes.

1. Run in parallel: `git status` (untracked files — never use `-uall`), `git diff HEAD` (staged + unstaged changes to commit), and `git log --oneline -10` (to match this repo's message style/tone).
2. Read the actual diff content, not just file names — the message must reflect what changed, not guess from filenames.
3. Draft a concise 1-2 sentence message focused on **why** the change was made, not a restatement of the diff. Match the repository's existing commit message style (prefix conventions, tense, length) from the `git log` sample.
4. **Never commit anything that looks like a secret** (`.env`, credential files, tokens pasted into code) — flag it to the user instead of staging it.
5. Stage specific files by name (`git add <file> <file>...`) — never `git add -A` or `git add .`, to avoid sweeping in unintended files. If a broad set of changes is intentional, confirm with `git status` after staging before committing.
6. Commit with the message via a heredoc so formatting is preserved:
   ```
   git commit -m "$(cat <<'EOF'
   <concise summary line>

   <optional body explaining why, if non-obvious>
   EOF
   )"
   ```
7. Run `git status` after the commit to confirm a clean result.
8. Only commit when the user has explicitly asked — invoking this skill counts as that ask. Don't push automatically; pushing is handled by `git-pr` or on explicit request.
