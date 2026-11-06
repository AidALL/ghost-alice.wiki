[🇺🇸 English](Design-Principles) | [🇰🇷 한국어](설계-원칙)

Ghost-ALICE aims to make the response model's work consistently more dependable by preserving the user's actual objective, comparing results with original evidence, and correcting mismatches. Its design objective is a quality floor, not a ceiling: to keep the response model's work from falling below a quality the user can accept when the response model faces unfamiliar code, long documents, complex verification or lost session context. A procedure, authenticated record, or passing individual check does not by itself establish that the user's requested result is correct.

Ghost-ALICE is designed for a cooperative response model that follows the user's instructions and the installed contract. It catches that model's mistakes, omissions and drift.

The response model is the model that answers the user in the native conversation. It constructs a provisional work plan, performs authorized actions, judges the results against their references, and revises the affected work when the comparison supplies a reason. The response model can change a procedure it selected when that procedure obstructs the user's objective. Checks that the user or the installed contract requires stay required, and a required check that cannot run leaves its criterion unresolved. More gates, more repetition, and longer prompts are not objectives. Ghost-ALICE reduces the input that reaches the generative backend. Each rule stays with one owner, other places point to it, and a summary says what is where. The measure is where a rule acts, not its character count: a copy placed where and when the rule must act stays, and so does what is needed after compaction or resumption.

## Comparison and feedback

Except for the user and host boxes, the decisions in this diagram belong to the response model. Arrows carry the result, evidence or condition used for the next decision. Actual review-file transport and storage follow the host-tool path in the [architecture](Architecture).

```mermaid
flowchart TB
    U["User: objective, constraints and permission"] -->|"Input as is (user-said)"| I["Model: interpret the input (interpreted-as):<br/>objective, constraints and done conditions"]
    I -->|Interpretation and its assumptions| Q{"Do the user's words leave more than one reasonable reading<br/>that changes the next action, or a decision only the user can make?"}
    Q -->|Yes| K["Model: end the answer with a question that states<br/>the assumption and what changes if it is wrong"]
    K -->|Confirmation question| U
    Q -->|No; the intent is clear| P["Model: choose work and relevant references"]
    P -->|Tool requests within authority| H["Host: execute permitted tools"]
    H -->|Actual observations and original sources| A["Model: draft the answer from the results"]
    A -->|Draft claims and source contents| C["First judgment: compare each claim<br/>with its original evidence"]
    C -->|Claim verdicts, sources and reasons| CW["Second judgment: compare the whole answer<br/>with the objective and constraints"]
    I -->|Input as is and interpreted objective, constraints and done conditions| CW
    CW -->|Conflicts, omissions and supported results| M{"Does a mismatch affect a required<br/>result or dependency?"}
    M -->|Yes| R["Investigate enough to select the affected correction"]
    R -->|Needed authorized action is available| P
    R -->|No justified action or prerequisite unavailable| N["Retain supported results and report<br/>the unresolved requirement"]
    M -->|No; retain nonessential unresolved details| S{"Does positive evidence support<br/>every required criterion, including the whole result?"}
    S -->|Yes| D["Report the supported result"]
    S -->|No| N
    N -->|Independent authorized work is available| P
    N -->|Supported results and unresolved requirements| U
    D -->|Supported result| U
    D -->|Changed evidence| P
```

Every input passes through interpretation before the model chooses work. The input as is (`user-said: `) stays in the host transcript. The model's interpretation (`interpreted-as: `) holds the objective, constraints and done conditions. For work that needs tools, the model, before the next tool call, records a new or changed interpretation in the intent ledger and shows it to the user as an `interpreted-as: ` line. A level-1 lookup that only reads local sources, with no modification, no external source and no analysis beyond reporting what it found, neither records nor shows an interpretation. When the lookup comes to require a modification, an external source, an analysis or a completion, fix or verification claim, the model records and shows the interpretation before its next tool call. When the user's words leave more than one reasonable reading and the next action differs between them, or when a decision belongs to the user, the model ends its answer with a confirmation question that states the assumption it made where the user's words were silent and what changes if it is wrong. The user's answer arrives as a new input. The second judgment compares the whole answer with the input as is and this interpretation.

A mismatch identifies an observation to assess; it does not prove where the cause lies or require recovery. When the objective and required dependencies are unaffected, the response model reports the detail as unresolved and may omit nonessential work. When correction is needed, it may widen its focus to a dependency or premise and then narrow its focus to the affected action after investigating the cause. Revising affected work does not require restarting every completed step. The response model preserves valid unaffected results, original sources and original verification times.

The absence of an observed mismatch does not prove completion. The response model must have positive support for the required criteria, including criteria for the combined result. A correct part can remain useful while the whole task is unresolved.

## Focus and the next check

Core requires no declaration that can only be made by knowing the future. The interpretation, the nature of an action, the location of a source and the task complexity level that the response model sets before the work are hypotheses, and the response model corrects them when the work reveals new facts. The response model chooses what to examine. The task complexity level follows from the work's verification burden, and the level's own check always runs; beyond it, the response model runs another check only when that check's outcome can change the next action or a criterion's judgment. [Focus and recovery](Focus-and-Recovery) defines micro, meso, macro and meta and the movement between them. [Verification and evidence](Verification-and-Evidence) defines comparison and the decision to perform another check. A wider focus does not automatically require more checks; a narrowly scoped claim can require demanding verification.

The response model following Core instructions judges meaning and evidence. Core code authenticates the submitted records and their bindings; it does not turn a recorded judgment into guaranteed truth. Core keeps a procedural floor at Stop: it compares the answer with its recorded review. When there is an unsupported claim, an issue found in the check, an unresolved criterion or remaining necessary work the response model declared, Core reports how far the work got and that work, and the host stops. Core does not start another turn. The native host invokes the model, tools and hooks and enforces tool permission. The [system architecture](Architecture) maps these responsibilities to the implementation.

- [Operating model](https://github.com/AidALL/ghost-alice/blob/main/platforms/common-governance.md#operating-model)
- [Source architecture](https://github.com/AidALL/ghost-alice/blob/main/architecture.md)

## Structure boundaries

The philosophy is implemented and operated inside one structure, and each boundary in it follows from the philosophy.

```mermaid
flowchart TB
  U["User<br/>supplies the objective and authority"]
  subgraph GA["Ghost-ALICE"]
    C["Core: how the generative backend works under this philosophy<br/>common contract, skills and procedures,<br/>Core code (hooks, ledger, context gateway)"]
    subgraph AD["Adapters: one per host, no rule of their own"]
      AC["for Claude Code"]
      AX["for Codex"]
    end
  end
  subgraph OUT["Outside Ghost-ALICE: behavior not guaranteed"]
    HC["Host app: Claude Code"] -->|"model requests"| BC["Generative backend: Claude"]
    HX["Host app: Codex"] -->|"model requests"| BX["Generative backend: GPT"]
  end
  X["Add-on<br/>outside Core, attaches its action after the notice"]
  P["The project's way of building<br/>contributing guide"]
  C -->|"translated; restates only rules needed before the contract is read, in the contract's words"| AD
  AC -->|"installed into"| HC
  AX -->|"installed into"| HX
  U -->|"input; the model confirms the intent first: the starting point"| HC
  U -->|"input"| HX
  C -.->|"instructions and records within the limits of hosts and backends;<br/>Core code blocks no tool call, answer or model request"| OUT
  C -.->|"Stop notice anyone can read"| X
  P -->|"builds and changes it, from outside"| GA
```

Read the figure from Core outward. Core is the collection of how the generative backend works under this philosophy: the common contract, the skills and procedures, and the Core code (hooks, ledger and context gateway). An adapter translates Core for one host and adds no rule of its own. Supporting another host, such as Gemini, means adding one adapter. The far side of an adapter is the host app, not the model: the generative backend, such as Claude or GPT, receives Core's instructions through its host app. The context gateway is the one part that stands between a host app and the model API, and it handles the model-side request format.

- The philosophy lives only in Core: the common contract, the skills and the Core code. An adapter translates Core for one host and carries no philosophy of its own. When the model needs a Core rule before it has read the contract or when it cannot read it, the adapter carries that rule in the contract's words; any other restatement of a Core rule breaks this boundary.
- The host app and the generative backend are outside Ghost-ALICE. Ghost-ALICE cannot guarantee how either one behaves; it supplies instructions and records through hooks within the limits they expose. Core code blocks no tool call, answer or model request by design, although its hooks and the context gateway could. Ghost-ALICE's own failure must not stop the user's work either.
- The user stands outside the structure and supplies the objective and authority. Confirming the user's intent is where the philosophy starts. io-trace is the device that lets the user see what the AI model touched.
- An add-on stands outside Core. Core knows no particular add-on and is complete without one; it leaves a Stop notice that anyone can read, and an add-on attaches its own action after that notice.
- The way the model works is part of Core's design. The way the project builds and changes Ghost-ALICE applies to building this structure and does not run inside it. Its implementation principles are these. Each responsibility has one owner. What has the same function or states the same fact, in any wording or call structure, stays once across code, prompts, prose, comments and tests, except a copy with an intentional difference or a copy placed where the rule must act. A name sets a responsibility and follows logic, not an official name. What was removed to reduce input is not restored before the final decision is traced. The contribution procedure is in the [contributing guide](https://github.com/AidALL/ghost-alice/blob/main/CONTRIBUTING.md).

[Architecture: structure and boundaries](Architecture#structure-and-boundaries) shows what sits where.

---

[← Home](Home) · [Verification and Evidence →](Verification-and-Evidence)
