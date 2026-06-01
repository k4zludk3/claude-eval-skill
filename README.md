# /eval — Claude Code Skill

A Claude Code skill that **evaluates a prompt before you run it**, recommending:

- The ideal **Claude model** (Haiku / Sonnet / Opus)
- The right **`/effort` level** (low / medium / high / xhigh)
- Which **skills and tools** will be invoked during execution

Use it to avoid over-spending on a simple task or under-spending on a complex one.

---

## Installation

Claude Code skills live under `~/.claude/skills/<skill-name>/SKILL.md`.

### Option A — Copy manually

```bash
mkdir -p ~/.claude/skills/eval
curl -fsSL https://raw.githubusercontent.com/k4zludk3/claude-eval-skill/main/SKILL.md \
  -o ~/.claude/skills/eval/SKILL.md
```

### Option B — Clone and symlink (easier to update)

```bash
git clone https://github.com/k4zludk3/claude-eval-skill.git ~/claude-eval-skill
mkdir -p ~/.claude/skills/eval
ln -s ~/claude-eval-skill/SKILL.md ~/.claude/skills/eval/SKILL.md
```

### Windows (PowerShell)

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.claude\skills\eval"
Invoke-WebRequest -Uri "https://raw.githubusercontent.com/k4zludk3/claude-eval-skill/main/SKILL.md" `
  -OutFile "$env:USERPROFILE\.claude\skills\eval\SKILL.md"
```

After installing, restart Claude Code (or start a new session) for the skill to be picked up.

---

## Usage

Type `/eval` followed by your prompt:

```
/eval refactor the authentication module to use JWT and add unit tests
```

Claude will respond with a structured recommendation — **without executing the task**:

```
Recommended model: Sonnet 4.6 — multi-file refactor with test generation, standard dev task

Recommended effort: /effort high — touches multiple files, requires both implementation and tests

Skills / tools:
- `Explore agent` — locate auth module files and existing test structure
- `Plan agent` — plan the refactor before coding
- `Read / Grep` — read current implementation details
- `Bash` — run tests after changes

Configure /model and /effort as above and re-send the prompt for execution.
```

Then apply the recommendation and run your actual task.

---

## How it works

The skill matches three dimensions against your prompt:

| Dimension | Options | Key signals |
|-----------|---------|-------------|
| **Model** | Haiku 4.5 · Sonnet 4.6 · Opus 4.8 | Complexity, ambiguity, reasoning depth |
| **Effort** | low · medium · high · xhigh | Number of steps, files touched, interdependencies |
| **Tools** | Explore · Plan · Read · Grep · Bash · WebSearch · … | What the task will need to navigate and execute |

---

## Customising for your project

The skill ships with a generic tool list. If your project has additional MCP servers (e.g. a Salesforce CLI server, a Notion MCP, a custom DB tool), mention them in your `/eval` call:

```
/eval deploy the Flow to UAT and run regression tests
(project uses MCP salesforce-dx and has a deploying-metadata skill)
```

Claude will include them in the recommendation.

Alternatively, fork this repo and edit `SKILL.md` to add your project-specific tools to the *Common skills / tools* section.

---

## Model reference (as of May 2026)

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
