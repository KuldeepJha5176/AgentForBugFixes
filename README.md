# Bug Fixer Agents

This directory contains autonomous AI agents for the Jira bug-fix automation pipeline. Each agent handles one focused responsibility and is orchestrated by the **Bug Fixer Agent** master controller.

The pipeline runs **15 steps** across 3 phases — preceded by two safety gates that prevent working on the wrong repo or the wrong ticket type.

See [Architecture.md](./Architecture.md) for the full annotated flow diagram.

## Pipeline at a Glance

| # | Step | Agent | Phase |
|---|------|-------|-------|
| 0A | Project Context Guard — verify repo ↔ Jira project match | `repo-context-guard` | Pre-flight |
| 0B | Triage Gate — check issue type, status, and assignee | `jira-triager` | Pre-flight |
| 1 | Fetch Jira ticket | `jira-fetcher` | 🟢 Understand |
| 2a | Reproduce bug 🔴 BLOCKING | `bug-reproducer` | 🟢 Understand |
| 2b | Static analysis *(parallel with 2a)* | `static-analyzer` | 🟢 Understand |
| 3 | Correlate & investigate root cause | `bug-investigator` | 🟢 Understand |
| 4 | Plan fix | `fix-planner` | 🟢 Understand |
| 5 | Create branch | `git-brancher` | 🟡 Fix |
| 6a | Apply fix | `code-fixer` | 🟡 Fix |
| 6b | Draft tests *(parallel with 6a)* | `test-drafter` | 🟡 Fix |
| 7 | Wire tests to fix | `test-writer` | 🟡 Fix |
| 8 | Validate | `fix-validator` | 🟡 Fix |
| 9 | Commit | `git-committer` | 🚀 Ship |
| 10 | Push branch | `branch-pusher` | 🚀 Ship |
| 11 | Open PR / MR | `pr-creator` / `gitlab-mr` | 🚀 Ship |
| 12a | Update Jira | `jira-updater` | 🚀 Ship |
| 12b | Notify Slack / Teams *(parallel with 12a)* | `slack-notifier` | 🚀 Ship |
| 12c | Run impact analysis *(parallel with 12a/12b)* | `impact-analyzer` | 🚀 Ship |
| 13 | Generate report *(consumes 12c output)* | `report-generator` | 🚀 Ship |

## Agent Inventory

| Agent | Step | Purpose |
|-------|------|---------|
| `repo-context-guard` | 0A | Verifies repo identity matches the Jira project key |
| `jira-triager` | 0B | Checks issue type, status, and assignee before any work |
| `jira-fetcher` | 1 | Fetches full ticket details and saves to state |
| `bug-reproducer` | 2a | Reproduces the bug at runtime — hard blocking gate |
| `static-analyzer` | 2b | Code search + git blame, runs in parallel with reproduction |
| `bug-investigator` | 3 | Merges runtime evidence + static analysis into root cause |
| `fix-planner` | 4 | Plans minimal fix, assesses risk, refines files_to_change |
| `git-brancher` | 5 | Creates a clean `bugfix/` branch from `main` |
| `code-fixer` | 6a | Applies the minimal targeted fix |
| `test-drafter` | 6b | Drafts test skeleton in parallel with the fix |
| `test-writer` | 7 | Fills assertion bodies, covers bug scenario and acceptance criteria |
| `fix-validator` | 8 | Runs tests and gates the fix (max 3 retries) |
| `git-committer` | 9 | Stages, scans for secrets, and commits |
| `branch-pusher` | 10 | Pushes the bugfix branch to remote origin |
| `pr-creator` | 11 | Opens a GitHub Pull Request via `gh` CLI |
| `gitlab-mr` | 11 | Opens a GitLab Merge Request via Python + API |
| `jira-updater` | 12a | Comments PR link and transitions the Jira ticket |
| `slack-notifier` | 12b | Posts fix-ready notification to Slack / Teams |
| `impact-analyzer` | 12c | Runs structured impact analysis; writes `impact_analysis` to state |
| `report-generator` | 13 | Reads `impact_analysis` from state and generates full markdown report |

The `Bug-fixer-agent` file is the master orchestrator — invoke it with a Jira ticket ID or URL to run the full pipeline.

### Impact Analysis

`impact-analyzer` is a **dedicated independent agent** defined in [`agents/impact-analyzer.md`](./agents/impact-analyzer.md). It runs in parallel with `jira-updater` (12a) and `slack-notifier` (12b) — after the PR exists but before the report is written.

It reads all evidence already in `.bug-fix-state.json` and writes a single structured `impact_analysis` object back to state. `report-generator` (Step 13) reads that object verbatim and embeds it into the markdown report — **it does not recompute anything**.

**10 sections written to `impact_analysis` in state:**

| # | Section | What it computes |
|---|---------|-----------------|
| 1 | Severity classification | P0/P1/P2/P3 from `priority`; business, technical, user impact rating |
| 2 | Impact metrics | MTTR (ticket date → commit), MTTD (`introduced_by_commit` → ticket date), compliance error rate |
| 3 | Customer impact | Users/roles affected, revenue/compliance risk, SLA violations, downtime, data integrity |
| 4 | 5-Whys table | Structured from `investigation_notes`; falls back to recursive derivation from `root_cause` |
| 5 | Monitoring recommendations | Specific log patterns, Sentry exception types, APM traces, Prometheus counters |
| 6 | Blast radius | Dependency tree of affected endpoints/tables; downstream consumers; breaking-change assessment |
| 7 | SRE indicators | SLI / SLO / SLA mapped directly from `acceptance_criteria` |
| 8 | Risk score | Pre-fix and post-fix Risk = Probability × Impact (1–25 scale) |
| 9 | Incident workflow | Trigger → detection → fix → postmortem lifecycle trace |
| 10 | Bug & fix impact summaries | Before/after tables: one row per finding and one row per changed file |

**Why a separate agent?** Keeping impact analysis out of `report-generator` means:
- Either agent can be swapped or improved independently
- `impact_analysis` is available to other consumers (e.g. `jira-updater` can reference the risk score)
- `report-generator` stays focused on formatting, not analysis

### Safety Gates

Before any code is touched, the orchestrator runs two guards:

- **Step 0A — Project Context Guard** (`repo-context-guard`): reads the local repo identity and the ticket's project key. If they don't match, the run stops immediately.
- **Step 0B — Triage Gate** (`jira-triager`): all three checks below must pass or the run stops:
  - **Issue type** must be Bug (Story / Task / Epic → 🛑 stop)
  - **Status** must be Open / To Do (In Progress / In Review / Done / Blocked → 🛑 stop)
  - **Assignee** must be unassigned or the agent (other owner → ⚠️ confirmation required)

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
- Tickets with status In Progress, In Review, Done, or Blocked are rejected outright (Step 0B).
- Tickets assigned to another person require explicit confirmation before proceeding (Step 0B).
