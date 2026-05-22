# Bug Fixer Agents

This directory contains autonomous AI agents for the Jira bug-fix automation pipeline. Each agent handles one focused responsibility and is orchestrated by the **Bug Fixer Agent** master controller.

The pipeline runs **15 steps** across 3 phases — preceded by two safety gates that prevent working on the wrong repo or the wrong ticket type.

See [Architecture.md](./Architecture.md) for the full annotated flow diagram.

## Pipeline at a Glance

| # | Step | Phase |
|---|------|-------|
| 0A | Project Context Guard — verify repo ↔ Jira project match | Pre-flight |
| 0B | Triage Gate — check issue type, status, and assignee | Pre-flight |
| 1 | Fetch Jira ticket | 🟢 Understand |
| 2 | Reproduce bug 🔴 | 🟢 Understand |
| 3 | Investigate root cause | 🟢 Understand |
| 4 | Plan fix | 🟢 Understand |
| 5 | Create branch | 🟡 Fix |
| 6 | Apply fix | 🟡 Fix |
| 7 | Add tests | 🟡 Fix |
| 8 | Validate | 🟡 Fix |
| 9 | Commit | 🚀 Ship |
| 10 | Push branch | 🚀 Ship |
| 11 | Open PR / MR | 🚀 Ship |
| 12 | Update Jira | 🚀 Ship |
| 13 | Print summary | 🚀 Ship |

## Agent Inventory

| Agent | Purpose |
|-------|---------|
| `jira-fetcher` | Fetches Jira ticket details and saves to state |
| `bug-reproducer` | Reproduces the bug at runtime before any fix |
| `bug-investigator` | Finds root cause via code search and git blame |
| `git-brancher` | Creates a clean `bugfix/` branch from `main` |
| `code-fixer` | Applies the minimal targeted fix |
| `fix-validator` | Runs tests to validate the fix |
| `jira-updater` | Comments on and transitions the Jira ticket |
| `pr-creator` | Opens a GitHub Pull Request |
| `gitlab-mr` | Opens a GitLab Merge Request |

The `Bug-fixer-agent` file is the master orchestrator — invoke it with a Jira ticket ID or URL to run the full pipeline.

### Safety Gates

Before any code is touched, the orchestrator runs two guards:

- **Step 0A — Project Context Guard:** reads the local repo identity and the ticket's project key. If they don't match, the run stops immediately with a clear message directing you to the right repo.
- **Step 0B — Triage Gate:** checks that the ticket is a Bug (not a Story/Task/Epic), is Open/To Do (not Done or In Review), and is safely assignable. Mismatches either stop the run or prompt for confirmation.

---

## How to Use — By AI Tool

### Claude Code (Claude)

Agents live in `.claude/agents/`. Claude Code discovers them automatically.

1. Open this repo in Claude Code (CLI or IDE extension).
2. Simply tell Claude:
   ```
   Fix Jira bug PROJ-456
   ```
   or paste the full URL:
   ```
   Fix https://jiraeu.epam.com/browse/PROJ-456
   ```
3. Claude will load `Bug-fixer-agent` as the orchestrator and delegate to sub-agents step by step.

To invoke a single sub-agent directly:
```
Use the jira-fetcher agent to fetch PROJ-456
```

---

### GitHub Copilot (VS Code)

GitHub Copilot agents must live in **`.github/agents/`** (not `.claude/agents/`).

**Setup:**

1. Copy the agents directory to the Copilot location:
   ```bash
   cp -r .claude/agents .github/agents
   ```
2. Each agent file (`agent.md`) is picked up automatically by Copilot Chat when you use `@agent` syntax.

**Usage in Copilot Chat:**

```
@Bug-fixer-agent Fix Jira bug PROJ-456
```

Or invoke a sub-agent directly:
```
@jira-fetcher Fetch ticket PROJ-456
```

> Note: Copilot reads the `agent.md` inside each subfolder as the agent definition. The `Bug-fixer-agent` file (no subfolder) acts as the master — you may rename it to `Bug-fixer-agent/agent.md` if Copilot requires a consistent structure.

---

### Cursor

Agents in Cursor are defined as **Custom Modes** or referenced via `.cursorrules`.

1. Place agent markdown files anywhere accessible (`.claude/agents/` works).
2. In Cursor Chat, paste the contents of `Bug-fixer-agent` as a system prompt for a custom mode, or reference it with:
   ```
   Follow the instructions in .claude/agents/Bug-fixer-agent and fix PROJ-456
   ```

---

## Environment Setup (Required for All Tools)

1. Copy the example env file:
   ```bash
   cp .env.example .env
   ```

2. Fill in your credentials:
   ```
   JIRA_BASE_URL=https://jiraeu.epam.com
   JIRA_API_TOKEN=your_personal_access_token

   # GitHub repos
   GITHUB_TOKEN=ghp_your_token_here

   # GitLab repos (e.g. githyd.epam.com)
   GITLAB_TOKEN=glpat_your_token_here
   ```

3. Install Python dependencies:
   ```bash
   pip install -r .claude/agents/requirements.txt
   ```

4. Verify GitHub CLI auth (if using GitHub):
   ```bash
   gh auth status
   ```

---

## State File

The pipeline writes progress to `.bug-fix-state.json` in the repo root. This file:
- Tracks which step completed (`current_step`)
- Stores reproduction evidence, root cause, branch name, PR URL, etc.
- Allows resuming an interrupted run — just re-invoke the agent with the same ticket ID

**Never commit this file** — it is listed in `.gitignore`.

---

## Jira Workflow Rules

- The agent will transition tickets to **"In Review"** or **"Start Progress"** only.
- It will **never** mark a ticket as "Done" or "Resolved" — that is a human decision after PR review.
- A label `bug-fixer-agent` is added to every ticket touched by this pipeline.
- The pipeline **refuses to run** if the Jira project key does not match the current repo (Step 0A).
- The pipeline **refuses to run** on Story, Task, or Epic tickets — only Bug type is accepted (Step 0B).
- Tickets already In Review or Done will be rejected; tickets assigned to another person require explicit confirmation.
