# Report Structure Guidelines

Every report must follow this structure unless the user provides a template that dictates
otherwise. Think of the report as telling a complete story: what the problem is, why it
matters, how to address it, what was done, and what it means going forward.

---

## Document Title

Use a precise, descriptive title at the H1 level that names the specific topic (not just
"Security Report"). Example:

```
# SQL Injection Vulnerability in Login Endpoint — Assessment & Remediation
```

---

## Table of Contents

After the title, include a linked Markdown table of contents. Every H2 and H3 section
should appear in the TOC. Use anchor links so readers can jump directly to sections.

Example format:
```markdown
## Table of Contents

- [Introduction](#introduction)
  - [Why We Chose This Approach](#why-we-chose-this-approach)
- [Document Scope](#document-scope)
- [Technical Analysis](#technical-analysis)
  - [Subsection](#subsection)
- [Discussion & Conclusion](#discussion--conclusion)
  - [What This Set Out to Do](#what-this-set-out-to-do)
  - [The Proposed Solution](#the-proposed-solution)
  - [Conclusion](#conclusion)
```

---

## Introduction

Open with 2–4 paragraphs of prose that set the scene. Cover:
- What problem or situation prompted this report
- Why it matters (business, technical, compliance impact)
- What was tried or considered before arriving at the current approach (if relevant)
- What this document is about and who should read it

Use **bold** to highlight key terms the first time they appear. Keep this section
accessible — a non-technical stakeholder should understand the stakes after reading it.

Include a subsection (H3) called something like **Why We Chose This Approach** or
**Background & Rationale** when there is meaningful context about the decision-making
that led to this work. Use bullet points with bold lead-ins for the key reasons:

```markdown
### Why We Chose This Approach

- **Privacy & Security:** explanation...
- **Reliability:** explanation...
- **Performance:** explanation...
```

---

## Document Scope

A short section (1–3 paragraphs or a brief bulleted list) stating exactly what this
document covers and what its goal is.

Answer these questions explicitly:
- What will the reader learn?
- What decisions does it inform?
- What is explicitly out of scope?

---

## Technical Content Sections (main body)

This is the core of the report. Structure it according to the subject matter.

**For vulnerability / penetration test reports:**
- One section per finding or finding category
- Under each: description, affected component, root cause, proof of concept, risk rating

**For tool / methodology / architecture reports:**
- A high-level section on data sources, infrastructure, or methodology
- Vendor- or component-specific deep-dive subsections, each containing:

  A **Methodology Overview** with key parameters in bold/monospace:
  ```markdown
  **Base URL:** `https://...`
  **Auth:** description of auth method
  **Protocol:** description
  ```

  A structured **table** of API endpoints or configuration items, with category rows
  as section headers within the table:
  ```markdown
  | API Endpoint | Purpose | Data Extracted |
  |---|---|---|
  | **Authentication** | | |
  | `GET /api/v2/endpoint` | description | what is returned |
  ```

  A **Correlation Logic** or **Analysis Steps** subsection using numbered steps with
  bold step names and inline monospace for technical identifiers:
  ```markdown
  1. **Step Name** — explanation with `code` or `endpoint` inline.
  2. **Next Step** — continue the chain.
  ```

**Depth and specificity:** Avoid generic advice. Name the specific tools, commands,
API endpoints, code patterns, configuration attributes, or CVEs involved. Include
code blocks for commands, scripts, or configuration snippets:

````markdown
```bash
Get-ADComputer -Filter {TrustedForDelegation -eq $true} -Properties *
```
````

---

## Discussion & Conclusion

This section wraps up the report with three mandatory sub-sections:

### What This Project Set Out to Do

One or two paragraphs restating the original problem in plain language and why solving
it was important. Write this as if explaining to someone who hasn't read the rest of
the document. This is the "why we did this" in retrospect.

### The Proposed Solution

Describe what was built, implemented, or recommended. Be concrete — name the approach,
the tools or techniques used, and what it achieves. If a process flow is relevant,
include it as a code block (ASCII diagram or structured list):

```
INPUT → Step 1 (NAT Lookup) → Step 2 (Object Resolution) → Step 3 (Policy Validation) → OUTPUT
```

### Conclusion

Close with 1–2 paragraphs that:
- State whether the objective was achieved
- Identify what remains open or requires follow-up
- Suggest the next concrete step or decision the reader should take

---

## Structural Rules

1. **Always include a TOC** — no exceptions
2. **Introduction must be prose** — not bullet points; stakeholders read this first
3. **Document Scope must state what is out of scope** — not just what is covered
4. **Technical sections must be specific** — generic advice is a grading failure
5. **Discussion & Conclusion must have all three subsections** — What/Solution/Conclusion
6. **The title must name the specific subject** — not a category name
