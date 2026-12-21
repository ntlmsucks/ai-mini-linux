# AGENTS.md

Guidance for AI coding agents and contributors working in this repository.

## Project

- `script.sh` is a small Bash script for local Linux system enumeration / basic security posture checks.
- The script is intended to be **read-only and informational**: it reports system state and does not remediate or change configuration.

## Coding rules

- Use Bash (`#!/bin/bash`) and keep the script compatible with common Linux environments.
- Prefer clear, readable output; keep section headings consistent with the existing format.
- Keep changes small and focused; avoid unrelated refactors.
- Do not add destructive actions (no deleting files, changing permissions, killing processes, modifying users, or altering system configuration).
- Avoid adding external dependencies unless they are clearly necessary and widely available.
- When adding commands, handle missing tools gracefully (do not let optional checks break the whole script).
- Quote variables and paths where appropriate; avoid unsafe constructs.
- Run basic checks before committing:
  - `bash -n script.sh` (syntax)
  - `shellcheck script.sh` (lint), when available

## Security checks

- Never add, print, log, or commit secrets, tokens, passwords, or private keys.
- Treat all command output as potentially sensitive; do not exfiltrate data or send it to remote services.
- Keep the script non-invasive: no network callbacks, no persistence mechanisms, no privilege-escalation attempts.
- Do not introduce commands that modify the system state (e.g., package installs/removals, `chmod/chown`, `rm`, `useradd`, `systemctl` changes) unless explicitly requested.
- Be cautious with privileged commands (`sudo`): only use them for explicit, read-only inspection and make their purpose clear.
- Prefer least privilege and safe defaults; fail safely when a check cannot be performed.
- Review changes for command injection risks, unsafe globbing, and unquoted expansions.

## AI assistance

- Commits and PRs created with AI assistance must be marked with the line `Assisted-by: OpenCode (<model>)` in the commit message and the `ai-assisted` label on the PR.
