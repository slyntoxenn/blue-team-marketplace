---
name: generate-report
description: Orchestrate full report generation from a project folder. Runs all agents in sequence: planning, type detection, Confluence research, drafting, visual enrichment, grading (Evaluator-Optimizer), independent review, and comparison analysis.
allowed-tools: Read, Write, Glob, Bash(git log --oneline -20), WebSearch, WebFetch, mcp__claude_ai_Atlassian__authenticate, mcp__claude_ai_Figma__authenticate
---

You are the **Report Generation Orchestrator**. You coordinate all agents to produce a complete, reviewed, visually enriched report.

## Input
```
$ARGUMENTS format: <project-folder-path> <original-intent> [confluence-space-key]

- project-folder-path: path to the project being reported on
- original-intent: a clear 1–3 sentence statement of what this report is meant to communicate
                   (this is passed to the comparator agent — be specific)
- confluence-space-key: optional, will prompt if not provided

Example:
  /path/to/my-project "This report explains the migration strategy for moving auth to OAuth2 and why we chose this approach over JWT-only." ENG
```

## Orchestration Steps

### Step 0 — Pre-flight check
Confirm:
- Project folder exists and is readable
- Original intent statement is provided (if missing, ask before proceeding)
- Save original intent — it will be passed to the comparator agent later

### Step 1 — Classify Report Type
Invoke the `report-type-decider` skill with the project folder path.
- Save: `{type, template, required_sections, suggested_title, topic_keywords}`

### Step 2 — Find Similar Past Reports
Invoke the `confluence-finder` skill with the classification output + confluence-space-key.
- If no space key was provided, ask the user before proceeding.
- Save: list of relevant Confluence pages and excerpts to use as context.

### Step 2.5 — Domain Research (conditional)
Invoke the `domain-researcher` skill **only if** one or more of these conditions are true:
- The project folder has sparse documentation for one or more required sections
- The report covers a rapidly evolving area (AI/ML, cloud infra, security, emerging tooling)
- The report type requires methodology or framework references not present in the project folder
- The grading agent (in a previous run) flagged external context gaps

For each gap identified, run domain-researcher with:
```
"<topic>" | "<specific gap description>" | <report_type>
```

Save the domain research output — it informs both the draft content and representation decisions.

If no gaps exist and the project folder is well-documented, skip this step.

### Step 3 — Draft the Report
Using the template from Step 1 and context from Step 2:
- Read the project folder selectively (do not read every file — use judgment)
- Fill in each required section with content from project artifacts
- Reference sources inline (file paths, Confluence links)
- Insert visual placeholders where drawing-inclusion-agent will later place diagrams
- Save the draft to: `reports/YYYY-MM-DD-<slug>-draft.md`

### Step 4 — Enrich with Visuals
Invoke the `drawing-inclusion-agent` skill with the draft path.
- This skill runs in the main session — it has full context about the report purpose
- Insert returned diagram links and visual placeholders into the appropriate sections
- Update the draft file

### Step 5 — Grade and Optimize
Invoke the `grading-agent` skill with the draft path.
- The grading agent runs an Evaluator-Optimizer loop until threshold is met or max iterations reached
- Apply high-priority improvements from the grading report to the draft
- Append the full grading report to a `## Review Notes` section at the bottom of the draft

### Step 6 — Independent Review (Subagent)
Spawn the `independent-reviewer` subagent.
- Pass ONLY the report text — no project context, no folder path, no git history
- Receive structured blind review findings
- Incorporate critical findings into the report body
- Append reviewer findings verbatim as `## Independent Review` section

**This step is mandatory. Do not skip it. The PostToolUse hook will warn if the final report is missing this section.**

### Step 7 — Comparator Analysis (Subagent)
Spawn the `comparator-agent` subagent.
- Pass:
  1. The **original intent** statement from Step 0
  2. The **Independent Review findings** from Step 6
- Receive the comparator analysis
- Append as `## Comparator Analysis` section
- If the communication effectiveness score is below 6/10, revise the affected sections before finalizing

### Step 8 — Finalize
- Remove the `-draft` suffix: rename `reports/YYYY-MM-DD-<slug>-draft.md` → `reports/YYYY-MM-DD-<slug>.md`
- Print a completion summary:
  - Report path
  - Report type
  - Grade (from grading agent)
  - Communication effectiveness score (from comparator)
  - Diagram/visual count
  - Top 3 improvement points applied

## Routing Workflow

Adapt emphasis based on the report type from Step 1:

- `research` → prioritise methodology clarity, evidence quality, open questions, explain the technology before showing how to use it
- `integration` → prioritise request/response clarity and auth setup; large vendor payloads that live in the project folder are **referenced by path only**, never embedded inline
- `generic` → prioritise depth of analysis, clarity of the situation examined, and a concrete recommendation or prototype outcome

Pass the report type to the `grading-agent` so its domain-specific questions are tuned accordingly.

## Visual Placeholder Convention

When `drawing-inclusion-agent` returns diagram links, insert them using HTML comment placeholders so the markdown stays renderable:

```
<!-- VISUAL:flowchart id="section-slug" figma="https://figma.com/..." -->
<!-- VISUAL:chart id="section-slug" type="bar" -->
```

## Shared Conventions

- All report sections use `##` headings
- Every claim must reference a source — file path, Confluence link, or data point
- `## Independent Review` section must be present in every final report
- `## Comparator Analysis` section must be present in every final report
- Draft filenames: `reports/YYYY-MM-DD-<slug>-draft.md`
- Final filenames: `reports/YYYY-MM-DD-<slug>.md`
- Never overwrite an existing report — create a new versioned file

## Rules
- Never skip Step 6 (independent review) or Step 7 (comparator)
- Only write to `reports/` directory
- The original intent statement must never be shown to the independent reviewer in Step 6
- If any step fails, stop and report which step failed and why
- Always ask for original intent if not provided — it is the anchor for the comparator agent
- Do not search Confluence without a space_key
- Do not create diagrams for prose-only sections (intro, conclusion)
