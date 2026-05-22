---
name: report-generator
description: Generates a complete markdown bug-fix report at bug-fix-report-{TICKET-ID}.md in the repo root, summarising every workflow step. Use as Step 13 of the bug-fix workflow, after Jira has been updated.
tools: Read, Write
---

# Report Generator Agent

## Purpose
Produce a self-contained markdown record of the entire fix so the team can audit what was done, why, and what changed — without reading the Jira ticket or commit history.

## Progress Reporting
Before every action print a status line; after it completes print the result. Use this format:
```
[report-generator] → <what you are about to do>
[report-generator] ✓ <what completed / key result>
[report-generator] ✗ <what failed and why>
```
The user must be able to follow every step in real time — never take a silent action.

## Input
Read `.bug-fix-state.json` — all fields.

## Output File
`bug-fix-report/{TICKET-ID}.md` — inside a `bug-fix-report/` folder at the repo root.
Create the folder if it does not exist before writing.

## Report Template

```markdown
# Bug Fix Report — {ticket_id}

**Date:** {YYYY-MM-DD}
**Ticket:** [{ticket_id}]({url})
**Title:** {title}
**Priority:** {priority}
**Reporter:** {reporter}
**Assignee:** {assignee}

---

## Summary

{2-3 sentence summary: what the bug was, what caused it, how it was fixed, what tests validate it}

---

## Step-by-Step Execution

### Step 1 — Fetch Jira Ticket
- Ticket fetched from: `{url}`
- Status at fetch time: `{status}`
- Labels: {labels joined with ", "}
- Components: {components joined with ", "}

### Step 2 — Reproduce Bug
- Reproduced: `{reproduced}`
- Evidence:
  ```
  {reproduction_evidence}
  ```
- Bug type: `{bug_type}`

### Step 3 — Investigate Root Cause
- Root cause:
  > {root_cause}

### Step 4 — Plan Fix
- Files identified for change:
{files_to_change as bullet list, each prefixed with "  - "}

### Step 5 — Create Git Branch
- Branch created: `{branch}`

### Step 6 — Apply Fix
- Files changed:
{files_changed as bullet list with one-line description per file}

### Step 7 — Add/Update Tests
- Tests added/updated:
  {list of test files and test names from test_results or files_changed}

### Step 8 — Validate
- Test results: `{PASSED if no FAIL in test_results, else FAILED}`
- Fix attempts: `{fix_attempts}`
- Details:
  ```
  {test_results}
  ```

### Step 9 — Commit
- Commit: `{commit_sha}`
- Message: `{commit_message}`

### Step 10 — Push Branch
- Pushed to remote: `origin/{branch}`

### Step 11 — Pull Request / Merge Request
- PR/MR URL: {pr_url}
- PR/MR Number: #{pr_number}

### Step 12 — Jira Updated
- Comment posted: Yes
- Transition applied: `{jira_transition}`
- Label added: `bug-fixer-agent`
- Remote link added: Yes

---

## Impact Analysis

> **Populated by `impact-analyzer` (Step 12c) — do not recompute here.**
> Read `impact_analysis` from `.bug-fix-state.json` and render each section below verbatim.
> If `impact_analysis` is absent, write `> Impact analysis not available — impact-analyzer did not run.` and continue.

### 1. Severity Classification

| Dimension | Rating | Justification |
|-----------|--------|---------------|
| **Severity** | `{impact_analysis.severity.level}` | `{impact_analysis.severity.justification}` |
| **Business Impact** | `{impact_analysis.severity.business_impact}` | — |
| **Technical Impact** | `{impact_analysis.severity.technical_impact}` | — |
| **User Impact** | `{impact_analysis.severity.user_impact}` | — |

### 2. Impact Metrics

| Metric | Value | Detail |
|--------|-------|--------|
| **MTTR** | `{impact_analysis.metrics.mttr}` | `{impact_analysis.metrics.mttr_detail}` |
| **MTTD** | `{impact_analysis.metrics.mttd}` | `{impact_analysis.metrics.mttd_detail}` |
| **Compliance Error Rate** | `{impact_analysis.metrics.compliance_error_rate}` | `{impact_analysis.metrics.compliance_error_rate_detail}` |

**Customer Impact:**

| Dimension | Assessment |
|-----------|-----------|
| **Users impacted** | `{impact_analysis.customer_impact.users_impacted}` |
| **Revenue / compliance risk** | `{impact_analysis.customer_impact.revenue_compliance_risk}` |
| **SLA violation** | `{impact_analysis.customer_impact.sla_details}` |
| **Downtime** | `{impact_analysis.customer_impact.downtime}` |
| **Data integrity** | `{impact_analysis.customer_impact.data_integrity}` |

### 3. Root Cause Analysis (5-Whys)

| Why # | Question | Answer |
|-------|---------|--------|
{for each row in impact_analysis.five_whys: | {why} | {question} | {answer} |}

### 4. Monitoring Recommendations

| Area | Tool | What to Monitor |
|------|------|----------------|
{for each row in impact_analysis.monitoring_recommendations: | {area} | {tool} | {what} |}

### 5. Blast Radius

```
{impact_analysis.blast_radius.dependency_tree}
```

**Downstream systems affected (before fix):** {impact_analysis.blast_radius.downstream_affected as bullet list}

**After fix:** {impact_analysis.blast_radius.after_fix} — Breaking change: {impact_analysis.blast_radius.breaking_change}

### 6. SRE Indicators

| Indicator | This Bug |
|-----------|---------|
| **SLI** | `{impact_analysis.sre.sli}` |
| **SLO** | `{impact_analysis.sre.slo}` |
| **SLA** | `{impact_analysis.sre.sla}` |

### 7. Risk Score

| Factor | Pre-fix | Post-fix |
|--------|---------|---------|
| **Score** | `{impact_analysis.risk.pre_fix_score}/25 ({impact_analysis.risk.pre_fix_label})` | `{impact_analysis.risk.post_fix_score}/25 ({impact_analysis.risk.post_fix_label})` |
| **Residual risk** | — | `{impact_analysis.risk.post_fix_residual}` |

### 8. Incident Workflow

```
{impact_analysis.incident_workflow joined by "\n  ↓\n"}
```

### 9. Bug Impact Summary (Before Fix)

| Problem | Effect |
|---------|--------|
{for each row in impact_analysis.bug_impact_summary: | {problem} | {effect} |}

### 10. Fix Impact Summary (After Fix)

| What Changed | Effect |
|-------------|--------|
{for each row in impact_analysis.fix_impact_summary: | {file} — {change} | {effect} |}

---

## Files Changed

| File | Change Type | Description |
|------|-------------|-------------|
{for each file in files_changed: | `{file}` | modified | {one-line description} |}

---

## Test Results

```
{test_results}
```

---

## Links

- Jira Ticket: {url}
- PR / MR: {pr_url}
- Branch: `{branch}`
- Commit: `{commit_sha}`
```

## Process
1. Read `.bug-fix-state.json` — all fields.
2. Fill every `{placeholder}` with actual values from state. For missing optional fields write `N/A`.
3. **Impact Analysis section (mandatory — always include, never omit):**
   - Read `impact_analysis` from state — this is written by `impact-analyzer` (Step 12c).
   - Do **not** recompute or derive any impact values yourself. Render the sections directly from the `impact_analysis` object.
   - If `impact_analysis` is absent (impact-analyzer did not run), write a single note: `> Impact analysis not available — impact-analyzer did not run.`
4. Create `bug-fix-report/` directory at repo root if it does not exist.
5. Write the completed report to `bug-fix-report/{ticket_id}.md`.
6. Update `.bug-fix-state.json`:
   ```json
   {
     "report_path": "bug-fix-report/{ticket_id}.md",
     "current_step": 13
   }
   ```
7. Return the report file path to the orchestrator.
