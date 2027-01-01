# claude-skills

Personal [Claude Code](https://claude.com/claude-code) skills. Each folder holds one `SKILL.md`; Claude loads it when a request matches its description.

## Skills

### Git / GitHub

| Skill | What it does |
| --- | --- |
| `git-branch` | Create a new branch off the repo's default branch. |
| `git-commit` | Stage and commit changes with a message that explains why. |
| `git-pr` | Open a GitHub PR against the default branch using `gh`. |
| `git-repo` | Create a new GitHub repo (private by default) using `gh`. |

### Jira

| Skill | What it does |
| --- | --- |
| `jira-create` | Create a Jira issue from a title and description. |
| `jira-list` | List your open Jira issues. |
| `jira-pr-start` | Take a Jira ID, implement it, open a PR, validate, and run two rounds of independent subagent review. Given a status such as `To Do` instead, do this for every issue in it, stacking PRs for blocked issues, then report review and merge order. |
| `jira-pr-finish` | Merge (squash), wrap up, or close a PR, then delete its branch and worktree and update the Jira issue. |

### Pull requests

| Skill | What it does |
| --- | --- |
| `pr-review` | Self-review a PR through reviewer personas (criteria in `pr-review/personas/`), check that the PR's `## Decisions` are kept, and post severity-tagged findings. |
| `pr-review-loop` | Run `pr-review` then `pr-review-respond` for a set number of rounds (default 2), then run `pr-readiness`. |
| `pr-review-respond` | Fix or reply to review comments and declare the PR ready to merge. |
| `pr-readiness` | Check open questions and review rounds, and recommend the next step. |
| `pr-merge-risk` | Score a PR's merge risk (Low / Medium / High). |

## Workflow

Run order. Dashed arrows are optional or repeat steps.

```mermaid
flowchart TB
    subgraph jira [With a Jira ticket]
        direction LR
        create[jira-create] -.-> list[jira-list] -.-> start[jira-pr-start] --> human([Your review]) --> finish[jira-pr-finish]
        human <-. more fixes .-> again[pr-review-loop]
    end

    subgraph manual [Without Jira]
        direction LR
        repo[git-repo] -.-> branch[git-branch] --> commit[git-commit] --> pr[git-pr] --> loop[pr-review-loop] --> merge([Your review and merge])
    end

    jira ~~~ manual
```

### jira-pr-start

![jira-pr-start flow](docs/jira-pr-start.svg)

## Setup

Jira skills use the Atlassian MCP connector, falling back to `curl`. They need:

- `JIRA_SITE_URL`: your Atlassian site, e.g. `yourcompany.atlassian.net`.
- `JIRA_PROJECT_KEY`: project key for `jira-create` and `jira-pr-start` with a status, e.g. `KAN`.

Missing values are requested on first use, except that `jira-pr-start` with a status stops if `JIRA_PROJECT_KEY` is unset. Set it under `env` in the project's `.claude/settings.local.json`.

Git skills need an authenticated `gh` CLI.

## Install

Symlink or copy a skill folder into `~/.claude/skills/`:

```sh
ln -s "$PWD/git-commit" ~/.claude/skills/git-commit
```
