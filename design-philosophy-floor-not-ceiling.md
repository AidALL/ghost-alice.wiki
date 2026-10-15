# Design Principles

Language: English | [한국어](design-philosophy-floor-not-ceiling_ko)

Ghost-ALICE aims to make the assistant's work consistently more dependable by preserving the user's actual objective, comparing results with original evidence, and correcting mismatches. The design objective is a higher quality floor for that work. A procedure, authenticated record, or passing individual check does not by itself establish that the user's requested result is correct.

Ghost-ALICE is designed for a cooperative responding model that follows the user's instructions and the installed contract. It catches that model's mistakes, omissions and drift.

The current-session assistant is the model responding in the native conversation. It constructs a provisional work plan, performs authorized actions, judges the results against their references, and revises the affected work when the comparison supplies a reason. The assistant can change a procedure it selected when that procedure obstructs the user's objective. Checks that the user or the installed contract requires stay required, and a required check that cannot run leaves its criterion unresolved. More gates, more repetition, and longer prompts are not objectives.

## Comparison and feedback

Except for the user and host boxes, the decisions in this diagram belong to the model responding in the current conversation. Arrows carry the result, evidence or condition used for the next decision. Actual review-file transport and storage follow the host-tool path in the [architecture](ghost-alice-os-design_en).

```mermaid
flowchart TB
    U["User: objective, constraints and permission"] -->|Required result and allowed actions| P["Model: choose work and relevant references"]
    P -->|Tool requests within authority| H["Host: execute permitted tools"]
    H -->|Actual observations and original sources| A["Model: draft the answer from the results"]
    A -->|Draft claims and source contents| C["First judgment: compare each claim<br/>with its original evidence"]
    C -->|Claim verdicts, sources and reasons| CW["Second judgment: compare the whole answer<br/>with the objective and constraints"]
    U -->|Objective and constraints| CW
    CW -->|Conflicts, omissions and supported results| M{"Does a mismatch affect a required<br/>result or dependency?"}
    M -->|Yes| R["Investigate enough to select the affected correction"]
    R -->|Needed authorized action is available| P
    R -->|No justified action or prerequisite unavailable| N["Retain supported results and report<br/>the unresolved requirement"]
    M -->|No; retain nonessential unresolved details| S{"Does positive evidence support<br/>every required criterion, including the whole result?"}
    S -->|Yes| D["Report the supported result"]
    S -->|No| N
    N -->|Independent authorized work is available| P
    D -->|Relevant user feedback or changed evidence| P
```

A mismatch identifies an observation to assess; it does not prove where the cause lies or require recovery. When the objective and required dependencies are unaffected, the assistant may leave the detail unresolved or omit nonessential work. When correction is needed, it may widen its focus to a dependency or premise and then narrow its focus to the affected action after investigating the cause. Revising affected work does not require restarting every completed step. The assistant preserves valid unaffected results, original sources and original verification times.

The absence of an observed mismatch does not prove completion. The assistant must have positive support for the required criteria, including criteria for the combined result. A correct part can remain useful while the whole task is unresolved.

## Two independent decisions

The assistant chooses both what to examine and how much verification the judgment needs. [Focus and recovery](operating-model-fallback-and-escalation) defines micro, meso, macro and meta and the movement between them. [Verification and evidence](operating-model-closed-loop-reasoning) defines comparison, simple and complex work, and the decision to perform another check. A wider focus does not automatically require more checks; a narrowly scoped claim can require demanding verification.

The assistant following Core instructions judges meaning and evidence. Core code authenticates the submitted records and their bindings; it does not turn a recorded judgment into guaranteed truth. Core keeps a procedural floor at Stop: it compares the completion claim in the answer with the recorded review and the remaining necessary work. When the claim lacks that support or necessary work remains, Core reports how far the work got and the recorded necessary work, and the host stops. Core does not start another turn. The native host invokes the model, tools and hooks and enforces tool permission. The [system architecture](ghost-alice-os-design_en) maps these responsibilities to the implementation.

- [Operating model](https://github.com/AidALL/ghost-alice/blob/main/platforms/common-governance.md#operating-model)
- [Architecture](https://github.com/AidALL/ghost-alice/blob/main/architecture.md)
