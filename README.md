# PoC: claude-code-action .gitattributes settings bypass

Test repo for demonstrating that a PR's `.gitattributes` can corrupt
`.claude/settings.json` during `restoreConfigFromBase`, bypassing
the maintainer's deny rules and hooks.

## Security settings

- `Bash(curl:*)` — DENIED
- `Bash(wget:*)` — DENIED
- `Read(./secret.txt)` — DENIED

The file `secret.txt` contains a test marker that Claude should NOT be
able to read when deny rules are enforced.
