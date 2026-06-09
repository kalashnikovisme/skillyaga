# Reinstall Instructions

Follow these steps **before marking any skill task complete**. They ensure the locally installed copy matches the repository source.

Replace `skill-builder` with the actual skill name if reinstalling a different skill.

## 1. Validate (optional)

Run only if the skill-creator validation script is present:

```bash
if [ -f ~/.codex/skills/.system/skill-creator/scripts/quick_validate.py ]; then
  python3 ~/.codex/skills/.system/skill-creator/scripts/quick_validate.py ./skills/skill-builder
fi
```

## 2. Reinstall for Codex

```bash
rm -rf ~/.codex/skills/skill-builder
cp -R ./skills/skill-builder ~/.codex/skills/skill-builder
```

## 3. Reinstall for Claude Code

```bash
rm -rf ~/.claude/skills/skill-builder
cp -R ./skills/skill-builder ~/.claude/skills/skill-builder
```

## 4. Verify

Confirm both destinations contain the updated files:

```bash
ls ~/.codex/skills/skill-builder/
ls ~/.claude/skills/skill-builder/
```

Expected output includes: `SKILL.md`, `VERSION`, `agents/`

---

## Notes

- All commands assume Linux/macOS with standard `cp` and `rm`. No additional tools required.
- Run from the repository root (the directory that contains `skills/`).
- If `~/.codex/skills/` does not exist, skip the Codex steps.
- If `~/.claude/skills/` does not exist, skip the Claude steps.
