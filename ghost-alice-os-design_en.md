# Ghost-ALICE Architecture

Language: English | [한국어](ghost-alice-os-design_ko)

The user supplies the objective, constraints and permission. The model responding in the current conversation selects work and judges meaning. Core and Ghost-ALICE Autopilot are instruction and code packages. The native host executes requested tools and registered hooks and returns results to the relevant conversation.

| Handoff | Input and actor's action | Return and next condition |
| --- | --- | --- |
| Model → host → Core | The model supplies the current session/input and authorized work selection. Core validates the route bindings. | The stored route or a named error returns to the model. The host runs only permitted tools and returns actual observations. |
| Model → host → Core → model | The model identifies the complete draft, claims under review and original sources. Core returns exact review inputs and references. | The model judges each claim against its original sources, then makes a separate whole-response judgment using those judgments, the complete draft and the user's objective and constraints. |
| Model → host → Core → model | The model submits both judgments. Core validates their bindings and stores them together. | Only supported reviews return an answer for submission. An unsupported judgment or missing prerequisite returns a decision input for affected correction or unresolved reporting. |
| Host → independent Stop hooks → host | The Core guard and Ghost-ALICE Autopilot adapter each obtain Core's authenticated assessment for the same input and answer. | The guard returns allow/rejection. Ghost-ALICE Autopilot publishes completion proof only when Core selects it, applies or reuses eligible authenticated publications, and may return a ready task from an admitted plan. |

If further work is needed, the model defines tasks, dependencies, allowed surfaces and criterion references within actual user approval, then registers that plan with Ghost-ALICE Autopilot through the host. Plan admission may precede the current answer review; available reviewed results inform the plan without being an admission prerequisite. Stop selection requires an admitted plan. Only if the host delivers the request to the conversation identified by the native hook session does the next responding model receive it and choose permitted tools. An explanation creates no new completion proof; eligible prior proof and an admitted plan may still support continuation. Recording, dispatch, host delivery and business execution are separate results.

A supported answer can accurately describe unfinished work; partial evidence does not establish whole-task completion. A mismatch's location does not prove its cause, and the model selects investigation or correction only as needed for the objective and required dependencies. A recording error does not justify replaying unchanged business work.

The [source architecture](https://github.com/AidALL/ghost-alice/blob/main/architecture.md) owns the runtime diagram, exact interfaces and implementation references. The [owning review procedure](https://github.com/AidALL/ghost-alice/blob/main/coding-convention/verification-before-completion/references/autopilot-publication.md) defines calls, evidence reuse, recording recovery and delivery. [Design principles](design-philosophy-floor-not-ceiling), [verification and evidence](operating-model-closed-loop-reasoning), and [focus and recovery](operating-model-fallback-and-escalation) explain the model's reasoning.
