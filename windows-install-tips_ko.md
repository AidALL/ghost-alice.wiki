# Windows 설치 팁: native wrapper 경로

언어: [English](windows-install-tips) | Korean

이 페이지는 Windows에서 Ghost-ALICE OS를 설치할 때 자주 부딪히는 마찰 지점을 정리합니다. 빠른 copy-and-run 설치 경로는 [Team onboarding](team-onboarding_ko)을 사용합니다.

## Contents

- [0. Scope](#0-scope)
- [1. Recommended Environment](#1-recommended-environment)
- [2. Open A Windows Terminal](#2-open-a-windows-terminal)
- [3. Run The Windows Wrapper](#3-run-the-windows-wrapper)
- [4. When Localized Output Looks Wrong](#4-when-localized-output-looks-wrong)
- [5. FAQ](#5-faq)
  - [Do I Need Git Bash?](#do-i-need-git-bash)
  - [Do I Need To Install Python First?](#do-i-need-to-install-python-first)
  - [Should I Use PowerShell Directly?](#should-i-use-powershell-directly)
  - [Must I Always Run As Administrator?](#must-i-always-run-as-administrator)

## 0. Scope

이 페이지는 아래 항목만 다룹니다.

- native Windows wrapper를 public Windows install entrypoint로 사용하는 방법
- path와 administrator terminal 혼동을 줄이는 방법
- Windows command도 `install.sh`와 같은 long-flag surface로 유지하는 방법
- project file을 바꾸지 않고 localized output 문제를 우회하는 방법

## 1. Recommended Environment

권장 Windows 설정은 다음과 같습니다.

| Item | Recommended | Reason |
| --- | --- | --- |
| Shell | Command Prompt 또는 PowerShell | 일반 Windows 환경에 기본으로 있습니다 |
| Terminal app | Windows Terminal, Command Prompt, PowerShell | Ghost-ALICE 설치를 위해 Git Bash를 추가 요구하지 않습니다 |
| Install entrypoint | `.\install.cmd` | 같은 long flag를 installer로 전달하는 native wrapper입니다 |

대부분의 사용자는 Python을 먼저 설치할 필요가 없습니다. Python 3.11+가 없으면 installer가 지원되는 준비 경로를 시도하고 남은 조치를 보고합니다.

## 2. Open A Windows Terminal

Command Prompt, PowerShell, Windows Terminal 중 하나를 열고 원하는 폴더로 이동합니다.

```cmd
cd %USERPROFILE%\Desktop
```

무작위 administrator terminal에서 install command를 실행하지 않습니다. 대부분의 Ghost-ALICE install, update, status, uninstall 작업에는 일반 사용자 권한으로 충분합니다.

## 3. Run The Windows Wrapper

Windows에서는 native wrapper를 사용합니다.

```cmd
git clone https://github.com/AidALL/ghost-alice.git %USERPROFILE%\ghost-alice
cd %USERPROFILE%\ghost-alice
.\install.cmd --addon autopilot
```

자주 쓰는 follow-up command도 같은 long-flag surface를 씁니다.

```cmd
.\install.cmd --status
.\install.cmd --doctor
.\install.cmd --platform codex
.\install.cmd --visibility dynamic
.\install.cmd --uninstall
```

업그레이드하시려면 Core 소스를 먼저 갱신한 뒤 Core와 Autopilot을 함께 다시 설치해 주세요. `--update-source`만으로는 애드온 패키지가 갱신되지 않습니다.

```cmd
cd %USERPROFILE%\ghost-alice
.\install.cmd --update-source
.\install.cmd --addon autopilot
.\install.cmd --doctor
.\install.cmd --status
```

Git이 conflict를 보고하면 installer를 다시 실행하기 전에 멈추고 [Install troubleshooting](install-troubleshooting_ko)을 읽습니다.

## 4. When Localized Output Looks Wrong

Windows console encoding이 맞지 않으면 localized output이 깨져 보일 수 있습니다. 먼저 파일을 편집하지 말고 Windows Terminal 또는 새 Command Prompt에서 다시 확인합니다.

```cmd
cd %USERPROFILE%\ghost-alice
.\install.cmd --status
```

정말 editor에서 파일을 다시 저장해야 한다면 먼저 UTF-8 계열 encoding인지 확인합니다. local encoding 편집은 공유 project 변경이 될 수 있으므로 원인을 확인하기 전에 commit하지 않습니다.

## 5. FAQ

### Do I Need Git Bash?

필요 없습니다. Git Bash는 이미 workflow에 포함되어 있다면 사용할 수 있는 optional shell로 남지만, Ghost-ALICE의 Windows default install requirement는 아닙니다.

### Do I Need To Install Python First?

보통 필요 없습니다. installer가 Python 3.11+를 찾지 못하면 가능한 경우 자동으로 준비합니다. 자동 준비에 실패하면 installer는 수동으로 실행할 설치 명령을 보여줍니다.

### Should I Use PowerShell Directly?

public instruction에서는 `.\install.cmd`를 사용합니다. 이 wrapper가 사용 가능한 PowerShell host를 선택하고 docs에 나온 같은 long flag spelling으로 arguments를 전달합니다.

### Must I Always Run As Administrator?

아닙니다. 대부분의 설치와 업데이트에는 일반 권한으로 충분합니다. 시스템 전역 변경이나 UAC가 필요한 경우에만 별도 관리자 terminal을 엽니다.
