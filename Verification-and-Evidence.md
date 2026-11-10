[🇺🇸 English](Verification-and-Evidence) | [🇰🇷 한국어](검증과-증거)

The response model compares a provisional result with a relevant reference to decide whether to adopt that result, correct affected work, or retain an unresolved criterion. This comparison is part of producing the result the human user requested, not only a final report-format check. The [design principles](Design-Principles) show the comparison and feedback loop; [focus and recovery](Focus-and-Recovery) explains how the response model selects its investigation scope.

## Result, reference and judgment

| Element | Meaning and responsibility |
| --- | --- |
| Provisional result | The response model's claim, artifact, source-to-target mapping, plan, or combined output under review. |
| Reference | The original source, criterion the human user requested, constraint the human user agreed to, relevant specification, or actual observation against which that result is judged. The response model identifies its location and relevance. |
| Comparison | The response model checks whether the reference supports the result's actual meaning and scope and considers contrary evidence. |
| Decision | The response model identifies what the comparison supports, contradicts, or leaves unresolved and chooses the next action within what the human user's instructions authorize. |

The reference and result are distinct. A matching identifier, hash, schema, or recorded verdict can establish an identity or recording fact; it cannot establish that a source supports a claim's meaning. Core code authenticates the review's bindings. The response model following Core verification instructions remains responsible for the semantic judgment.

Contrary evidence can show that the response model selected the wrong reference, mapped a source to the wrong target, or misinterpreted a criterion. The response model corrects that selection, mapping, or interpretation and retains the original evidence. It does not alter source content or weaken the human user's constraints to make its result pass. A change to a requirement the human user set requires the human user's decision.

The response model performs two distinct semantic judgments in order.

| Stage | Input | Judgment and output |
| --- | --- | --- |
| 1 · Claim evidence judgment | Individual claims and original sources | Judge whether each claim is supported, contradicted or unresolved; retain the individual judgments. |
| 2 · Whole-response judgment | Stage 1 judgments, the human user's input as written (`user-said: `), the objective and constraints in the response model's `interpreted-as` record, and the complete draft | Judge overall fit, omissions, conflicts and remaining requirements. Correct individual claims do not establish that the complete answer fulfills the human user's objective. |

A response model tends to rate its own output favorably, so the whole-response judgment compares the answer with criteria the human user stated or approved, and the response model does not count its own favorable judgment of the answer as evidence. When the response model infers a required criterion, it reports that criterion as an assumption together with the result. When a result that is costly to reverse depends on a whole-result criterion whose only reference is the response model's own reading, the response model uses an independent review for that criterion.

For an answer that requires a recorded review, the response model identifies the draft's claims and original sources and performs both judgments against the exact inputs returned through host tools. Core code stores the per-claim judgments and whole-response judgment together. Source-backed explanations retain both judgments without creating completion criteria, a completion block or a new verification time. A supported answer may accurately describe incomplete work; its unresolved criteria stay unmet.

The [source architecture](https://github.com/AidALL/ghost-alice/blob/main/architecture.md#responsibilities-and-flow) names the actors, inputs and returns. The [owning review procedure](https://github.com/AidALL/ghost-alice/blob/main/coding-convention/verification-before-completion/SKILL.md#finalization-sequence) defines executable calls and recording recovery.

## Verification burden and the three levels

Complexity is measured by verification burden, not tool count. Even a task that looks simple is complex when it includes these conditions.

- A source must be selected.
- Source and target require interpretation or mapping.
- A schema, form, policy or platform contract imposes strong constraints.
- A claim, number or external behavior affects later decisions.
- Recovery is expensive if the result is wrong.

This task complexity level follows from these properties of the work, and the loop strength follows from the level. When the work reveals a property it did not show at first, the level changes with it. Adversarial verification uses a separate claim scale, the verification complexity level, to decide how many reviewers challenge a claim.

| Level | Nature of the work | Loop strength |
| --- | --- | --- |
| level-1 | Obvious, or cheap to recover from if wrong | One lightweight check |
| level-2 | Needs source choice, form mapping or external evidence | Checkpoint-based comparison with the references |
| level-3 | Claims, numbers, policy, research, implementation and documentation interlock | The comparison loop is the work itself |

More tool calls do not make a task level-3. A short copy task can be level-2 or higher when source selection and target mapping matter.

## Another check, completion, or an unresolved result

The level's own check always runs. Beyond it, the next check follows from what the comparison leaves unresolved. Before an additional check, the response model identifies the uncertainty, the observation that can distinguish the relevant alternatives, and how attainable outcomes would change the next action or criterion judgment. If no such outcome is identifiable, the response model does not add that check. Checks that the human user or the installed common contract requires remain required; an unavailable required observation leaves its criterion unresolved. When several interdependent claims determine the result, the response model separates the comparisons as the dependencies appear, judges the combined result as well as its parts, and uses independent review when that review addresses an identified uncertainty.

The response model reuses valid unchanged evidence with its original source and verification time. An actual relevant change, contrary observation, a recheck that the human user explicitly requested, or a materially broader claim reopens only affected evidence. Recording or formatting failure alone does not require repeating the underlying business operation.

| State | Consequence |
| --- | --- |
| Evidence supports the required criteria, including the combined result | The response model may report that the result the human user requested is fulfilled. |
| A criterion is unsupported and a justified action that the human user's instructions authorize is available | The response model retains the supported results and performs the affected work or check. |
| An unresolved detail does not affect the human user's objective or required dependencies | The response model reports that detail as unresolved and may omit nonessential work. It does not invent a recovery task or mark an unmet requirement successful. |
| No justified further check is identified, or a necessary prerequisite is unavailable | The response model stops that checking branch and reports the remaining uncertainty. Stopping checks does not satisfy the unresolved criterion. |
| A required decision is one only the human user can make and the human user has not made it | The response model asks the human user for that decision and suspends only dependent work. |

Independent work that the human user's instructions authorize may continue while a branch is unresolved.

- [Evidence workflow](https://github.com/AidALL/ghost-alice/blob/main/coding-convention/verification-before-completion/SKILL.md)
- [Evidence reuse](https://github.com/AidALL/ghost-alice/blob/main/coding-convention/verification-before-completion/references/verify-or-reuse.md)

---

[← Design Principles](Design-Principles) · [Focus and Recovery →](Focus-and-Recovery)
