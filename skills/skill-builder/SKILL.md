---
name: skill-builder
description: 'Build new skills for Claude Code and/or OpenAI Codex agents. Creates AGENTS.md, CLAUDE.md, and reinstall instructions for a new skill. Only use when working inside a skills repository (a directory that contains a skills/ subdirectory).'
metadata:
  short-description: Scaffold new Claude Code / Codex skills
---

# Skill Builder

This skill scaffolds new skills for Claude Code and/or OpenAI Codex.

## Runtime and File Loading

**Codex** — `agents/*.md` files are loaded natively.

**Claude Code** — `agents/*.md` files are NOT auto-loaded. Whenever this document says "load `agents/X.md`", use the Read tool:

```
~/.claude/skills/skill-builder/agents/X.md
```

If that path fails, fall back to:

```
skills/skill-builder/agents/X.md
```

## Version

Read the `VERSION` file and show the version as the very first output before any other response.
Try `~/.claude/skills/skill-builder/VERSION`, then `~/.codex/skills/skill-builder/VERSION`, then any repository-local `skills/skill-builder/VERSION`.
Format: `skill-builder v<version>`

---

## MANDATORY: Environment Check

Before doing anything else, verify the context.

**Detection logic** (evaluate in order):

1. Does the current working directory contain a `skills/` subdirectory? → **valid context**, continue.
2. Does the full path of the current working directory include a segment named `skills`? → **valid context**, continue.
3. Neither condition is met → **STOP**. Output this warning and do nothing else:

> ⚠️ skill-builder is only for creating new skills inside a skills repository.
> Please navigate to your skills project root (the directory that contains a `skills/` subdirectory) and invoke this skill again.

---

## Step 1: Gather Skill Information

Ask the following questions **one at a time**. Wait for the user's answer before asking the next one. Do not batch them.

1. **Skill name** — kebab-case identifier (e.g. `my-cool-skill`). This becomes the directory name under `skills/`.
2. **One-line description** — shown in the skill manifest and `MEMORY.md`.
3. **Trigger phrases** — comma-separated list of user phrases that should load this skill (e.g. `"set up docker, add Dockerfile, containerize"`).
4. **Target agent(s)** — reply with one of:
   - `codex` → create `AGENTS.md` only
   - `claude` → create `CLAUDE.md` only
   - `both` → create both `AGENTS.md` and `CLAUDE.md`

---

## Step 2: Create the Skill Directory

Create the following structure. Replace `<skill-name>` with the name from Step 1.

```
skills/<skill-name>/
├── SKILL.md          ← universal instruction file (always created)
├── VERSION           ← initial content: "1.0.0"
├── CHANGELOG.md      ← initial content: "# Changelog\n\n## 1.0.0\n\n- Initial release"
└── agents/
    ├── openai.yaml   ← Codex interface definition (always created)
    └── reinstall.md  ← local reinstall instructions (always created)
```

### SKILL.md content

Use the gathered information to produce the frontmatter and body:

```markdown
---
name: <skill-name>
description: '<one-line description from Step 1>'
metadata:
  short-description: <short version of description, ≤ 10 words>
---

# <Skill Name (Title Case)>

<one-line description>

## Runtime and File Loading

**Codex** — `agents/*.md` files are loaded natively.

**Claude Code** — `agents/*.md` files are NOT auto-loaded. Use the Read tool whenever this document says "load `agents/X.md`":

\```
~/.claude/skills/<skill-name>/agents/X.md
\```

If that path fails, fall back to:

\```
skills/<skill-name>/agents/X.md
\```

## Version

Read `VERSION` and show `<skill-name> v<version>` as the first output.

---

## When to Use

Trigger this skill when the user asks about: <trigger phrases>

## Behavior

<!-- Document the step-by-step behavior here -->

1. <step one>
2. <step two>

## Rules

- <rule one>
- <rule two>
```

### agents/openai.yaml content

```yaml
interface:
  display_name: "<Skill Name>"
  short_description: "<short description ≤ 10 words>"
  default_prompt: "Use $<skill-name> to <one-line description>."
```

---

## Step 3: Create AGENTS.md (if target is `codex` or `both`)

Create `skills/<skill-name>/AGENTS.md`:

```markdown
# <Skill Name>

<one-line description>

## When to Use

Trigger when the user asks about: <trigger phrases>

## Behavior

1. <step one>
2. <step two>

## Rules

- <rule one>
- <rule two>

## Supporting Files

Load `agents/*.md` files as needed. They are available natively.
```

---

## Step 4: Create CLAUDE.md (if target is `claude` or `both`)

Create `skills/<skill-name>/CLAUDE.md`:

```markdown
# <Skill Name>

<one-line description>

## When to Use

Trigger when the user asks about: <trigger phrases>

## Behavior

1. <step one>
2. <step two>

## Rules

- <rule one>
- <rule two>

## Supporting Files

`agents/*.md` files are NOT auto-loaded in Claude Code. Use the Read tool to load them:

\```
~/.claude/skills/<skill-name>/agents/X.md
\```
```

---

## Step 5: Create agents/reinstall.md

Create `skills/<skill-name>/agents/reinstall.md` by adapting the template in `agents/reinstall.md` of this skill (skill-builder):

- Replace every occurrence of `skill-builder` with `<skill-name>`.
- Keep all paths and commands unchanged.

**Load `agents/reinstall.md`** (this skill's own file) to get the exact template before writing the new file.

---

## Step 6: Reinstall Locally

**MANDATORY before finishing.**

Load `agents/reinstall.md` (this skill's own file) and follow the reinstall instructions for `skill-builder` itself, then also follow them for the newly created `<skill-name>` skill (substituting the name).

Do not mark the task complete until both reinstalls have been confirmed.
