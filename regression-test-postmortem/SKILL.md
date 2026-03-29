---
name: regression-test-postmortem
description: >
  Use this skill to generate a professional post-mortem report for a regression test execution,
  pulling data from Jira and Zephyr (ZAPI). Triggers when the user says "analyze the regression run"
  or provides a message containing a Jira Project key, Fix Version, and Test Cycle. Also triggers
  for: regression test report, post-mortem, QA summary, test execution report, or test cycle
  analysis. Always use this skill whenever the user provides a Jira Project + Fix Version +
  Test Cycle combination — even if they don't explicitly ask for a report. Default output is an
  executive-ready PDF.
---

# Regression Test Post-Mortem Report Skill

Generates a polished, executive-ready post-mortem PDF report for a regression test execution cycle,
sourcing test results from **Zephyr for Jira (ZAPI)** and defect data from **Jira** via MCP.

Base URL for all ZAPI calls: `{JIRA_BASE_URL}/rest/zapi/latest/`

---

## Canonical Input Format

The user will provide input in this form:

```
Analyze the regression run
Jira Host: https://yourcompany.atlassian.net
Jira Username: user@example.com
Jira API Token: <token>
Jira Project: ABCD
Fix Version: R1
Test Cycle: <Zephyr Test Cycle name>
```

Parse all six values from the message. Do **not** ask the user for follow-up — proceed directly
to data fetching and report generation.

### Field descriptions

| Field | Description | Example |
|---|---|---|
| `Jira Host` | Base URL of the Jira instance | `https://yourcompany.atlassian.net` |
| `Jira Username` | Atlassian account email | `user@example.com` |
| `Jira API Token` | API token (not password) — user generates this at https://id.atlassian.com/manage-profile/security/api-tokens | `ATATxxxxxxxx` |
| `Jira Project` | Project key | `ABCD` |
| `Fix Version` | Release / fix version name | `R1` |
| `Test Cycle` | Zephyr Test Cycle name exactly as it appears in Jira | `Sprint 5 Regression` |

### Authentication

All ZAPI and Jira REST calls use **HTTP Basic Auth**:
```python
import requests
from requests.auth import HTTPBasicAuth

auth = HTTPBasicAuth(jira_username, jira_api_token)
headers = {"Content-Type": "application/json"}

response = requests.get(
    f"{jira_host}/rest/zapi/latest/cycle",
    params={"projectId": project_id, "versionId": version_id},
    auth=auth,
    headers=headers
)
```

### If any connection fields are missing

If the user omits `Jira Host`, `Jira Username`, or `Jira API Token`, ask for them before
proceeding. Example prompt to user:

> "To connect to Jira, I also need:
> - **Jira Host** (e.g. `https://yourcompany.atlassian.net`)
> - **Jira Username** (your Atlassian email)
> - **Jira API Token** (generate one at https://id.atlassian.com/manage-profile/security/api-tokens)"

Optional override: if the user specifies an output format (e.g. "as a Word doc"), honour it.
Default output is **PDF**.

---

## Workflow Overview

1. **Parse inputs** — Project key, Fix Version, Test Cycle name
2. **Resolve IDs** — Get `projectId`, `versionId`, `cycleId` from ZAPI
3. **Fetch executions** — All test executions in the cycle via ZAPI
4. **Fetch defects** — Bugs linked to executions + Jira JQL query
5. **Analyze** — Compute metrics, classify results, derive recommendations
6. **Generate PDF report**
7. **Present the file**

---

## Step 1: Parse Inputs

Extract from user message:
- `JIRA_HOST` — e.g. `https://yourcompany.atlassian.net`
- `JIRA_USERNAME` — e.g. `user@example.com`
- `JIRA_API_TOKEN` — e.g. `ATATxxxxxxxx`
- `PROJECT_KEY` — e.g. `ABCD`
- `FIX_VERSION` — e.g. `R1`
- `TEST_CYCLE_NAME` — e.g. `Sprint 5 Regression`

Use `HTTPBasicAuth(JIRA_USERNAME, JIRA_API_TOKEN)` for all subsequent API calls.
All API base URLs use `JIRA_HOST` as the root.

---

## Step 2: Resolve IDs via ZAPI

ZAPI requires numeric IDs for project, version, and cycle. Resolve them in sequence.

### 2a. Get projectId
Use the Jira MCP `jira_get_project` tool or:
```
GET {JIRA_BASE_URL}/rest/api/latest/project/{PROJECT_KEY}
→ response.id  (numeric projectId)
```

### 2b. Get versionId
```
GET {JIRA_BASE_URL}/rest/api/latest/project/{PROJECT_KEY}/versions
→ find version where name == FIX_VERSION
→ extract version.id  (numeric versionId)
```

### 2c. Get cycleId
```
GET {JIRA_BASE_URL}/rest/zapi/latest/cycle
  ?projectId={projectId}
  &versionId={versionId}
  &expand=executionSummaries
```

Response is a map of cycleId → cycle object. Find the entry where `name == TEST_CYCLE_NAME`.
Extract the numeric key as `cycleId`.

Example response shape:
```json
{
  "1": { "name": "Sprint 5 Regression", "totalExecutions": 42, ... },
  "2": { "name": "Smoke Tests", ... },
  "recordsCount": 2
}
```

The `-1` key is always "Ad hoc" — skip it.

---

## Step 3: Fetch All Executions in the Cycle

```
GET {JIRA_BASE_URL}/rest/zapi/latest/execution
  ?cycleId={cycleId}
  &projectId={projectId}
  &versionId={versionId}
  &action=expand
  &offset=0
  &sorter=ID:ASC
```

Response fields per execution object:

| Field | Description |
|---|---|
| `id` | Execution ID |
| `executionStatus` | `"1"` PASS, `"2"` FAIL, `"3"` WIP, `"4"` BLOCKED, `"-1"` UNEXECUTED |
| `issueKey` | Test case Jira key (e.g. `ABCD-123`) |
| `summary` | Test case name |
| `executedBy` / `executedByDisplay` | Tester |
| `executedOn` | Execution timestamp |
| `comment` | Failure notes |
| `component` | Component under test |
| `label` | Labels (use to detect Automated vs Manual — see Step 4) |
| `cycleId` / `cycleName` | Cycle reference |

**Pagination**: the response includes `recordsCount`. If total > returned records,
increment `offset` by the page size and repeat until all executions are fetched.

### Status code reference
```
"-1" → UNEXECUTED  (grey  #A0A0A0)
"1"  → PASS        (green #75B000)
"2"  → FAIL        (red   #CC3300)
"3"  → WIP         (amber #F2B000)
"4"  → BLOCKED     (blue  #6693B0)
```

---

## Step 4: Fetch Defects (Automatic)

### 4a. Defects linked to each FAILED execution
For each execution with `executionStatus == "2"` (FAIL):
```
GET {JIRA_BASE_URL}/rest/zapi/latest/execution/{executionId}/defects
```
Response: map of executionId → { issueKey → { key, status, summary } }

Collect all unique defect keys across all failed executions.

### 4b. All bugs under the Fix Version (Jira JQL)
Use Jira MCP `jira_search_issues`:
```jql
project = "{PROJECT_KEY}" AND fixVersion = "{FIX_VERSION}"
AND issuetype = Bug
ORDER BY priority DESC
```

### 4c. Open blockers
```jql
project = "{PROJECT_KEY}" AND fixVersion = "{FIX_VERSION}"
AND issuetype = Bug AND priority in (Blocker, Critical)
AND status != Done
```

Merge results from 4a and 4b (deduplicate by issue key). For each defect collect:
- `key`, `summary`, `priority`, `status`, `assignee`, `created`

---

## Step 5: Analyze & Structure Content

### 5a. Execution Metrics
```python
total      = len(executions)
passed     = sum(1 for e in executions if e["executionStatus"] == "1")
failed     = sum(1 for e in executions if e["executionStatus"] == "2")
wip        = sum(1 for e in executions if e["executionStatus"] == "3")
blocked    = sum(1 for e in executions if e["executionStatus"] == "4")
unexecuted = sum(1 for e in executions if e["executionStatus"] == "-1")

pass_rate  = round(passed / total * 100, 1) if total > 0 else 0
```

### 5b. Automation vs Manual Detection (via Attachments)

For every execution, fetch its attachments:
```
GET {JIRA_BASE_URL}/rest/zapi/latest/attachment/entityAttachments
  ?entityType=EXECUTION
  &entityId={executionId}
```

Response contains a list of attachment objects, each with a `fileName` field.

Classification rule:
```python
def is_automated(attachments):
    for att in attachments:
        name = att.get("fileName", "").lower()
        if name.endswith(".html") or name.endswith(".htm") or name.endswith(".zip"):
            return True
    return False

# Apply to all executions
for execution in executions:
    attachments = fetch_attachments(execution["id"])  # ZAPI call above
    execution["isAutomated"] = is_automated(attachments)

automated = sum(1 for e in executions if e["isAutomated"])
manual    = total - automated
auto_pct  = round(automated / total * 100, 1) if total > 0 else 0
```

**Logic:** if any attachment on the execution has a `.html`, `.htm`, or `.zip` extension
→ **Automated**. Otherwise → **Manual**.

> Note: fetch attachments only for executions that have `executedOn` set (i.e. skip
> UNEXECUTED ones to avoid unnecessary API calls).

### 5b. Defect Analysis
- Group by priority: Blocker / Critical / Major / Minor / Trivial
- Open vs Resolved count
- Flag any defects with no assignee

### 5c. Timeline
- Derive from `executedOn` timestamps across all executions
- Start = earliest executedOn, End = latest executedOn
- If timestamps unavailable, use cycle `startDate`/`endDate` from Step 2c response

### 5d. Recommendations (auto-generated)
| Condition | Recommendation |
|---|---|
| pass_rate < 70% | 🔴 High risk: release not recommended without further stabilisation |
| pass_rate 70–89% | 🟡 Moderate risk: review all failures before sign-off |
| pass_rate ≥ 90% | 🟢 Low risk: proceed to sign-off with noted exceptions |
| auto_pct < 50% | Increase automation coverage to reduce manual effort |
| blocked > 0 | Investigate and resolve blocked tests before next cycle |
| unexecuted > 0 | Complete unexecuted tests or document as out-of-scope |
| open Blockers exist | Escalate immediately — do not release with open Blockers |
| defects with no assignee | Assign all open defects to owners |

---

## Step 6: Generate the PDF Report

Use `reportlab`. Install if needed: `pip install reportlab --break-system-packages`

### Report Structure

1. **Cover Page**
   - Title: `Regression Test Post-Mortem Report`
   - Project: `{PROJECT_KEY}` | Fix Version: `{FIX_VERSION}` | Test Cycle: `{TEST_CYCLE_NAME}`
   - Generated: `{today's date}`
   - "Confidential — For Executive Review"

2. **Executive Summary** (~half page)
   - Narrative: scope tested, overall outcome, key risk, sign-off recommendation

3. **Test Execution Summary**
   - Table: Total / Passed / Failed / WIP / Blocked / Unexecuted (count + %)
   - Table: Automated vs Manual (count + %)
   - Pass rate cell: green (#CCFFCC) ≥ 90%, amber (#FFF0CC) 70–89%, red (#FFCCCC) < 70%

4. **Defects Found**
   - Summary table: count by severity
   - Detailed defect table: Key | Summary | Priority | Status | Assignee
   - Row colours: Blocker=#FFCCCC, Critical=#FFE0CC, Major=#FFF5CC

5. **Test Execution Timeline**
   - Table: date → pass count / fail count / total executed that day
   - Or prose summary if date granularity is unavailable

6. **Recommendations & Action Items**
   - Numbered list: description | urgency (High/Medium/Low) | suggested owner

7. **Appendix** (if ≤ 50 test cases)
   - Full list: Issue Key | Summary | Status | Executed By | Executed On

### PDF boilerplate

```python
from reportlab.lib.pagesizes import A4
from reportlab.platypus import (
    SimpleDocTemplate, Paragraph, Spacer, Table, TableStyle, PageBreak, HRFlowable
)
from reportlab.lib.styles import getSampleStyleSheet, ParagraphStyle
from reportlab.lib import colors
from reportlab.lib.units import cm

NAVY   = colors.HexColor("#003366")
WHITE  = colors.white
LGREY  = colors.HexColor("#F5F5F5")
RED    = colors.HexColor("#FFCCCC")
ORANGE = colors.HexColor("#FFE0CC")
YELLOW = colors.HexColor("#FFF5CC")
GREEN  = colors.HexColor("#CCFFCC")
AMBER  = colors.HexColor("#FFF0CC")

doc = SimpleDocTemplate(
    output_path, pagesize=A4,
    rightMargin=2*cm, leftMargin=2*cm,
    topMargin=2*cm, bottomMargin=2*cm
)
```

Styling rules:
- Table header rows: background=NAVY, text=WHITE, bold
- Data rows: alternate white / LGREY
- Page numbers in footer, right-aligned
- No decorative elements or clipart

### Alternative formats
- **DOCX**: Read `/mnt/skills/public/docx/SKILL.md` first
- **Markdown** / **HTML**: Write directly without reportlab

---

## Step 7: Present the File

Save to `/mnt/user-data/outputs/` and call `present_files`.

Filename:
```
regression_postmortem_{PROJECT_KEY}_{FIX_VERSION}_{YYYYMMDD}.pdf
```

---

## Error Handling

| Situation | Action |
|---|---|
| ZAPI endpoint returns 401/403 | Tell user ZAPI credentials/permissions may be missing |
| cycleId not found for TEST_CYCLE_NAME | Inform user; list available cycle names from Step 2c response |
| versionId not found for FIX_VERSION | Inform user; list available versions |
| No executions returned | Warn cycle may be empty; show cycle summary from Step 2c |
| `executedOn` missing on all executions | Skip timeline; note in report |
| Attachment API returns empty for all executions | Report automation coverage as "Not Available"; note attachments could not be retrieved |
| Fewer than 5 test cases total | Warn user the cycle appears incomplete before generating |

---

## Example User Prompts That Should Trigger This Skill

- "Analyze the regression run\nJira Project : ABCD\nFix Version: R1\nTest Cycle: Sprint 5 Regression"
- "Generate a post-mortem for Jira project XYZ, fix version 2.1, test cycle RC1"
- "Create a regression test report — project DEMO, fix version Q3, test cycle Full Regression"
- "Write up a QA post-mortem for PROJ R4 cycle Release Candidate"
- "Make an executive PDF of our test results — PROJ, R4, test cycle: Smoke+Regression"
