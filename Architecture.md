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
    HC -.->|Registered observation events| AD
    HX -.->|Registered observation events| AD
```

Core and the adapters are Ghost-ALICE; the hosts and the generative backends are not. Ghost-ALICE therefore cannot guarantee how either one behaves; it instructs and records within the limits they expose. The human user and the add-ons also stand outside. [Design principles: structure boundaries](Design-Principles#structure-boundaries) explains why each boundary sits where it does.

## Handoffs and Stop

The response model distinguishes the user's instructions from its interpretation. Core stores the input text and links the model's interpretation and work selection to that input. On Claude Code, Core locates the transcript row for a received input separately. Stop does not search the transcript for an answer.

```mermaid
sequenceDiagram
    participant U as User
    participant H as Host
    participant M as Response model
    participant C as Core
    participant R as Authorized reviewer
    U->>H: Send request and constraints
    H->>C: Supply the prompt through the input hook
    H->>M: Deliver the request
    M->>C: Identify the input and work and submit the follow-up decision
    M->>H: Check evidence and purpose and submit the answer once
    H->>U: Display the answer
    H->>C: Send Stop with the answer text if available
    opt Host supplies text and Core can write the record
        C->>C: Store the text under a reply_key with confirmed links only
    end
    opt A notice is needed and display is permitted
        C-->>H: Return a separate notice
    end
    opt Review required and reply key available
        R->>C: Request the reply and records at delivery by reply_key
        C-->>R: Return the answer text and linked records
        R->>C: Identify claims and sources for review
        alt Core cannot confirm the selection at delivery
            C-->>R: Decline review preparation
        else Core confirms the selection
            C-->>R: Return a reference for this review
            R->>R: Assess each claim and the whole answer
            R->>C: Submit the reference and judgments
            C->>C: Check references and record judgments against this reply_key
        end
    end
```

- **Input and selection.** The response model names the input and work and supplies a follow-up decision each time it registers a selection. It lists all known actions for a later call or supplies an empty list if none are needed. Only when no action is known and a specific pending result determines whether any action is needed may the model submit `undecided`. Core then records the selection without a declaration. Core rejects an omitted decision.
- **Storage and notices.** Core stores the answer the host supplies at Stop under a new `reply_key`. It links the input and work selection only when it can confirm each one. If the text is absent, Core does not retrieve it from a transcript. If the input is uncertain, Core does not substitute another input. Core can notify the host about report format errors, unresolved criteria and declared follow-up. A notice cannot change the answer or start a task.
- **Review.** The reviewer gives Core the key. A key can retrieve a text-only record, but Core must confirm the selection at delivery to prepare a new review. Judgments belong only to that key. [Verification and evidence](Verification-and-Evidence) explains the basis for each judgment.

[Repository architecture](https://github.com/AidALL/ghost-alice/blob/main/architecture.md) · [Events an addon can observe](Addon-Authoring)

---

[← Focus and Recovery](Focus-and-Recovery) · [Addon Authoring →](Addon-Authoring)
