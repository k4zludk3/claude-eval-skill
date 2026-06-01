---
name: eval
description: "Evaluate a prompt before running it: recommends the ideal Claude model, the /effort level, and lists which skills/tools will be used. Use when you want to plan the configuration before running — either by typing /eval followed by your prompt, or by asking to 'evaluate', 'recommend model', 'what effort', 'which skills to use'."
compatibility: Claude Code
metadata:
  version: "1.0"
---

## What to do

Given the prompt to evaluate (the text after `/eval`), **do not execute the task**. Only analyze and respond with the three sections below.

## Required response format

**Recommended model:** [Haiku 4.5 | Sonnet 4.6 | Opus 4.8] — [reason in 1 line]

**Recommended effort:** /effort [low | medium | high | xhigh] — [reason in 1 line]

**Skills / tools:**
- `[name]` — [role it will play in the task]
- *(repeat for each relevant skill)*

---
*Configure `/model` and `/effort` as above and re-send the prompt for execution.*

## Selection criteria

### Models
- **Haiku 4.5** — simple tasks, direct responses, formatting, quick lookups
- **Sonnet 4.6** — most development tasks: code generation, refactoring, tests, moderate analysis
- **Opus 4.8** — deep reasoning, complex architecture, ADRs, decisions with multiple trade-offs, ambiguous problems

### Effort
- **low** — direct answer, one-off question, value lookup
- **medium** — moderate task with 2-4 steps, focused analysis
- **high** — multi-step implementation, multiple files, deploy + tests
- **xhigh** — maximum complexity: new architecture, multiple interdependent components, end-to-end flows

### Common skills / tools
- **Explore agent** — codebase search (classes, files, symbols)
- **Plan agent** — implementation planning before coding
- **WebSearch / WebFetch** — external documentation, references
- **Read / Grep / Glob** — direct file reading and pattern search in repo
- **Bash / PowerShell** — CLI commands, scripts

> **Tip:** If your project has additional MCP servers or custom skills installed, mention them in your `/eval` call so they are included in the recommendation.
