[🇺🇸 English](Design-Principles) | [🇰🇷 한국어](설계-원칙)

Ghost-ALICE aims to make the response model's work consistently more dependable by preserving the human user's actual objective, comparing results with original evidence, and correcting mismatches. Its design objective is a quality floor, not a ceiling: to keep the response model's work from falling below a quality the human user can accept when the response model faces unfamiliar code, long documents, complex verification or lost session context. A procedure, authenticated record, or passing individual check does not by itself establish that the result the human user requested is correct.

Ghost-ALICE is designed for a cooperative response model that follows the human user's instructions in the conversation and the installed common contract. An instruction that the human user enters in the conversation takes precedence over that contract for the matter and scope that the instruction addresses; rules in instruction files supply constraints. Ghost-ALICE catches the response model's mistakes, omissions and drift.

The response model is the model that answers the human user in the host conversation. It constructs a provisional work plan, performs actions that the human user's instructions authorize, judges the results against their references, and revises the affected work when the comparison supplies a reason. The response model can change a procedure it selected when that procedure obstructs the human user's objective. Checks that the human user or the installed common contract requires stay required, and a required check that cannot run leaves its criterion unresolved. More gates, more repetition, and longer prompts are not objectives. Ghost-ALICE reduces the model input the host sends to the generative backend. Each rule stays with one owner, other places point to it, and a summary says what is where. The measure is where a rule acts, not its character count: a copy placed where and when the rule must act stays, and so does what is needed after compaction or resumption.

## Comparison and feedback

Except for the human user and host boxes, the decisions in this diagram belong to the response model. Arrows carry the result, evidence or condition used for the next decision. Actual review-file transport and storage follow the host-tool path in the [architecture](Architecture).

```mermaid
flowchart TB
    U["Human user: supplies the objective and constraints,<br/>authorizes work through instructions"] -->|"Input as written (user-said)"| I["Response model: interpret the input the response model is answering (interpreted-as):<br/>objective, constraints and acceptance criteria with source labels the response model assigned"]
    I -->|Interpretation and its assumptions| Q{"Does the human user’s input leave more than one reasonable reading<br/>that changes the next action, or a decision only the human user can make?"}
    Q -->|Yes| K["Response model: end the answer with a question that states<br/>the assumption and what changes if it is wrong"]
    K -->|Confirmation question| U
    Q -->|No; what the human user wants is clear| P["Response model: choose work and relevant references"]
    P -->|The response model sends tool requests within what the human user’s instructions authorize| H["Host: execute tool calls its permission rules allow"]
    H -->|Actual observations and original sources| A["Response model: draft the answer from the results"]
    A -->|Draft claims and source contents| C["Response model’s first judgment: compare each claim<br/>with its original evidence"]
    C -->|Claim verdicts, sources and reasons| CW["Response model’s second judgment: compare the whole answer<br/>with the human user’s objective and constraints"]
    I -->|Human user’s input as written and the objective, constraints and acceptance criteria in the response model’s interpretation| CW
    CW -->|Conflicts, omissions and supported results| M{"Does a mismatch affect a required<br/>result or dependency?"}
    M -->|Yes| R["Investigate enough to select the affected correction"]
    R -->|An action the human user’s objective or a required dependency needs is available within what the human user’s instructions authorize| P
    R -->|No justified action or prerequisite unavailable| N["Retain supported results and report<br/>the unresolved requirement"]
    M -->|No; retain nonessential unresolved details| S{"Does positive evidence support<br/>every required criterion, including the whole result?"}
    S -->|Yes| D["Report the supported result"]
    S -->|No| N
    N -->|Independent work that the human user’s instructions authorize is available| P
    N -->|Supported results and unresolved requirements| U
    D -->|Supported result| U
    D -->|Changed evidence| P
```

On every input, the response model interprets what the human user wants before choosing work. The human user's input as written (`user-said: `) stays in the host's transcript. The response model's `interpreted-as` record holds the objective, constraints and acceptance criteria, each criterion carrying the source label the response model assigned. For work that needs tools, the response model, before the next tool call, records a new or changed interpretation in the intent ledger and shows it to the human user as an `interpreted-as: ` line. A level-1 lookup that only reads local sources, with no modification, no external source and no analysis beyond reporting what it found, neither records nor shows an interpretation. When the lookup comes to require a modification, an external source, an analysis or a completion, fix or verification claim, the response model records and shows the interpretation before its next tool call. When the human user's input leaves more than one reasonable reading and the next action differs between them, or when a decision is one only the human user can make, the response model ends its answer with a confirmation question that states the assumption it made where the human user's input was silent and what changes if it is wrong. The human user's answer arrives as a new input. The second judgment compares the whole answer with the human user's input as written and this interpretation.

A mismatch identifies an observation to assess; it does not prove where the cause lies or require recovery. When the human user's objective and required dependencies are unaffected, the response model reports the detail as unresolved and may omit nonessential work. When correction is needed, it may widen its focus to a dependency or premise and then narrow its focus to the affected action after investigating the cause. Revising affected work does not require restarting every completed step. The response model preserves valid unaffected results, original sources and original verification times.

The absence of an observed mismatch does not prove completion. The response model must have positive support for the required criteria, including criteria for the combined result. A correct part can remain useful while the whole task is unresolved.

## Focus and the next check

Core requires no declaration that can only be made by knowing the future. The interpretation, the nature of an action, the location of a source and the task complexity level that the response model sets before the work are hypotheses, and the response model corrects them when the work reveals new facts. The response model chooses what to examine. The task complexity level follows from the work's verification burden, and the level's own check always runs; beyond it, the response model runs another check only when that check's outcome can change the next action or a criterion's judgment. [Focus and recovery](Focus-and-Recovery) defines micro, meso, macro and meta and the movement between them. [Verification and evidence](Verification-and-Evidence) defines comparison and the decision to perform another check. A wider focus does not automatically require more checks; a narrowly scoped claim can require demanding verification.

The response model following Core instructions judges meaning and evidence. Core code authenticates the submitted records and their bindings; it does not turn a recorded judgment into guaranteed truth. Core code keeps a procedural floor at Stop: it compares the answer with its recorded review. When there is an unsupported claim, an issue found in the check, an unresolved criterion or remaining necessary work the response model declared, Core code reports how far the work got and that work, and the host stops. Core code does not start another turn. The host invokes the response model, tools and hooks and enforces its tool permission rules. The [system architecture](Architecture) maps these responsibilities to the implementation.

- [Operating model](https://github.com/AidALL/ghost-alice/blob/main/platforms/common-governance.md#operating-model)
- [Source architecture](https://github.com/AidALL/ghost-alice/blob/main/architecture.md)

## Structure boundaries

The philosophy is implemented and operated inside one structure, and each boundary in it follows from the philosophy.

```mermaid
flowchart TB
  U["Human user<br/>supplies the objective and authorizes work"]
  subgraph GA["Ghost-ALICE"]
    C["Core: how the generative backend works under this philosophy<br/>common contract, skills and procedures,<br/>Core code (hooks, ledger, context gateway)"]
    subgraph AD["Adapters: one per host, no rule of their own"]
      AC["for Claude Code"]
      AX["for Codex"]
    end
  end
  subgraph OUT["Outside Ghost-ALICE: behavior not guaranteed"]
    HC["Host: Claude Code"] -->|"model requests"| BC["Generative backend: Claude"]
    HX["Host: Codex"] -->|"model requests"| BX["Generative backend: GPT"]
  end
  X["Add-on<br/>outside Core, attaches its action after the notice"]
  P["Contributor follows the project’s contributing guide"]
  C -->|"Claude Code adapter translates Core for Claude Code"| AC
  C -->|"Codex adapter translates Core for Codex"| AX
  AC -->|"installed into"| HC
  AX -->|"installed into"| HX
  U -->|"input; the response model first confirms what the human user wants: the starting point"| HC
  U -->|"input"| HX
  C -.->|"instructions and records within the limits of hosts and backends;<br/>Core code blocks no tool call, answer or model request"| OUT
  C -.->|"Stop notice anyone can read"| X
  P -->|"changes common instructions, skills and Core code"| C
  P -->|"maintains the host-specific translations"| AD
```

Read the figure from Core outward. Core is the collection of how the generative backend works under this philosophy: the common contract, the skills and procedures, and the Core code (hooks, ledger and context gateway). An adapter translates Core for one host and adds no rule of its own. Supporting another host, such as Gemini, means adding one adapter. The far side of an adapter is the host, not the response model: the generative backend, such as Claude or GPT, receives Core's instructions through its host. The context gateway is the one part that stands between a host and the generative backend's API, and it handles the model-side request format.

- The philosophy lives only in Core: the common contract, the skills and the Core code. An adapter translates Core for one host and carries no philosophy of its own. When the response model needs a Core rule before it has read the contract or when it cannot read it, the adapter carries that rule in the contract's words; any other restatement of a Core rule breaks this boundary.
- The host and the generative backend are outside Ghost-ALICE. Ghost-ALICE cannot guarantee how either one behaves; it supplies instructions and records through hooks within the limits they expose. Core code blocks no tool call, answer or model request by design, although its hooks and the context gateway could. Ghost-ALICE's own failure must not stop the human user's work either.
- The human user stands outside the structure, supplies the objective and authorizes work through instructions. Confirming what the human user wants is where the philosophy starts. io-trace lets the human user see what the response model accessed.
- An add-on stands outside Core. Core knows no particular add-on and is complete without one; it leaves a Stop notice that anyone can read, and an add-on attaches its own action after that notice.
- The way the response model works is part of Core's design. The way the project builds and changes Ghost-ALICE applies to building this structure and does not run inside it. Its implementation principles are these. Each responsibility has one owner. What has the same function or states the same fact, in any wording or call structure, stays once across code, prompts, prose, comments and tests, except a copy with an intentional difference or a copy placed where the rule must act. A name sets a responsibility and follows logic, not an official name. What was removed to reduce model input is not restored before the response model traces the human user's final decision. The contribution procedure is in the [contributing guide](https://github.com/AidALL/ghost-alice/blob/main/CONTRIBUTING.md).

[Architecture: structure and boundaries](Architecture#structure-and-boundaries) shows what sits where.

---

[← Home](Home) · [Verification and Evidence →](Verification-and-Evidence)
