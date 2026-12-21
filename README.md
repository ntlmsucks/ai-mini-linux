# ai-mini-linux

A small Bash script for quick, read-only Linux system enumeration and basic security posture checks.

`script.sh` collects common local information useful during learning labs, CTF-style exercises, or lightweight host review. It is **informational only** and does not change system configuration.

## What it checks

The script prints grouped sections for:

- **System information** (`uname -a`)
- **System crontab** (`/etc/crontab`)
- **Current user's crontab** (`crontab -l`)
- **SUID files** (`find / -perm -u=s -type f`)
- **SGID files** (first 20 results from `find / -perm -u=g -type f`)
- **Optional software in `/opt`** (`ls /opt`)
- **Sudo permissions** (`sudo -l`)
- **Current user and groups** (`id`)
- **Listening ports** (`netstat -ano | grep LISTEN`)
- **User SSH directory contents** (`ls $HOME/.ssh`)

## Requirements

- A Linux system with Bash (`#!/bin/bash`)
- Common userland tools used by the script (e.g. `find`, `ls`, `crontab`, `id`)
- Optional tools for some sections:
  - `sudo` (for the sudo-permissions check)
  - `netstat` (for listening-port output)

If a command is unavailable or permission is denied, that section may produce an error message but the rest of the script can still be useful.

## Usage

```bash
chmod +x ./script.sh
./script.sh
```

You can also run it with Bash directly:

```bash
bash ./script.sh
```

## Safety notes

- **Read-only by design:** the script reports local state; it does not remediate findings.
- **May expose sensitive local information:** output can include usernames, paths, scheduled tasks, SSH filenames, and service/port details. Review before sharing.
- **Some checks may require privileges:** `sudo -l` and parts of filesystem scans depend on your permissions.

## Repository files

- `script.sh` — the enumeration script
- `AGENTS.md` — contributor/agent guidance for working in this repo
- `opencode.json` — local OpenCode permission configuration
