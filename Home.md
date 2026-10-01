# Ghost-ALICE OS

Language: 🇺🇸 English | [🇰🇷 한국어](Home_ko)

This wiki stores Ghost-ALICE OS design documents and user guides. The main repository remains the normative SSOT for runtime execution: `README.md`, `AGENTS.md`, `skill-catalog/session-gates.json`, `docs/policies/`, and `official-docs/derived/`.

Ghost-ALICE OS starts from the floor of work quality. It is an agent governance operating layer that keeps work from falling below the acceptable floor during unfamiliar tasks, complex verification, and context shifts.

## Core + Autopilot 0.4.1

From the cloned Core repository, install Core and Autopilot together with automatic agent-platform detection:

```bash
bash install.sh --addon autopilot
```

Use the [detailed installation guide](https://github.com/AidALL/ghost-alice/blob/main/docs/getting-started/installation.md) for cloning, OS-native commands and platform selection. Autopilot's technical minimum remains Core 0.4.0. It selects the exact current-session run and preserves explicit run authority. Installation does not approve a run.

Ghost-ALICE preserves approved work across status questions and corrections, respects explicit pauses, and connects each completion claim to the work actually verified. Codex uses a short managed bootstrap: a complete supplied project contract takes precedence; otherwise the managed `ghost-alice-governance.md` supplies the full contract before actionable work.

## Start Here

| Document | Contents |
| --- | --- |
| [Team onboarding](team-onboarding) | Install, update, removal, offboarding, and terminal command references |
| [Install troubleshooting](install-troubleshooting) | `git pull` identity errors, merge conflicts, local checkout reset, and installer rerun flow |
| [Windows installation tips](windows-install-tips) | Native wrapper commands, Windows path handling, administrator terminals, and encoding cautions |
| [Addon authoring](addon-authoring) | Third-party addon manifest format and install behavior |

## Design Philosophy

| Document | Contents |
| --- | --- |
| [Ghost-ALICE OS full design](ghost-alice-os-design_en) | Floor-first philosophy, semantic atom decomposition, Work-Impact Projection, session gate, evidence/source locator, and intent/trace feedback |
| [Design Philosophy: Floor, Not Ceiling](design-philosophy-floor-not-ceiling) | Work-quality floor, verification burden, governance attachment, and documentation hygiene |
| [Operating Model: Closed-Loop Reasoning](operating-model-closed-loop-reasoning) | State, reference, mismatch, task-complexity-level-1/2/3 verification intensity, and separation between static graphs and runtime loops |
| [Operating Model: Fallback and Escalation](operating-model-fallback-and-escalation) | Micro, meso, macro, and meta focus layers, fallback authority, and escalation criteria |

## Korean Counterparts

| English | Korean |
| --- | --- |
| Home | [Home_ko](Home_ko) |
| [Team onboarding](team-onboarding) | [Team onboarding ko](team-onboarding_ko) |
| [Install troubleshooting](install-troubleshooting) | [Install troubleshooting ko](install-troubleshooting_ko) |
| [Windows installation tips](windows-install-tips) | [Windows installation tips ko](windows-install-tips_ko) |
| [Addon authoring](addon-authoring) | [Addon authoring ko](addon-authoring_ko) |
| [Ghost-ALICE OS full design](ghost-alice-os-design_en) | [Ghost-ALICE OS full design ko](ghost-alice-os-design_ko) |
| [Design Philosophy: Floor, Not Ceiling](design-philosophy-floor-not-ceiling) | [Design Philosophy: Floor, Not Ceiling ko](design-philosophy-floor-not-ceiling_ko) |
| [Operating Model: Closed-Loop Reasoning](operating-model-closed-loop-reasoning) | [Operating Model: Closed-Loop Reasoning ko](operating-model-closed-loop-reasoning_ko) |
| [Operating Model: Fallback and Escalation](operating-model-fallback-and-escalation) | [Operating Model: Fallback and Escalation ko](operating-model-fallback-and-escalation_ko) |
