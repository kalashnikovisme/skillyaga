# Reinstall Instructions

Follow these steps **before marking any skill task complete**. They sync the locally installed plugin with the repository source.

## 1. Validate (optional)

```bash
claude plugins validate /home/pavel/projects/skillyaga
```

## 2. Reinstall for Claude Code

```bash
rm -rf ~/.claude/skills/skillyaga
cp -R /home/pavel/projects/skillyaga/. ~/.claude/skills/skillyaga/
rm -rf ~/.claude/skills/skillyaga/.git
```

## 3. Reinstall for Codex

```bash
rm -rf ~/.codex/skills/skillyaga
cp -R /home/pavel/projects/skillyaga/. ~/.codex/skills/skillyaga/
rm -rf ~/.codex/skills/skillyaga/.git
```

## 4. Verify

```bash
ls ~/.claude/skills/skillyaga/
ls ~/.codex/skills/skillyaga/ 2>/dev/null || echo "Codex not installed"
```

Expected output includes: `AGENTS.md`, `CLAUDE.md`, `skills/`, `.claude-plugin/`

---

## Notes

- Run from the repository root: `/home/pavel/projects/skillyaga`
- `cp -R <src>/. <dst>/` copies hidden directories (like `.claude-plugin`) — the trailing `/. ` is intentional
- Skip step 3 if `~/.codex/skills/` does not exist
