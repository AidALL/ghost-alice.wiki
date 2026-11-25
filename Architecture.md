[🇺🇸 English](Architecture) | [🇰🇷 한국어](아키텍처)

## Structure and boundaries

The human user supplies the objective and constraints and authorizes work through instructions. Core is the collection of how the generative backend works under this philosophy: the common contract, the skills and the Core code. An adapter translates Core for one host, Claude Code or Codex. The host executes the tool calls the response model requests and the registered hooks, then returns results to the relevant conversation. The response model in the current conversation follows Core's instructions, selects work and judges meaning.

```mermaid
flowchart TB
    subgraph GA["Ghost-ALICE"]
        C["Core: how the generative backend works under this philosophy<br/>common contract, skills, Core code"]
        AC["Claude Code adapter"]
        AX["Codex adapter"]
    end
    subgraph OUT["Outside Ghost-ALICE, behavior not guaranteed"]
        HC["Host: Claude Code"]
        HX["Host: Codex"]
        BC["Generative backend: Claude"]
        BX["Generative backend: GPT"]
    end
    U["Human user: supplies the objective and authorizes work"]
    AD["Add-on"]
    C -->|translated for Claude Code| AC
    C -->|translated for Codex| AX
    AC -->|installed into| HC
    AX -->|installed into| HX
    HC -->|model requests| BC
    HX -->|model requests| BX
    U -->|input| HC
    U -->|input| HX
    C -.->|Stop notice anyone can read| AD
```

Core and the adapters are Ghost-ALICE; the hosts and the generative backends are not. Ghost-ALICE therefore cannot guarantee how either one behaves; it instructs and records within the limits they expose. The human user and the add-ons also stand outside. [Design principles: structure boundaries](Design-Principles#structure-boundaries) explains why each boundary sits where it does.

## Handoffs and Stop

| Handoff | Input and actor's action | Return and next condition |
| --- | --- | --- |
| Response model → host → Core code | The response model supplies the current session identity, the current input that Core code recorded, and the work it selected within what the human user's instructions authorize. Core code validates the route bindings. | On success, Core code returns the registration sequence. Looking up that sequence in the same session retrieves the selected criteria’s descriptions and sources as registered. For an older record with missing fields, the reader marks the unavailable values. The [latest-registration lookup](https://github.com/AidALL/ghost-alice/blob/main/session-intent-analyzer/references/ledger-schema.md#core-response-projection) checks whether the most recently selected criteria can be used for the current response. If registration fails, Core code returns the reason. The host runs tool calls that its permission rules allow and returns actual observations. |
| Response model → host → Core code → response model | The response model identifies the complete draft, claims under review and original sources. Core code returns references to the items to judge and the original sources' locations and digests. | The response model judges each claim against its original sources, then makes a separate whole-response judgment using those judgments, the complete draft and the human user's objective and constraints. |
| Response model → host → Core code → response model | The response model submits both judgments. Core code validates their bindings and stores them together. | Core code returns the judgments' status and references. The response model submits a supported draft unchanged. When Core code returns an unsupported status or reports a missing prerequisite, the response model chooses the affected correction or reports what remains unresolved. |
| Host → Core code → host | At Stop, the host adapter passes the answer and the current input that Core code recorded to Core code. Core code compares the answer with its recorded review. | With an unsupported claim, an issue found in the check, an unresolved criterion or remaining work the response model declared: the host shows the progress and that work, then stops. With none of these: Core code returns no Stop notice and the host stops. In either case, when the session first waits for an input whose origin Core code could not confirm, the Stop can carry one intake warning, once per session and cause. |

At Stop, Core code compares and reports, then the host stops. The host has already displayed the answer, so the notice follows it.

```mermaid
flowchart TB
    T["Host, Claude Code or Codex: the response model finishes an answer and Stop fires"] -->|Host-specific Stop input| AI["Host adapter: convert to the common input"]
    AI -->|Common input: answer and the current input that Core code recorded| CG{"Core code: is there an unsupported claim, an issue found in the check,<br/>an unresolved criterion or remaining work the response model declared?"}
    CG -->|Common result: none| AO["Host adapter: no Stop notice; one intake warning can follow<br/>a first wait for an input of unconfirmed origin"]
    CG -->|Common result: present,<br/>with progress and remaining work the response model declared| AN["Host adapter: convert to a notice"]
    AO -->|No Stop notice| E["Host: stop and return control to the human user"]
    AN -->|Notice shown| E
```

An explanation creates no new completion proof. Recording, host delivery and business execution are separate results.

A supported answer can accurately describe unfinished work; partial evidence does not establish whole-task completion. A mismatch's location does not prove its cause, and the response model selects investigation or correction only as the human user's objective and required dependencies need. A recording error does not justify replaying unchanged business work.

The [source architecture](https://github.com/AidALL/ghost-alice/blob/main/architecture.md) owns the runtime diagram, exact interfaces and implementation references. The [owning review procedure](https://github.com/AidALL/ghost-alice/blob/main/coding-convention/verification-before-completion/SKILL.md#finalization-sequence) defines calls, evidence reuse, recording recovery and delivery. [Design principles](Design-Principles), [verification and evidence](Verification-and-Evidence), and [focus and recovery](Focus-and-Recovery) explain the model's reasoning.

---

[← Focus and Recovery](Focus-and-Recovery) · [Addon Authoring →](Addon-Authoring)
