# Blue Team Network — Report Generation Plugin

A Claude Code plugin that generates structured reports from project folders.
Works in both **Claude Code CLI** and **Claude Desktop**.

---

## Installation

### Claude Code CLI
```bash
claude plugin install /path/to/Blue-Team-Network-Report-Generation
```

Or from the GitHub repo:
```bash
claude plugin install https://github.com/slyntoxenn/report-generation --plugin-dir Blue-Team-Network-Report-Generation
```

### Claude Desktop
Open Settings → Plugins → Install from URL or local path → point to this folder.

---

## Usage

Skills are namespaced under `blue-team-network-report-generation:`.

### Plan before writing
```
/blue-team-network-report-generation:plan-report /path/to/project [confluence-space-key]
```

### Generate a report
```
/blue-team-network-report-generation:generate-report /path/to/project "Your intent statement" [confluence-space-key]
```

**Example:**
```
/blue-team-network-report-generation:generate-report ~/projects/auth-migration "This report explains why we moved to OAuth2 and how token refresh was implemented." ENG
```

---

## What it does

| Step | Agent / Skill | What happens |
|---|---|---|
| 1 | `report-type-decider` | Classifies project as `research`, `integration`, or `generic` |
| 2 | `confluence-finder` | Searches Confluence for similar past reports |
| 2.5 | `domain-researcher` | Web search for domain gaps (conditional) |
| 3 | Orchestrator | Drafts report using the matching template |
| 4 | `drawing-inclusion-agent` | Adds Figma diagrams and charts |
| 5 | `grading-agent` | Iterative grading loop until quality threshold |
| 6 | `independent-reviewer` | Blind review — isolated subagent, no project context |
| 7 | `comparator-agent` | Compares original intent vs. what reviewer understood |
| 8 | Orchestrator | Writes final report to `reports/` |

---

## Required MCP Servers

Authenticate these on first use (`/mcp`):
- **Atlassian** — Confluence access for finding similar past reports
- **Figma** — diagram generation for visual enrichment

---

## Hooks (manual setup required)

The plugin does not install hooks automatically. To enable the built-in guards,
add the following to your project's `.claude/settings.json`:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "description": "Confluence scope guard: require space_key on all Atlassian MCP calls",
        "matcher": "mcp__claude_ai_Atlassian__",
        "hooks": [
          {
            "type": "command",
            "command": "INPUT=$(cat); TOOL=$(echo \"$INPUT\" | jq -r '.tool_name'); SPACE=$(echo \"$INPUT\" | jq -r '.tool_input.space_key // empty'); if [[ -z \"$SPACE\" ]]; then echo \"[Hook: confluence-guard] Blocked '$TOOL' — must include space_key.\" >&2; exit 2; fi"
          }
        ]
      },
      {
        "description": "Write target guard: only allow writes inside reports/",
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "INPUT=$(cat); FILE=$(echo \"$INPUT\" | jq -r '.tool_input.file_path // empty'); if [[ -n \"$FILE\" && \"$FILE\" != */reports/* && \"$FILE\" != *\".claude/*\" && \"$FILE\" != */templates/* && \"$FILE\" != */CLAUDE.md ]]; then echo \"[Hook: write-target-guard] Blocked write to '$FILE'.\" >&2; exit 2; fi"
          }
        ]
      }
    ],
    "PostToolUse": [
      {
        "description": "Reviewer enforcement: warn if final report is missing Independent Review section",
        "matcher": "Write",
        "hooks": [
          {
            "type": "command",
            "command": "INPUT=$(cat); FILE=$(echo \"$INPUT\" | jq -r '.tool_input.file_path // empty'); if [[ \"$FILE\" == */reports/*.md && \"$FILE\" != *-draft* ]]; then CONTENT=$(echo \"$INPUT\" | jq -r '.tool_input.content // empty'); if ! echo \"$CONTENT\" | grep -q '## Independent Review'; then echo \"[Hook: reviewer-enforcement] Warning: final report missing '## Independent Review' section.\" >&2; fi; fi"
          }
        ]
      }
    ]
  }
}
```

---

## Report Types

| Type | When used |
|---|---|
| `research` | New topic or technology not studied before internally |
| `integration` | 3rd party API/SDK integration with request/response docs |
| `generic` | Analysis, prototyping, situation examination |

---

## Templates

Report structure guidelines and per-type templates are in the `templates/` folder.
All reports follow the canonical arc defined in `templates/report-structure.md`:

```
Title → TOC → Introduction → Document Scope → Technical Body
  → Discussion & Conclusion (What / Solution / Conclusion)
```
