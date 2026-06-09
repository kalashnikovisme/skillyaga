# Skill Builder

Scaffold new skills for Claude Code and/or OpenAI Codex agents. Creates AGENTS.md, CLAUDE.md, and reinstall instructions for a new skill.

## When to Use

Trigger when the user asks to: build a skill, create a skill, scaffold a skill, new skill, add a skill, make a skill for Claude, make a skill for Codex.

## Runtime: File Loading

`agents/*.md` files are NOT auto-loaded in Claude Code. Use the Read tool whenever this document says "load `agents/X.md`":

```
~/.claude/skills/skill-builder/agents/X.md
```

Fall back to:

```
skills/skill-builder/agents/X.md
```

## MANDATORY: Environment Check

Before doing anything else, check the context.

1. Does the current working directory have a `skills/` subdirectory? → valid, continue.
2. Does the current working directory path include a segment named `skills`? → valid, continue.
3. Neither → **STOP** and output:

> ⚠️ skill-builder is only for creating new skills inside a skills repository.
> Please navigate to your skills project root (the directory that contains a `skills/` subdirectory) and invoke this skill again.

Read `VERSION` and show `skill-builder v<version>` as the first output before anything else.
Try `~/.claude/skills/skill-builder/VERSION`, then `skills/skill-builder/VERSION`.

## Behavior

Ask the following questions **one at a time**, waiting for each answer before asking the next:

1. **Skill name** — kebab-case (e.g. `my-cool-skill`)
2. **One-line description** — for the skill manifest
3. **Trigger phrases** — comma-separated user phrases that should load this skill
4. **Target agent(s)** — `codex`, `claude`, or `both`

Then create the skill directory `skills/<skill-name>/` with:

- `SKILL.md` — universal instruction file with frontmatter, version display, file-loading rules, behavior docs
- `VERSION` — initial content `1.0.0`
- `CHANGELOG.md` — initial entry `## 1.0.0\n\n- Initial release`
- `agents/openai.yaml` — Codex interface definition
- `agents/reinstall.md` — load **this skill's** `agents/reinstall.md` first, then write a copy replacing every occurrence of `skill-builder` with the new skill name
- `AGENTS.md` — if target is `codex` or `both`
- `CLAUDE.md` — if target is `claude` or `both`

### AGENTS.md template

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

### CLAUDE.md template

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

`agents/*.md` files are NOT auto-loaded in Claude Code. Use the Read tool:

\```
~/.claude/skills/<skill-name>/agents/X.md
\```
```

## Reinstall

**MANDATORY before finishing every task.** Use the Read tool to load `skills/skill-builder/agents/reinstall.md` and run the reinstall commands for the `skillyaga` plugin, plus any skill created or modified during the task.

## Supporting Files

Load `skills/skill-builder/agents/reinstall.md` with the Read tool when reaching the reinstall step.
