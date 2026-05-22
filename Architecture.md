# Bug-Fix Agent Workflow

Automated 15-step pipeline for resolving Jira tickets — from safety checks to merged PR.

---

## Overview

```
USER: "Fix PROJ-456"
        │
        ▼
┌─────────────────────────┐
│   🔒 STEP 0A: CTX GUARD  │  ← repo ↔ Jira project match
├─────────────────────────┤
│   🔍 STEP 0B: TRIAGE     │  ← type / status / assignee checks
├─────────────────────────┤
│   🟢 PHASE A: UNDERSTAND │
├─────────────────────────┤
│   🟡 PHASE B: FIX        │
├─────────────────────────┤
│   🚀 PHASE C: SHIP       │
└─────────────────────────┘
        │
        ▼
   ✅ PR / MR ready for review
```

---

## 🔒 Step 0A — Project Context Guard
> **Agent:** `repo-context-guard`

Prevents working on a ticket that belongs to a different repo/project.

**Actions:**
- Read local repo identity: `git remote -v` → extract org/repo slug
- Read `.jira-project` or `jira.projectKey` from config
- Extract project key prefix from the ticket ID (e.g. `PROJ` from `PROJ-456`)

**Decision:**

| Result | Action |
|--------|--------|
| repo slug ↔ Jira project key **match** | Continue |
| repo slug ↔ Jira project key **mismatch** | 🛑 Stop — "PROJ-456 belongs to payments-service. You are in auth-service. Switch repo or pick a ticket from THIS project." |

---

## 🔍 Step 0B — Triage Gate
> **Agent:** `jira-triager`

Three fast checks on ticket metadata — no reproduction yet.

### Check 1 — Issue Type

| Type | Action |
|------|--------|
| Bug | Continue |
| Story | 🛑 Stop — "This is a Story, not a Bug" |
| Task | 🛑 Stop — route to task-handler |
| Epic | 🛑 Stop — too large, ask user |
| Sub-task | Fetch parent ticket and re-triage |

### Check 2 — Status

| Status | Action |
|--------|--------|
| Open / To Do | Continue |
| In Progress | 🛑 Stop — "Already in progress" |
| In Review | 🛑 Stop — "PR already exists" |
| Done / Closed | 🛑 Stop — "Already resolved" |
| Blocked | 🛑 Stop — "Blocked — reason: {blocker}" |

### Check 3 — Assignee

| Assignee | Action |
|----------|--------|
| Unassigned | Auto-assign to agent, continue |
| Assigned to agent | Continue |
| Assigned to other | ⚠️ Warn — "Owned by {name}. Proceed?" |

---

## 🟢 Phase A — Understand

### Step 1 · Fetch Jira Ticket
> **Agent:** `jira-fetcher`

- Pull ticket description, comments, and attachments
- Save `reproduction_steps`, `expected_behavior`, `actual_behavior`
- Write state: `current_step = 1`

---

### Step 2a · Reproduce Bug &nbsp;🔴 BLOCKING
> **Agent:** `bug-reproducer`

- **Must** runtime-reproduce — no shortcuts or assumptions
- Capture HTTP status code, logs, DB row, screenshot as evidence
- Maximum **3 attempts** — stop and escalate if all fail
- Write `reproduction_evidence` to state

### Step 2b · Static Analysis *(runs in parallel with 2a)*
> **Agent:** `static-analyzer`

- Code search + `git blame` to trace suspicious paths
- No gate — feeds into Step 3

---

### Step 3 · Correlate & Investigate
> **Agent:** `bug-investigator`
> **Precondition:** `reproduced == true`

- Merge runtime evidence (Step 2a) + static analysis (Step 2b)
- Write `root_cause` to state

---

### Step 4 · Plan Fix
> *(orchestrator reasoning — no agent)*

- List minimal `files_to_change`
- Self-check for risks and side effects

---

## 🟡 Phase B — Fix

### Step 5 · Create Branch
> **Agent:** `git-brancher`

- Verify clean working tree
- Pull latest `main`
- Branch naming: `bugfix/PROJ-456-{slug}`

---

### Step 6a · Apply Fix *(parallel with 6b)*
> **Agent:** `code-fixer`

- Edit **only** the files listed in `files_to_change`
- Match existing code style and conventions

### Step 6b · Draft Tests *(parallel with 6a)*
> **Agent:** `test-drafter`

- Skeleton structure based on Step 4 plan
- Backend → JUnit &nbsp;|&nbsp; Frontend → Jest

---

### Step 7 · Wire Tests to Fix

- Tests **must fail** without the fix applied
- Merge output of Steps 6a and 6b

---

### Step 8 · Validate
> **Agent:** `fix-validator`

- Run `mvn test` (backend) or `npm test` (frontend)
- **Pass** → continue to Phase C
- **Fail** → loop back to Step 6a (max 3 retries)
- 3 consecutive failures → stop and ask user

```
        ┌─────────────────────────────┐
        │  fail → retry Step 6a       │
Step 8 ─┤                             │
        │  pass → continue to Phase C │
        └─────────────────────────────┘
```

---

## 🚀 Phase C — Ship

### Step 9 · Commit
> **Agent:** `git-committer`

- Stage only the intended files
- Scan for secrets before committing
- Use [Conventional Commits](https://www.conventionalcommits.org/) format

---

### Step 10 · Push Branch

```bash
git push -u origin <branch>
```

- Verify push succeeded before proceeding

---

### Step 11 · Open PR / MR

Detect remote automatically:

| Remote URL pattern | Agent used |
|---|---|
| `github.*` | `pr-creator` via `gh` CLI |
| `gitlab.*` | `gitlab-mr` via Python + API |

---

### Step 12a · Update Jira *(parallel with 12b)*
> **Agent:** `jira-updater`

- Post comment with PR / MR link
- Add remote link to ticket
- Transition status → **In Review**
- Apply label: `bug-fixer-agent`

### Step 12b · Notify *(parallel with 12a)*
> **Agent:** `slack-notifier`

- Post to Slack / Teams: "PROJ-456 fix ready for review → {url}"

---

### Step 13 · Summary

Print final report:

| Field | Value |
|---|---|
| Branch | `bugfix/PROJ-456-{slug}` |
| Commit SHA | `abc1234` |
| PR URL | `https://github.com/.../pull/123` |
| Jira URL | `https://yourorg.atlassian.net/browse/PROJ-456` |
| Files changed | list of modified files |
| Tests added | test file names |
| Next steps | reviewer actions |

---

## ✅ Done

> User reviews the PR / MR and merges.

---

## Full Flow at a Glance

```
"Fix PROJ-456"
      │
      ▼
╔══════════════════════════════════════════════════════════════════╗
║  🔒 STEP 0A: PROJECT CONTEXT GUARD        agent: repo-context-guard ║
║                                                                  ║
║  • Read local repo: git remote -v → extract org/repo slug       ║
║  • Read .jira-project or jira.projectKey from config            ║
║  • Extract project key from ticket ID (PROJ-456 → "PROJ")       ║
║                                                                  ║
║  ┌──────────────────────────────────────────────────────────┐   ║
║  │  repo slug ↔ jira project key                            │   ║
║  │  MATCH    → continue                                     │   ║
║  │  MISMATCH → 🛑 STOP                                      │   ║
║  │    "PROJ-456 belongs to payments-service.                │   ║
║  │     You are in auth-service.                             │   ║
║  │     Switch repo or pick a ticket from THIS project."     │   ║
║  └──────────────────────────────────────────────────────────┘   ║
╚══════════════════════════════════════════════════════════════════╝
      │
      ▼  (repo matches)
╔══════════════════════════════════════════════════════════════════╗
║  🔍 STEP 0B: TRIAGE GATE                  agent: jira-triager    ║
║                                                                  ║
║  Fetch ticket metadata only — fast, no reproduction yet          ║
║                                                                  ║
║  Check 1 → Issue Type                                            ║
║  ┌──────────────────────────────────────────────────────────┐   ║
║  │  Bug      → continue                                     │   ║
║  │  Story    → 🛑 STOP  "This is a Story, not a Bug"         │   ║
║  │  Task     → 🛑 STOP  route to task-handler               │   ║
║  │  Epic     → 🛑 STOP  too large, ask user                 │   ║
║  │  Sub-task → fetch parent ticket, re-triage               │   ║
║  └──────────────────────────────────────────────────────────┘   ║
║                                                                  ║
║  Check 2 → Status                                                ║
║  ┌──────────────────────────────────────────────────────────┐   ║
║  │  Open / To Do   → continue                               │   ║
║  │  In Progress    → 🛑 STOP  "Already in progress"          │   ║
║  │  In Review      → 🛑 STOP  "PR already exists"           │   ║
║  │  Done / Closed  → 🛑 STOP  "Already resolved"            │   ║
║  │  Blocked        → 🛑 STOP  "Blocked — reason: {blocker}" │   ║
║  └──────────────────────────────────────────────────────────┘   ║
║                                                                  ║
║  Check 3 → Assignee                                              ║
║  ┌──────────────────────────────────────────────────────────┐   ║
║  │  Unassigned        → auto-assign to agent, continue      │   ║
║  │  Assigned to agent → continue                            │   ║
║  │  Assigned to other → ⚠️  WARN  "Owned by {name}. Proceed?"│  ║
║  └──────────────────────────────────────────────────────────┘   ║
╚══════════════════════════════════════════════════════════════════╝
      │
      ▼  (Bug + Open/To Do + safe assignee — all checks passed)
╔══════════════════════════════════════════════════════════════════╗
║  🟢 PHASE A: UNDERSTAND                                           ║
║                                                                  ║
║  Step 1 ── Fetch Jira Ticket          agent: jira-fetcher        ║
║      │     Pull full description, comments, attachments          ║
║      │     Save reproduction_steps, expected/actual behavior     ║
║      │                                                           ║
║      ├─────────────────────────────────────────┐                ║
║      │                                         │                ║
║      ▼                                         ▼                ║
║  Step 2a ── Reproduce Bug 🔴BLOCKING   Step 2b ── Static         ║
║             agent: bug-reproducer               Analysis         ║
║             MUST runtime-reproduce              agent: static-   ║
║             Capture HTTP, logs,                 analyzer         ║
║             DB row, screenshot                  Code search +    ║
║             3 attempts max → STOP               git blame        ║
║      │                                          │                ║
║      └──────────────┬────────────────────────────┘              ║
║                     │  GATE: reproduced == true                  ║
║                     ▼                                            ║
║             Step 3 ── Correlate & Investigate                    ║
║                       agent: bug-investigator                    ║
║                       Merge runtime evidence +                   ║
║                       static analysis → write root_cause         ║
║                     │                                            ║
║                     ▼                                            ║
║             Step 4 ── Plan Fix                                   ║
║                       (orchestrator reasoning)                   ║
║                       List minimal files_to_change               ║
║                       Self-check risks + side effects            ║
╚══════════════════════════════════════════════════════════════════╝
      │
      ▼
╔══════════════════════════════════════════════════════════════════╗
║  🟡 PHASE B: FIX                                                  ║
║                                                                  ║
║  Step 5 ── Create Branch              agent: git-brancher        ║
║      │     Verify clean tree, pull main                          ║
║      │     Branch: bugfix/PROJ-456-{slug}                        ║
║      │                                                           ║
║      ├─────────────────────────────────────────┐                ║
║      │                                         │                ║
║      ▼                                         ▼                ║
║  Step 6a ── Apply Fix                  Step 6b ── Draft Tests    ║
║             agent: code-fixer                   agent: test-     ║
║             Edit only files_to_change           drafter          ║
║             Match existing style               Skeleton from     ║
║                                                 Step 4 plan      ║
║      │                                          │                ║
║      └──────────────┬────────────────────────────┘              ║
║                     │                                            ║
║                     ▼                                            ║
║             Step 7 ── Wire Tests to Fix                          ║
║                       JUnit (backend) / Jest (frontend)          ║
║                       Test MUST FAIL without the fix             ║
║                     │                                            ║
║                     ▼                                            ║
║             Step 8 ── Validate                  ◄──────┐        ║
║                       agent: fix-validator               │        ║
║                       mvn test / npm test                │        ║
║                       pass → continue                    │        ║
║                       fail → retry Step 6a (max 3x) ─────┘       ║
║                       3 fails → STOP, ask user                   ║
╚══════════════════════════════════════════════════════════════════╝
      │
      ▼
╔══════════════════════════════════════════════════════════════════╗
║  🚀 PHASE C: SHIP                                                 ║
║                                                                  ║
║  Step 9 ── Commit                     agent: git-committer       ║
║      │     Stage only intended files                             ║
║      │     Scan for secrets                                      ║
║      │     Conventional commit format                            ║
║      │                                                           ║
║  Step 10 ── Push Branch                                          ║
║      │      git push -u origin <branch>                          ║
║      │      Verify success before proceeding                     ║
║      │                                                           ║
║  Step 11 ── Open PR / MR                                         ║
║      │      github.* → agent: pr-creator  (gh CLI)               ║
║      │      gitlab.* → agent: gitlab-mr   (Python + API)         ║
║      │                                                           ║
║      ├─────────────────────────────────────────┐                ║
║      │                                         │                ║
║      ▼                                         ▼                ║
║  Step 12a ── Update Jira               Step 12b ── Notify        ║
║              agent: jira-updater                agent: slack-    ║
║              Comment PR link                    notifier         ║
║              Add remote link                    Post to          ║
║              Transition status                  Slack/Teams:     ║
║              Label: bug-fixer-agent             "PROJ-456 fix    ║
║                                                  ready → {url}"  ║
║      │                                          │                ║
║      └──────────────┬────────────────────────────┘              ║
║                     │                                            ║
║                     ▼                                            ║
║             Step 13 ── Summary                                   ║
║                        branch · SHA · PR URL · Jira URL          ║
║                        files changed · tests added · next steps  ║
╚══════════════════════════════════════════════════════════════════╝
      │
      ▼
   ✅ DONE — User reviews PR / MR → merges
```
