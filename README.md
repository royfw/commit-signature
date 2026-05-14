# commit-signature skill

Ensures every AI-created git commit is signed with a `Co-Authored-By` trailer that reflects the **current model** in use.

## Why

When you switch models via environment variables (`ANTHROPIC_MODEL`, `CLAUDE_MODEL`), hardcoded `Co-Authored-By` lines become stale. This skill reads the model dynamically so you can always tell which model assisted which commit.

## Model Resolution Priority

1. `ANTHROPIC_MODEL` env var
2. `CLAUDE_MODEL` env var
3. `model` field in `~/.claude/settings.json`

## Installation

```bash
mkdir -p ~/.claude/skills/commit-signature
cp skill.md ~/.claude/skills/commit-signature/
```

Restart Claude Code for the skill to take effect.
