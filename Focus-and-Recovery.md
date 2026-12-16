[🇺🇸 English](Focus-and-Recovery) | [🇰🇷 한국어](판단-범위와-복구)

The response model chooses the object of its next judgment from the human user's objective, current results and contrary evidence. The four focus layers are alternative scopes of investigation. They are not four mandatory stages, a one-way escalation ladder, or four levels of verification intensity.

## Four focus layers

| Focus | Object of judgment | Example of a decision the response model makes within what the human user's instructions already authorize |
| --- | --- | --- |
| micro | An individual action, edit, result or field | Correct a wrong argument or a result that contradicts its source. |
| meso | A subtask or source-to-target mapping | Revise a subtask's method or correct which source supports which target. |
| macro | The combined result and its dependencies | Revise the division or integration of work when correct parts do not satisfy the human user's overall objective. |
| meta | The necessity of the work or a premise governing it | Remove an unnecessary discretionary check, question the response model's assumed objective, or identify a decision only the human user can make. |

The response model first judges whether an observed mismatch affects the human user's objective or a necessary dependency. It reports a nonessential branch as unresolved and need not investigate or recover it. When investigation is needed, the observed mismatch is the starting point for locating the cause. Evidence may justify widening the investigation to a dependency, shared assumption or task definition. Once the cause and affected targets are sufficiently identified for the next action, the response model narrows its work to those targets. A scope change preserves valid unaffected results and does not authorize work beyond the human user's instructions.

Before carrying out new work, a new file or a follow-up that it thought of itself, the response model first judges whether that work is necessary. The response model can correct its own assumption, abandon unnecessary discretionary work, or revise its own implementation plan within what the human user's instructions already authorize. The response model asks the human user when a necessary decision is one only the human user can make and the human user has not made it. It does not silently discard a requirement the human user explicitly stated or change a constraint the human user set.

## Focus and verification burden

All choices below are made by the response model. The diagram separates the investigation target from the evidence needed; its arrows are decision conditions or observations. The response model requests an actual correction through host tools, and the returned result becomes the next comparison input. Evidence can widen or narrow the focus or identify another target at the same scope; visiting all four is unnecessary.

```mermaid
flowchart TB
    I["Response model reads the human user’s objective, actual results<br/>and contrary original evidence"] -->|Human user’s objective, results and contrary evidence| F{"What needs investigation now?"}
    F -->|One action or result| MI["micro: individual result"]
    F -->|Subtask or source-to-target match| ME["meso: subtask or mapping"]
    F -->|Combined output or dependencies| MA["macro: integrated result"]
    F -->|Necessity or governing assumption| MT["meta: work premise"]
    MI -->|Selected uncertainty| B{"What does the task complexity level<br/>require for the selected uncertainty?"}
    ME -->|Selected uncertainty| B
    MA -->|Selected uncertainty| B
    MT -->|Selected uncertainty| B
    B -->|"level-1: one lightweight check"| L["Compare the result with its original reference"]
    B -->|"level-2 or level-3: checkpoints or the comparison loop"| H["Separate the uncertain claims, mappings<br/>or dependencies and compare their references"]
    L -->|Findings and unresolved uncertainty| D{"Response model: choose the next action<br/>within what the human user’s instructions authorize"}
    H -->|Findings and unresolved uncertainty| D
    D -->|Evidence identifies another investigation target| F
    D -->|Evidence justifies a correction the human user’s objective or a required dependency needs, within what the human user’s instructions authorize| C["Response model requests the affected correction through host tools;<br/>checks only conditions that the change affects"]
    C -->|Actual changed result and retained evidence| I
    D -->|Required criteria have positive support| A["Retain the result and assess its role in the whole task"]
    D -->|No effect on the human user’s objective or required dependencies| O["Report the detail as unresolved and omit discretionary work"]
    D -->|No useful next check or unavailable prerequisite| U["Report the unresolved branch;<br/>continue independent work that the human user’s instructions authorize, if available"]
    A -->|Supported result| W["Whole-response judgment<br/>in Verification and evidence"]
    O -->|Detail kept as unresolved| W
    U -->|Unresolved branch report| W
    U -->|Independent work that the human user’s instructions authorize remains| I
```

Beyond the level's own check, the response model chooses each further check only when identifiable outcomes can change its next action or criterion judgment. A different focus label alone is not a reason for another check. [Verification and evidence](Verification-and-Evidence) owns the comparison and checking procedure, including positive support, required observations and evidence reuse.

## Correction, authority and stopping

The response model may reconsider a reference or interpretation it selected when contrary evidence challenges that choice. The response model preserves the original source and distinguishes an interpretation correction from a proposed change to the human user's requirement. It does not rewrite evidence or requirements to remove a mismatch.

Stopping a check, fulfilling a task and waiting for a prerequisite are different outcomes. Repeated unchanged failure does not justify the same attempt again. If the response model identifies no justified further check, it reports the unresolved criterion rather than claiming completion or claiming to have exhausted every possible check. If a necessary decision is one only the human user can make and the human user has not made it, the response model asks the human user for that decision. Other unavailable prerequisites or actual resource limits suspend only their dependent work; independent work that the human user's instructions authorize remains eligible. An explicit stop from the human user governs the work the human user stopped.

A wider investigation or a registered work item does not itself execute that work. The [system architecture](Architecture) identifies the response model, Core code and host responsible for the actual judgments, records and execution handoffs.

- [Work necessity](https://github.com/AidALL/ghost-alice/blob/main/necessity-gate/SKILL.md)
- [Work boundary](https://github.com/AidALL/ghost-alice/blob/main/boundary-contract/SKILL.md)
- [Repair limits](https://github.com/AidALL/ghost-alice/blob/main/coding-convention/systematic-debugging/SKILL.md#incident-accounting-and-continuation)

[Correcting an interpretation](Design-Principles#comparison-and-feedback) · [Documentation](https://github.com/AidALL/ghost-alice/blob/main/docs/README.md)

---

[← Verification and Evidence](Verification-and-Evidence) · [Architecture →](Architecture)
