---
name: commit-signature
description: Sign all git commits with Co-Authored-By trailer using the current model name from environment variables. Applies when creating commits, writing commit messages, or using git commit.
metadata:
  version: "1.0"
---

## Commit Signature Rule

Every git commit created by an AI assistant MUST include a `Co-Authored-By` trailer line.

### Determining the Model Name

Read the model name in this priority order (use first non-empty value):

1. Environment variable `ANTHROPIC_MODEL`
2. Environment variable `CLAUDE_MODEL`
3. Environment variable `MODEL_NAME`
4. The model name from the agent's own configuration/runtime, if accessible

If none are available, omit the `Co-Authored-By` line.

### Format

Append this line at the end of the commit message body (after a blank line):

```
Co-Authored-By: <model-name> <noreply@anthropic.com>
```

### Example

If `ANTHROPIC_MODEL=qwen3.6-27b-code-act`, the commit message ends with:

```
feat: add user authentication

Co-Authored-By: qwen3.6-27b-code-act <noreply@anthropic.com>
```

### Important

- Read the env variable at commit time — do not hardcode any model name.
- This applies to ALL commit methods (direct `git commit`, commit-commands skill, etc.).
- When using heredoc, use unquoted `EOF` (not `'EOF'`) so the shell expands the variable. Alternatively, use `$ANTHROPIC_MODEL` directly in the `-m` flag.
