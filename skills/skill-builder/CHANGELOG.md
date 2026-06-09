# Changelog

## 1.0.0

- Initial release
- Detects skill repository context; warns if invoked outside one
- Asks user to choose Codex, Claude, or both as build targets
- Creates AGENTS.md for Codex, CLAUDE.md for Claude Code, or both
- Scaffolds SKILL.md, VERSION, CHANGELOG.md, agents/openai.yaml for every new skill
- Creates agents/reinstall.md in every new skill using the skill-builder template
- Mandates local reinstall before task completion
