# /prompt-check — Claude Code Skill

A Claude Code skill that **checks your prompt before you run it**, combining two things in one command:

1. **Prompt quality review** — scores your prompt (1–10), identifies gaps, and suggests an improved version
2. **Run configuration** — recommends the ideal Claude model, `/effort` level, and which skills/tools will be used

Use it to sharpen vague prompts and avoid over- or under-spending on a task.

---

## Installation

Claude Code skills live under `~/.claude/skills/<skill-name>/SKILL.md`.

### Option A — Copy manually

```bash
mkdir -p ~/.claude/skills/prompt-check
curl -fsSL https://raw.githubusercontent.com/k4zludk3/claude-prompt-check/main/SKILL.md \
  -o ~/.claude/skills/prompt-check/SKILL.md
```

### Option B — Clone and symlink (easier to update)

```bash
git clone https://github.com/k4zludk3/claude-prompt-check.git ~/claude-prompt-check
mkdir -p ~/.claude/skills/prompt-check
ln -s ~/claude-prompt-check/SKILL.md ~/.claude/skills/prompt-check/SKILL.md
```

### Windows (PowerShell)

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.claude\skills\prompt-check"
Invoke-WebRequest -Uri "https://raw.githubusercontent.com/k4zludk3/claude-prompt-check/main/SKILL.md" `
  -OutFile "$env:USERPROFILE\.claude\skills\prompt-check\SKILL.md"
```

After installing, restart Claude Code (or start a new session) for the skill to be picked up.

---

## Usage

Type `/prompt-check` followed by your prompt:

```
/prompt-check refactor the auth module to use JWT
```

Claude responds with a structured review — **without executing the task**:

```
Prompt quality: 6/10
Issues: missing scope (which files?), no output format specified, no constraints
Improved prompt:
  Refactor src/auth/ to replace session-based auth with JWT (RS256).
  Keep the existing User model. Add unit tests for the token generation
  and validation functions. Do not change the public API surface.

---

Recommended model: Sonnet 4.6 — standard multi-file refactor with tests
Recommended effort: /effort high — touches multiple files, requires both implementation and tests
Skills / tools:
- `Explore agent` — locate auth module files and existing test structure
- `Plan agent` — plan the refactor before coding
- `Read / Grep` — read current implementation details
- `Bash` — run tests after changes

Fix the prompt if needed, configure /model and /effort as above, then re-send for execution.
```

Copy the improved prompt (if any), set `/model` and `/effort`, and run.

---

## How it works

### Prompt quality scoring

The skill evaluates five dimensions:

| Dimension | Question |
|-----------|----------|
| **Scope** | Which files, module, system, or data are in scope? |
| **Objective** | Is the expected output or end state clearly defined? |
| **Constraints** | Are there explicit limits (don't change X, keep Y)? |
| **Output format** | Is the response type specified (code, explanation, diff…)? |
| **Ambiguity** | Are there vague terms the model would have to guess at? |

Scores of 9–10 skip the improved prompt block.

### Run configuration

| Dimension | Options | Key signals |
|-----------|---------|-------------|
| **Model** | Haiku 4.5 · Sonnet 4.6 · Opus 4.8 | Complexity, ambiguity, reasoning depth |
| **Effort** | low · medium · high · xhigh | Steps, files touched, interdependencies |
| **Tools** | Explore · Plan · Read · Grep · Bash · WebSearch · … | What the task needs to navigate and execute |

---

## Using without Claude Code (Claude web / API)

Skills are a Claude Code feature, but you can use this skill anywhere:

1. Open `SKILL.md` from this repo
2. Copy everything after the frontmatter (below the second `---`)
3. Paste it as the **system prompt** (or at the top of your first message) in Claude.ai or your API call
4. Send your prompt as the user message

The behaviour is identical — you just won't have the `/prompt-check` shortcut.

---

## Customising for your project

The skill ships with a generic tool list. If your project has additional MCP servers or custom skills, mention them in your call:

```
/prompt-check deploy the updated Flow to UAT and run regression tests
(project has MCP salesforce-dx and a deploying-metadata skill)
```

Claude will include them in the recommendation.

To make this permanent, fork the repo and add your project-specific tools to the *Common skills / tools* section of `SKILL.md`.

---

## Model reference (June 2026)

| Model | ID | Best for |
|-------|----|----------|
| Haiku 4.5 | `claude-haiku-4-5-20251001` | Fast, cheap, simple tasks |
| Sonnet 4.6 | `claude-sonnet-4-6` | Most dev tasks — best quality/cost balance |
| Opus 4.8 | `claude-opus-4-8` | Hard reasoning, architecture, ambiguous problems |

---

## Contributing

PRs and issues welcome. If you extend the skill for a specific domain (e.g. data engineering, mobile, DevOps), open a PR and we can add it as an example in the `examples/` folder.

---

## License

MIT
