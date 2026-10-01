# Ghost-ALICE OS

언어: [🇺🇸 English](Home) | 🇰🇷 한국어

이 Wiki는 Ghost-ALICE OS 설계 문서와 사용자 안내를 보관합니다. runtime execution의 normative SSOT는 main repository의 `README.md`, `AGENTS.md`, `skill-catalog/session-gates.json`, `docs/policies/`, `official-docs/derived/`에 있습니다.

Ghost-ALICE OS는 work quality floor에서 출발합니다. unfamiliar tasks, complex verification, context shifts 중 작업이 acceptable floor 아래로 떨어지지 않게 하는 agent governance operating layer입니다.

## Core + Autopilot 0.4.1

복제한 Core 저장소에서 다음 명령을 실행하시면 에이전트 플랫폼을 자동으로 감지하여 Core와 Autopilot을 함께 설치합니다.

```bash
bash install.sh --addon autopilot
```

복제 절차, 운영체제별 명령과 플랫폼 선택은 [상세 설치 안내](https://github.com/AidALL/ghost-alice/blob/main/docs/ko/getting-started/installation.md)를 확인해 주세요. Autopilot의 기술적 최소 Core 버전은 0.4.0입니다. 정확한 현재 세션의 실행을 선택하고 명시적인 실행 권한을 보존합니다. 설치 자체가 실행을 승인하지는 않습니다.

Ghost-ALICE는 상태 질문과 교정 중에도 승인된 작업을 이어가며 명시적인 일시정지를 존중하고 완료 보고를 실제 검증한 작업과 연결합니다. Codex의 짧은 관리 부트스트랩은 완전하게 제공된 프로젝트 계약을 먼저 사용하며, 그렇지 않으면 실제 작업 전에 관리되는 `ghost-alice-governance.md`에서 전체 계약을 읽습니다.

## Start Here

| Document | Contents |
| --- | --- |
| [Team onboarding](team-onboarding_ko) | install, update, removal, offboarding, terminal command references |
| [Install troubleshooting](install-troubleshooting_ko) | `git pull` identity errors, merge conflicts, local checkout reset, installer rerun flow |
| [Windows installation tips](windows-install-tips_ko) | native wrapper command, Windows path handling, administrator terminals, encoding cautions |
| [Addon authoring](addon-authoring_ko) | third-party addon manifest format과 install behavior |

## Design Philosophy

| Document | Contents |
| --- | --- |
| [Ghost-ALICE OS full design](ghost-alice-os-design_ko) | floor-first philosophy, semantic atom decomposition, Work-Impact Projection, session gate, evidence/source locator, intent/trace feedback |
| [Design Philosophy: Floor, Not Ceiling](design-philosophy-floor-not-ceiling_ko) | work-quality floor, verification burden, governance attachment, documentation hygiene |
| [Operating Model: Closed-Loop Reasoning](operating-model-closed-loop-reasoning_ko) | state, reference, mismatch, task-complexity-level-1/2/3 verification intensity, static graphs와 runtime loops의 분리 |
| [Operating Model: Fallback and Escalation](operating-model-fallback-and-escalation_ko) | micro, meso, macro, meta focus layers, fallback authority, escalation criteria |

## English Counterparts

| Korean | English |
| --- | --- |
| Home_ko | [Home](Home) |
| [Team onboarding ko](team-onboarding_ko) | [Team onboarding](team-onboarding) |
| [Install troubleshooting ko](install-troubleshooting_ko) | [Install troubleshooting](install-troubleshooting) |
| [Windows installation tips ko](windows-install-tips_ko) | [Windows installation tips](windows-install-tips) |
| [Addon authoring ko](addon-authoring_ko) | [Addon authoring](addon-authoring) |
| [Ghost-ALICE OS full design ko](ghost-alice-os-design_ko) | [Ghost-ALICE OS full design](ghost-alice-os-design_en) |
| [Design Philosophy: Floor, Not Ceiling ko](design-philosophy-floor-not-ceiling_ko) | [Design Philosophy: Floor, Not Ceiling](design-philosophy-floor-not-ceiling) |
| [Operating Model: Closed-Loop Reasoning ko](operating-model-closed-loop-reasoning_ko) | [Operating Model: Closed-Loop Reasoning](operating-model-closed-loop-reasoning) |
| [Operating Model: Fallback and Escalation ko](operating-model-fallback-and-escalation_ko) | [Operating Model: Fallback and Escalation](operating-model-fallback-and-escalation) |
