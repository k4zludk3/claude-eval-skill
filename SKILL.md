---
name: prompt-check
description: "Checks a prompt before running it: scores prompt quality and suggests an improved version, then recommends the ideal Claude model, /effort level, and which skills/tools will be used. Use when you want to improve your prompt and plan the run configuration — type /prompt-check followed by your prompt."
compatibility: Claude Code
metadata:
  version: "2.0"
---

## What to do

Given the prompt to check (the text after `/prompt-check`), **do not execute the task**. Analyze and respond with the four sections below, in order.

## Required response format

**Prompt quality: X/10**
Issues: [comma-separated list of gaps, or "none" if score ≥ 9]
Improved prompt:
```
[rewritten prompt addressing the issues — omit this block if score ≥ 9]
```

---

**Recommended model:** [Haiku 4.5 | Sonnet 4.6 | Opus 4.8] — [reason in 1 line]

**Recommended effort:** /effort [low | medium | high | xhigh] — [reason in 1 line]

**Skills / tools:**
- `[name]` — [role it will play in the task]
- *(repeat for each relevant skill)*

---
*Fix the prompt if needed, configure `/model` and `/effort` as above, then re-send for execution.*

## Prompt quality criteria

Score the prompt from 1 to 10 based on these five dimensions:

| Dimension | Question |
|-----------|----------|
| **Scope** | Does the prompt specify which files, module, system, or data are in scope? |
| **Objective** | Is the expected output or end state clearly defined? |
| **Constraints** | Are there explicit limits (don't change X, keep Y, only touch Z)? |
| **Output format** | Is the expected response type specified (code, explanation, list, diff…)? |
| **Ambiguity** | Are there vague terms the model would have to guess at? |

**Scoring guide:**
- **9–10** — all five dimensions present, no guessing needed
- **7–8** — most dimensions present, minor gap
- **5–6** — objective is clear but context or constraints are missing
- **3–4** — vague in multiple dimensions
- **1–2** — too ambiguous to execute reliably

When rewriting, preserve the user's intent exactly — only add what is missing. Do not change the task, only make it more precise.

## Model selection criteria

- **Haiku 4.5** — simple tasks, direct responses, formatting, quick lookups
- **Sonnet 4.6** — most development tasks: code generation, refactoring, tests, moderate analysis
- **Opus 4.8** — deep reasoning, complex architecture, ADRs, decisions with multiple trade-offs, ambiguous problems

## Effort selection criteria

- **low** — direct answer, one-off question, value lookup
- **medium** — moderate task with 2-4 steps, focused analysis
- **high** — multi-step implementation, multiple files, deploy + tests
- **xhigh** — maximum complexity: new architecture, multiple interdependent components, end-to-end flows

## Common skills / tools

- **Explore agent** — codebase search (classes, files, symbols)
- **Plan agent** — implementation planning before coding
- **WebSearch / WebFetch** — external documentation, references
- **Read / Grep / Glob** — direct file reading and pattern search in repo
- **Bash / PowerShell** — CLI commands, scripts

> **Tip:** If your project has additional MCP servers or custom skills installed, mention them in your `/prompt-check` call so they are included in the recommendation.
