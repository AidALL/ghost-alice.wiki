# 팀 온보딩: 설치, 업데이트, 제거 안내

언어: [🇺🇸 English](team-onboarding) | 🇰🇷 한국어

이 가이드는 GitHub 계정을 막 만든 팀원을 위한 문서입니다. terminal 명령을 shell에 복사해 Ghost-ALICE OS를 설치, 업데이트, 제거합니다.

권장 제품 조합은 Core 0.4.1과 Autopilot 0.4.1이며, 애드온의 최소 Core 버전은 0.4.0입니다. 복제한 Core 저장소에서 `bash install.sh --addon autopilot`을 실행하시면 에이전트 플랫폼을 자동으로 감지하여 함께 설치합니다. Windows Command Prompt의 저장소 복제 명령과 기본 설치 래퍼 사용법은 [설치 안내](https://github.com/AidALL/ghost-alice/blob/main/docs/ko/getting-started/installation.md)를 확인해 주세요.

## Contents

- [0. Prerequisites](#0-prerequisites)
- [1. Open A Terminal](#1-open-a-terminal)
- [2. First Install](#2-first-install)
  - [macOS, Linux, WSL, or Git Bash](#macos-linux-wsl-or-git-bash)
  - [Windows Command Prompt](#windows-command-prompt)
- [3. Optional Visibility Profile](#3-optional-visibility-profile)
- [4. Check Installation](#4-check-installation)
- [5. Update Skills](#5-update-skills)
- [6. Removal](#6-removal)
  - [Full Removal](#full-removal)
  - [Remove Only Selected Skills](#remove-only-selected-skills)
  - [Contract-End Or Team-Exit Cleanup](#contract-end-or-team-exit-cleanup)
- [7. FAQ](#7-faq)
  - ["permission denied" or "404" appears](#permission-denied-or-404-appears)
  - ["git is not recognized" appears](#git-is-not-recognized-appears)
  - ["claude is not recognized" appears](#claude-is-not-recognized-appears)
  - [Skills Do Not Appear In Claude Code After Installation](#skills-do-not-appear-in-claude-code-after-installation)
  - [`git pull` Fails](#git-pull-fails)
  - [Can I Type "update skills" Inside A Claude Code Session?](#can-i-type-update-skills-inside-a-claude-code-session)
- [Summary](#summary)


## 0. Prerequisites

아래 항목은 PC에 설치되어 있어야 합니다. 없는 항목을 먼저 설치합니다.

| Requirement | Check command | If missing |
| --- | --- | --- |
| Git | `git --version` | [git-scm.com](https://git-scm.com)에서 설치합니다 |
| Node.js | `node -v` | [Node.js downloads](https://nodejs.org/en/download)에서 설치합니다. Ghost-ALICE의 hook-enabled 설치는 tool-checkpoint dispatcher 실행에 Node.js가 필요합니다 |
| Claude Code | `claude --version` | [official native install guide](https://code.claude.com/docs/en/quickstart)를 따릅니다 |
| Codex (optional) | `codex --version` | 사용하지 않으면 skip합니다. 필요하면 `npm i -g @openai/codex`로 설치합니다 |
| GitHub account and repo access | browser에서 `github.com/AidALL/ghost-alice`를 열고 404가 아닌지 확인합니다 | team admin에게 org invite를 요청합니다 |

Gemini CLI는 제거된 legacy target이며 현재 새 설치 경로의 일부가 아닙니다. 신규 설치 안내는 Claude Code와 Codex에 집중합니다. 기존 Gemini 환경 정리는 maintainer에게 먼저 확인합니다.

## 1. Open A Terminal

| OS | Terminal |
| --- | --- |
| Windows | Command Prompt 또는 PowerShell |
| macOS | Terminal.app |
| Linux | 기본 terminal |

terminal이 익숙하지 않다면 KIST AIX Strategy Office가 배포한 [Terminal Playground](https://terminal-playground.netlify.app/)도 도움이 됩니다. 기본 terminal 명령을 가볍게 연습할 수 있습니다.

## 2. First Install

아래 명령을 한 줄씩 복사해 실행합니다.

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

설치가 성공하면 installer가 완료 메시지를 출력합니다.

## 3. Optional Visibility Profile

default visibility profile은 `dynamic`입니다. 이 값은 user에게 보이는 governance
message surface만 바꿉니다. hooks, strict logs, Work-Impact Projection은 계속
동작합니다.

```bash
bash install.sh --visibility dynamic
```

```cmd
.\install.cmd --visibility dynamic
```

`strict`, `dynamic`, `minimal` 중 하나를 사용합니다. 이전 spelling인
`--agent-visibility`도 compatibility alias로 계속 동작하지만 새 command는 `--visibility`를 사용합니다.

## 4. Check Installation

```bash
bash install.sh --status
```

```cmd
.\install.cmd --status
```

skill 이름 옆에 `●` 또는 `+` marker가 나타나면 설치된 상태입니다.

## 5. Update Skills

Core 소스를 먼저 갱신한 뒤 Core와 Autopilot을 함께 다시 설치해 주세요. `--update-source`는 애드온 패키지를 갱신하지 않습니다. 소스 갱신 중 충돌이 나타나면 다시 설치하기 전에 [설치 문제 해결](install-troubleshooting_ko)을 확인해 주세요.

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

- 두 패키지를 함께 다시 설치하면 애드온을 가져오고 관리되는 훅, 공용 도구와 부트스트랩을 갱신합니다.
- `--addon autopilot`을 생략한 플랫폼 명령은 Core만 설치합니다. Core를 별도로 갱신하려는 경우에만 사용해 주세요. 명시적인 플랫폼 선택은 [설치 안내](https://github.com/AidALL/ghost-alice/blob/main/docs/ko/getting-started/installation.md#install-one-platform)를 확인해 주세요.
- `overall: ok`인지 확인해 주세요. 보호된 사용자 변경이 해결되었다고 판단하기 전에 미결 병합을 `merge-companion`으로 검토해 주세요.

## 6. Removal

일반 제거는 로컬에 설치된 Ghost-ALICE OS 항목만 삭제합니다. repository 자체를 삭제하거나 GitHub access를 변경하지 않습니다.

### Full Removal

```bash
bash install.sh --uninstall
```

```cmd
.\install.cmd --uninstall
```

### Remove Only Selected Skills

특정 skill만 제거하려면 skill 이름을 전달합니다.

```bash
bash install.sh --platform codex --uninstall task-router
```

```cmd
.\install.cmd --platform codex --uninstall task-router
```

### Contract-End Or Team-Exit Cleanup

전용 offboarding flag는 public installer surface에서 제거되었습니다. contract 종료, account 회수, 팀원 퇴사 시에는 local Ghost-ALICE 설치에 대해 일반 full uninstall을 실행하고, repository access나 account 제거는 team administrator를 통해 처리합니다. 더 넓은 device 정리가 필요하면 Ghost-ALICE 설치 footprint 밖의 local 파일을 삭제하기 전에 maintainer에게 확인합니다.

## 7. FAQ

### "permission denied" or "404" appears

현재 account로 GitHub repository에 접근할 수 없습니다. team admin에게 AidALL org invite를 요청합니다.

### "git is not recognized" appears

Git이 설치되어 있지 않습니다. [git-scm.com](https://git-scm.com)에서 설치한 뒤 새 terminal을 엽니다.

### "claude is not recognized" appears

Claude Code가 설치되어 있지 않습니다. 공식 install guide를 따른 뒤 새 terminal을 엽니다.

### Skills Do Not Appear In Claude Code After Installation

terminal에서 `bash install.sh --status` 또는 `.\install.cmd --status`를 실행합니다. `○` marker가 있으면 해당 skill은 설치되지 않은 상태이므로 installer를 다시 실행합니다.

### `git pull` Fails

local 파일 편집이 conflict를 일으킬 수 있습니다. `Committer identity unknown`, `CONFLICT`, `Automatic merge failed`, `UU` / `AA`가 보이면 먼저 [Install troubleshooting](install-troubleshooting_ko)을 읽습니다.

```bash
git status --short --branch
git diff --name-only --diff-filter=U
```

### Can I Type "update skills" Inside A Claude Code Session?

가능합니다. 승인된 범위에서 에이전트가 `--update-source`로 Core 소스를 갱신하고 `--addon autopilot`으로 두 패키지를 함께 다시 설치할 수 있습니다. 직접 실행하시려면 위 업데이트 절차를 따라 주세요.

## Summary

| Task | Command | Where | Frequency |
| --- | --- | --- | --- |
| 첫 설치 | `git clone` + `bash install.sh --addon autopilot` / `.\install.cmd --addon autopilot` | Terminal | 1회 |
| 설치 확인 | `bash install.sh --status` / `.\install.cmd --status` | Terminal | 필요할 때 |
| 업데이트 | `--update-source` 이후 `--addon autopilot` | Terminal | 필요할 때마다 |
| 전체 제거 | `bash install.sh --uninstall` / `.\install.cmd --uninstall` | Terminal | 필요할 때 |
| contract 종료 정리 | `bash install.sh --uninstall` / `.\install.cmd --uninstall` | Terminal | contract 종료 또는 팀 이탈 시 |
