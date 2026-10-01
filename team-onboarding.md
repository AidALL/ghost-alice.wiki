# Team onboarding covers installation, update, and removal guidance.

Language: 🇺🇸 English | [🇰🇷 한국어](team-onboarding_ko)

This guide is for teammates who have just created a GitHub account. Copy the terminal commands into your shell to install, update, or remove Ghost-ALICE OS.

Recommended product pair: Core 0.4.1 and Autopilot 0.4.1; the addon requires Core 0.4.0 or newer. From a cloned Core checkout, `bash install.sh --addon autopilot` installs both with automatic agent-platform detection. Windows users can find Command Prompt clone instructions and native wrapper usage in the [installation guide](https://github.com/AidALL/ghost-alice/blob/main/docs/getting-started/installation.md).

## Contents

- [0. Prerequisites](#0-prerequisites)
- [1. Open a Terminal](#1-open-a-terminal)
- [2. First Install](#2-first-install)
  - [macOS, Linux, WSL, or Git Bash](#macos-linux-wsl-or-git-bash)
  - [Windows Command Prompt](#windows-command-prompt)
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

Current onboarding targets are Claude Code and Codex. Existing installations outside those targets require a separate maintainer-reviewed cleanup scope.

## 1. Open a Terminal

| OS | Terminal |
|---|---|
| Windows | Command Prompt or PowerShell |
| macOS | Terminal.app |
| Linux | The default terminal |

If terminals are unfamiliar, the [Terminal Playground](https://terminal-playground.netlify.app/) distributed by the KIST AIX Strategy Office can also help. It provides a light hands-on reference for basic terminal commands.

## 2. First Install

Copy and run the commands below one line at a time.

### macOS, Linux, WSL, or Git Bash

```bash
# 1. Clone the repo after moving to the desired location
cd ~/Desktop
git clone https://github.com/AidALL/ghost-alice.git

# 2. Install skills for every detected AI CLI
cd ghost-alice
bash install.sh --addon autopilot
```

### Windows Command Prompt

```cmd
REM 1. Clone the repo after moving to the desired location
cd %USERPROFILE%\Desktop
git clone https://github.com/AidALL/ghost-alice.git

REM 2. Install skills for every detected AI CLI
cd ghost-alice
.\install.cmd --addon autopilot
```

The installer prints a completion message when installation succeeds.

## 3. Optional Visibility Profile

The default visibility profile is `dynamic`. It changes only the governance
message surface shown to the user. Hooks, strict logs, and Work-Impact
Projection still run.

```bash
bash install.sh --visibility dynamic
```

```cmd
.\install.cmd --visibility dynamic
```

Use `strict`, `dynamic`, or `minimal`. The old `--agent-visibility` spelling still works as a compatibility alias, but new commands should use `--visibility`.

## 4. Check Installation

```bash
bash install.sh --status
```

```cmd
.\install.cmd --status
```

The skill is installed when a `●` or `+` marker appears next to its name.

## 5. Update Skills

Update the Core source first, then reinstall Core and Autopilot together. `--update-source` does not update the addon package. If source update reports a conflict, use [Install troubleshooting](install-troubleshooting) before reinstalling.

```bash
cd ~/Desktop/ghost-alice
bash install.sh --update-source
bash install.sh --addon autopilot
bash install.sh --doctor
bash install.sh --status
```

Windows Command Prompt:

```cmd
cd %USERPROFILE%\Desktop\ghost-alice
.\install.cmd --update-source
.\install.cmd --addon autopilot
.\install.cmd --doctor
.\install.cmd --status
```

- The paired reinstall fetches the addon and refreshes managed hooks, shared utilities and bootstrap files.
- Core-only platform commands omit `--addon autopilot`; use them only when you intend to update Core separately. The [installation guide](https://github.com/AidALL/ghost-alice/blob/main/docs/getting-started/installation.md#install-one-platform) shows explicit platform selection.
- Confirm `overall: ok`. Review any pending merge through `merge-companion` before treating protected local edits as resolved.

## 6. Removal

Normal removal deletes only locally installed Ghost-ALICE OS items. It does not delete the repository itself or change GitHub access.

### Full Removal

```bash
bash install.sh --uninstall
```

```cmd
.\install.cmd --uninstall
```

### Remove Only Selected Skills

Pass the skill name to remove only that skill.

```bash
bash install.sh --platform codex --uninstall task-router
```

```cmd
.\install.cmd --platform codex --uninstall task-router
```

### Contract-End or Team-Exit Cleanup

For a contract end, account reclaim, or team exit, run the normal full uninstall for the local Ghost-ALICE install and handle repository access or account removal through the team administrator. If broader device cleanup is needed, ask the maintainer before deleting local files outside the Ghost-ALICE install footprint.

## 7. FAQ

### "permission denied" or "404" appears

The GitHub repository is not accessible with the current account. Ask the team admin for an AidALL org invite.

### "git is not recognized" appears

Git is not installed. Install it from [git-scm.com](https://git-scm.com), then open a new terminal.

### "claude is not recognized" appears

Claude Code is not installed. Follow the official install guide, then open a new terminal.

### Skills do not appear in Claude Code after installation

Run `bash install.sh --status` or `.\install.cmd --status` in the terminal. If a `○` marker appears, that skill is not installed, so rerun the installer.

### `git pull` fails

Local file edits can cause conflicts. If you see `Committer identity unknown`, `CONFLICT`, `Automatic merge failed`, or `UU` / `AA`, read [Install troubleshooting](install-troubleshooting) first.

```bash
git status --short --branch
git diff --name-only --diff-filter=U
```

### Can I type "update skills" inside a Claude Code session?

Yes. The agent can run the safe source updater and reinstall Core plus Autopilot within your authorized scope. The [installation guide](https://github.com/AidALL/ghost-alice/blob/main/docs/getting-started/installation.md) provides the commands.

---

## Summary

| Task | Command | Where | Frequency |
|---|---|---|---|
| First install | `git clone` + `bash install.sh --addon autopilot` / `.\install.cmd --addon autopilot` | Terminal | Once |
| Check installation | `bash install.sh --status` / `.\install.cmd --status` | Terminal | As needed |
| Update | `--update-source`, then `--addon autopilot` | Terminal | Whenever needed |
| Full removal | `bash install.sh --uninstall` / `.\install.cmd --uninstall` | Terminal | As needed |
| Contract-end cleanup | `bash install.sh --uninstall` / `.\install.cmd --uninstall` | Terminal | At contract end or team exit |
