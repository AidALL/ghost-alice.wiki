[🇺🇸 English](Design-Principles) | [🇰🇷 한국어](설계-원칙)

Ghost-ALICE aims to make the response model's work consistently more dependable by preserving the human user's actual objective, comparing results with original evidence, and correcting mismatches. Its design objective is a quality floor, not a ceiling: to keep the response model's work from falling below a quality the human user can accept when the response model faces unfamiliar code, long documents, complex verification or lost session context. A procedure, authenticated record, or passing individual check does not by itself establish that the result the human user requested is correct.

Ghost-ALICE is designed for a cooperative response model that follows the human user's instructions in the conversation and the installed common contract. An instruction that the human user enters in the conversation takes precedence over that contract for the matter and scope that the instruction addresses; rules in instruction files supply constraints. Ghost-ALICE catches the response model's mistakes, omissions and drift.

The response model retrieves what its next decision needs. When it needs original wording, it uses a ledger reference to request the relevant input or reply. It can reuse a supported result without sending the entire history again or repeating the work. The host manages its own conversation history.

## Comparison and feedback

The response model distinguishes the user's words (`user-said`) from its interpretation of the objective, constraints and acceptance criteria (`interpreted-as`). The model checks its interpretation against the user’s stated or approved objective, constraints and acceptance criteria, including any corrections. It retrieves the relevant input only when it needs exact wording that is missing from context. For work that requires tools, the model records a new or changed interpretation and shows it to the user in one line before acting. The user can correct it then or while work proceeds.

```mermaid
flowchart TD
    U["User requests work or corrects the model"] -->|Original words| I["Model checks its interpretation against the user’s instructions"]
    I -->|New or changed interpretation| V["Model shows its interpretation"]
    V -->|User corrects it| U
    I -->|A necessary decision is missing| Q["Model asks for the decision"]
    Q -->|User answers| U
    I -->|Authorized work| H["Host runs permitted tools"]
    H -->|Results and original evidence| C["Model checks each claim"]
    I -->|User’s goal, constraints and acceptance criteria| W["Model judges the whole answer"]
    C -->|Claim judgments| W
    W -->|Necessary and authorized correction| H
    W -->|Supported results and unresolved criteria| D["Model submits the reply to the host once"]
```

The model proceeds with authorized work after showing its interpretation. Silence does not imply approval. When the user corrects the model, the model stops conflicting actions and revises its interpretation. It discloses any conflicting changes already made and revisits only the affected decisions. It asks first if plausible readings would lead to different actions or only the user can make a required choice. The [work selection rules](https://github.com/AidALL/ghost-alice/blob/main/platforms/common-governance.md#work-selection) define the scope of direct answers and simple local lookups.

A mismatch identifies an observation to assess; it does not prove where the cause lies or require recovery. When the human user's objective and required dependencies are unaffected, the response model reports the detail as unresolved and may omit nonessential work. When correction is needed, it may widen its focus to a dependency or premise and then narrow its focus to the affected action after investigating the cause. Revising affected work does not require restarting every completed step. The response model preserves valid unaffected results, original sources and original verification times.

The absence of an observed mismatch does not prove completion. The response model must have positive support for the required criteria, including criteria for the combined result. A correct part can remain useful while the whole task is unresolved.

## Focus and the next check

Core requires no declaration that can only be made by knowing the future. The interpretation, the nature of an action, the location of a source and the task complexity level that the response model sets before the work are hypotheses, and the response model corrects them when the work reveals new facts. The response model chooses what to examine. The task complexity level follows from the work's verification burden, and the level's own check always runs; beyond it, the response model runs another check only when that check's outcome can change the next action or a criterion's judgment. [Focus and recovery](Focus-and-Recovery) defines micro, meso, macro and meta and the movement between them. [Verification and evidence](Verification-and-Evidence) defines comparison and the decision to perform another check. A wider focus does not automatically require more checks; a narrowly scoped claim can require demanding verification.

The model judges what the results mean. Core authenticates records and their links. The host runs permitted tools and displays the reply. [Architecture](Architecture#handoffs-and-stop) distinguishes the Stop notice from the reviewer’s judgment.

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
  X["Addon observation hook"]
  P["Contributor follows the project’s contributing guide"]
  C -->|"Claude Code adapter translates Core for Claude Code"| AC
  C -->|"Codex adapter translates Core for Codex"| AX
  AC -->|"installed into"| HC
  AX -->|"installed into"| HX
  U -->|"input; the response model first confirms what the human user wants: the starting point"| HC
  U -->|"input"| HX
  C -.->|"Core supplies instructions and records events<br/>that the host reports"| OUT
  HC -.->|Delivers registered events| X
  HX -.->|Delivers registered events| X
  P -->|"changes common instructions, skills and Core code"| C
  P -->|"maintains the host-specific translations"| AD
```

Read the figure from Core outward. Core is the collection of how the generative backend works under this philosophy: the common contract, the skills and procedures, and the Core code (hooks, ledger and context gateway). An adapter translates Core for one host and adds no rule of its own. Supporting another host, such as Gemini, means adding one adapter. The far side of an adapter is the host, not the response model: the generative backend, such as Claude or GPT, receives Core's instructions through its host. The context gateway is the one part that stands between a host and the generative backend's API, and it handles the model-side request format.

- The philosophy lives only in Core: the common contract, the skills and the Core code. An adapter translates Core for one host and carries no philosophy of its own. When the response model needs a Core rule before it has read the contract or when it cannot read it, the adapter carries that rule in the contract's words; any other restatement of a Core rule breaks this boundary.
- The host enforces permissions and displays the answer. The generative backend produces the response. Core supplies instructions and records events reported by the host. A Stop notice leaves the answer intact. If the context gateway cannot apply a selection to a supported request, it forwards the original request.
- The human user stands outside the structure, supplies the objective and authorizes work through instructions. Confirming what the human user wants is where the philosophy starts. io-trace lets the human user see what the response model accessed.
- An addon hook observes [permitted events](Addon-Authoring) that the host delivers. Core works independently of addons.
- Developers give each operation one owner and name the actor, object and action. Other callers refer to the procedure that owns a shared rule. When a copy is necessary, developers specify its purpose and when it applies. Before restoring material omitted from model input, they check what the user ultimately decided. See the [contributing guide](https://github.com/AidALL/ghost-alice/blob/main/CONTRIBUTING.md) for development procedures.

[Architecture: structure and boundaries](Architecture#structure-and-boundaries) shows what sits where.

---

[← Home](Home) · [Verification and Evidence →](Verification-and-Evidence)
