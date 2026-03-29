# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Purpose

This is a **Claude Skills repository** — a collection of custom skill definitions that teach Claude Code how to perform specialized tasks. Each skill lives in its own directory containing a `SKILL.md` file that defines triggers, implementation steps, and API integration details.

## Skill Architecture

Each skill follows this structure:
```
<skill-name>/
└── SKILL.md    # Metadata, trigger phrases, step-by-step implementation guide
```

### SKILL.md Format

Every skill file contains:
- **Metadata block**: name, description, trigger phrases, activation conditions, default output format
- **Step-by-step implementation**: numbered workflow with API calls, data transformation logic, and output generation
- **Error handling**: expected failure modes and how to handle them
- **Dependencies**: required libraries or MCP tools (e.g., `pip install reportlab`, Jira MCP)

## Current Skills

### `regression-test-postmortem`
Generates professional PDF post-mortem reports for regression test cycles by integrating with Jira and Zephyr Scale (ZAPI).

**Triggers:** "analyze the regression run", "regression test report", "post-mortem", "QA summary", "test execution report", "test cycle analysis" — or when user provides Jira Project Key + Fix Version + Test Cycle together.

**Key integrations:**
- Zephyr ZAPI REST (`{JIRA_BASE_URL}/rest/zapi/latest/`) for test execution data
- Jira MCP tools (`jira_get_project`, `jira_search_issues`) for project/defect data
- `reportlab` for PDF generation (`pip install reportlab --break-system-packages`)

**Output:** PDF saved to `/mnt/user-data/outputs/regression_postmortem_{PROJECT_KEY}_{FIX_VERSION}_{YYYYMMDD}.pdf`

## Adding New Skills

1. Create a directory named after the skill (kebab-case)
2. Add a `SKILL.md` with the standard metadata block and implementation steps
3. Document all external dependencies and MCP tools required
