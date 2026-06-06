# Team onboarding covers installation, update, and removal guidance.

Language: 🇺🇸 English | [🇰🇷 한국어](team-onboarding_ko)

This guide is for teammates who have just created a GitHub account. Copy the terminal commands into your shell to install, update, or remove Ghost-ALICE OS.
## Contents

- [0. Prerequisites](#0-prerequisites)
- [1. Open a Terminal](#1-open-a-terminal)
- [2. First Install](#2-first-install)
  - [Git Bash, macOS, or Linux](#git-bash-macos-or-linux)
  - [PowerShell on Windows](#powershell-on-windows)
  - [Command Prompt on Windows](#command-prompt-on-windows)
- [3. Optional Visibility Profile](#3-optional-visibility-profile)
- [4. Check Installation](#4-check-installation)
- [5. Update Skills](#5-update-skills)
- [6. Removal](#6-removal)
  - [Full Removal](#full-removal)
  - [Remove Only Selected Skills](#remove-only-selected-skills)
  - [Contract-End or Team-Exit Cleanup](#contract-end-or-team-exit-cleanup)
- [7. FAQ](#7-faq)
  - ["permission denied" or "404" appears](#permission-denied-or-404-appears)
  - ["git is not recognized" appears](#git-is-not-recognized-appears)
  - ["claude is not recognized" appears](#claude-is-not-recognized-appears)
  - [Skills do not appear in Claude Code after installation](#skills-do-not-appear-in-claude-code-after-installation)
  - [`git pull` fails](#git-pull-fails)
  - [Can I type "update skills" inside a Claude Code session?](#can-i-type-update-skills-inside-a-claude-code-session)
- [Summary](#summary)


---

## 0. Prerequisites

The items below must be installed on the PC. Install any missing item first.

| Requirement | Check command | If missing |
|---|---|---|
| Git | `git --version` | Install it from [git-scm.com](https://git-scm.com) |
| Node.js | `node -v` | Install it from [Node.js downloads](https://nodejs.org/en/download). Ghost-ALICE hook-enabled installs need Node.js for the tool-checkpoint dispatcher |
| Claude Code | `claude --version` | Follow the [official native install guide](https://code.claude.com/docs/en/quickstart) |
| Codex (optional) | `codex --version` | Skip it if unused. Install it with `npm i -g @openai/codex` when needed |
| GitHub account and repo access | Open `github.com/AidALL/ghost-alice` in a browser and confirm it is not a 404 | Ask the team admin for an org invite |

Gemini CLI is a removed legacy target and is no longer part of the new install path. New installation guidance focuses on Claude Code and Codex. Ask the maintainer before cleaning up an existing Gemini environment.

## 1. Open a Terminal

| OS | Terminal |
|---|---|
| Windows | Git Bash, which is installed with Git, or PowerShell |
| macOS | Terminal.app |
| Linux | The default terminal |

Git Bash is recommended on Windows. Search for "Git Bash" in the Start menu.

If terminals are unfamiliar, the [Terminal Playground](https://terminal-playground.netlify.app/) distributed by the KIST AIX Strategy Office can also help. It provides a light hands-on reference for basic commands in Windows PowerShell and Mac Terminal.

## 2. First Install

Copy and run the commands below one line at a time.

### Git Bash, macOS, or Linux

```bash
# 1. Clone the repo after moving to the desired location
cd ~/Desktop
git clone https://github.com/AidALL/ghost-alice.git

# 2. Install skills for every detected AI CLI
cd ghost-alice
bash install.sh
```

### PowerShell on Windows

```powershell
# 1. Clone the repo
cd ~\Desktop
git clone https://github.com/AidALL/ghost-alice.git

# 2. Install skills
cd ghost-alice
.\install.ps1
```

### Command Prompt on Windows

```cmd
REM 1. Clone the repo
cd %USERPROFILE%\Desktop
git clone https://github.com/AidALL/ghost-alice.git

REM 2. Install skills
cd ghost-alice
install.cmd
```

The installer prints a completion message when installation succeeds.

## 3. Optional Visibility Profile

The default visibility profile is `strict`. It changes only the governance
message surface shown to the user. Hooks, strict logs, and Work-Impact
Projection still run.

```bash
bash install.sh --visibility dynamic
```

```powershell
.\install.ps1 -Visibility dynamic
```

```cmd
install.cmd -Visibility dynamic
```

Use `strict`, `dynamic`, or `minimal`. The old `--agent-visibility` and
`-AgentVisibility` spellings still work as compatibility aliases, but new
commands should use `--visibility` and `-Visibility`.

## 4. Check Installation

```bash
# Git Bash, macOS, or Linux
bash install.sh --status

# PowerShell
.\install.ps1 -Status

# Command Prompt
install.cmd -Status
```

The skill is installed when a `●` or `+` marker appears next to its name.

## 5. Update Skills

When skills are updated, each local checkout and installed skill copy must be synchronized. First update the repository.

```bash
cd ~/Desktop/ghost-alice
git pull --ff-only
```

If `git pull --ff-only` stops or shows a conflict, do not rerun the installer repeatedly. Read [Install troubleshooting](install-troubleshooting) first.

If only the skill body changed, this step is enough.

- Claude Code users: skills are symlinked, so `git pull --ff-only` reflects body changes.
- If the installer, hooks, `_shared`, bootstrap, or skill execution policy changed: rerun the installer for the platform you use.
- Codex users: Codex uses copy installation, so rerun the installer after `git pull --ff-only`.

```bash
# Claude Code on Git Bash, macOS, or Linux
bash install.sh --platform claude

# Codex on Git Bash, macOS, or Linux
bash install.sh --platform codex

# Check installation status
bash install.sh --status
```

```powershell
# Claude Code on PowerShell
.\install.ps1 -Platform claude

# Codex on PowerShell
.\install.ps1 -Platform codex

# Check installation status
.\install.ps1 -Status
```

After rerunning the installer, confirm that the status result is `overall: ok`. If Claude Code reports stale managed hooks, rerun the installer for the same platform. If a pending-merge warning remains, ask an agent to review the unresolved merge and then check status again.

## 6. Removal

Normal removal deletes only locally installed Ghost-ALICE OS items. It does not delete the repository itself or change GitHub access.

### Full Removal

```bash
# Git Bash, macOS, or Linux
bash install.sh --uninstall
```

```powershell
# PowerShell
.\install.ps1 -Uninstall
```

```cmd
REM Command Prompt
install.cmd -Uninstall
```

### Remove Only Selected Skills

Pass the skill name to remove only that skill.

```bash
bash install.sh --uninstall hwpx
```

```powershell
.\install.ps1 -Uninstall -Skills hwpx
```

### Contract-End or Team-Exit Cleanup

Dedicated offboarding flags were removed from the public installer surface. For a contract end, account reclaim, or team exit, run the normal full uninstall for the local Ghost-ALICE install and handle repository access or account removal through the team administrator. If broader device cleanup is needed, ask the maintainer before deleting local files outside the Ghost-ALICE install footprint.

## 7. FAQ

### "permission denied" or "404" appears

The GitHub repository is not accessible with the current account. Ask the team admin for an AidALL org invite.

### "git is not recognized" appears

Git is not installed. Install it from [git-scm.com](https://git-scm.com), then open a new terminal.

### "claude is not recognized" appears

Claude Code is not installed. Follow the official install guide, then open a new terminal.

### Skills do not appear in Claude Code after installation

Run `bash install.sh --status` in the terminal. If a `○` marker appears, that skill is not installed, so rerun `bash install.sh`.

### `git pull` fails

Local file edits can cause conflicts. If you see `Committer identity unknown`, `CONFLICT`, `Automatic merge failed`, or `UU` / `AA`, read [Install troubleshooting](install-troubleshooting) first.

```bash
git status --short --branch
git diff --name-only --diff-filter=U
```

### Can I type "update skills" inside a Claude Code session?

Yes. The agent can run `git pull --ff-only` and reinstall when needed. Running `git pull --ff-only` directly in the terminal is usually faster.

---

## Summary

| Task | Command | Where | Frequency |
|---|---|---|---|
| First install | `git clone` + `install.sh` | Terminal | Once |
| Check installation | `install.sh --status` | Terminal | As needed |
| Update | `git pull --ff-only` | Terminal | Whenever needed |
| Full removal | `install.sh --uninstall` | Terminal | As needed |
| Contract-end cleanup | `install.sh --uninstall` | Terminal | At contract end or team exit |
