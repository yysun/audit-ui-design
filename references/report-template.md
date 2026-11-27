# Report template

Adapt supporting sections to the request. The overall verdict with reasons, component verification record, and prioritized fixes are required unless the user explicitly restricts the deliverable. When evidence or fixes are absent, state that explicitly rather than dropping a required section.

```markdown
# UI/UX audit: [artifact or flow]

## Overall verdict: [Meets expectations / Needs revision / Substantial redesign needed / Insufficient evidence]

[State the verdict for the inspected scope and the first decision to make. Apply the rubric; avoid implying release approval or user validation.]

- **Visual judgment:** [start with layout, spacing, and grouping evidence. Follow with hierarchy, then other visual checks that drive the verdict]
- **Task support, if reviewed:** [separate observation tied to the journey]
- **Decisive component results:** [check/finding IDs that determine the verdict; explain systemic versus localized impact]
- **Limits:** [what the verdict covers and material evidence gaps]

## Audit context

- Artifact and states: [what was inspected]
- Primary user and task: [known or inferred]
- Business goal / success criterion: [desired outcome and observable completion]
- Design stage and constraints: [concept, prototype, or live; relevant constraints]
- Viewport/platform: [observed]
- Scope: [screens, flow, component, or sample]
- Evidence limits: [missing states or `None material`]

## Screen evidence

[Annotated screens when supported, or exact screenshot links and region references. For each screenshot or comparison group, name the rule and state the visible relationship or behavior to compare. Use meaningful rule or behavior text for evidence links. Retain precise locations in findings when no visual artifact is available.]

## Prioritized fixes

[If none are warranted, explicitly state that no material fixes are supported by the inspected evidence, and identify any remaining validation gaps. Otherwise list fixes below in priority order.]

### F1. [Blocker|Major|Minor|Polish] - [judgment as a concise title]

- **Checks:** [affected check IDs; retain all affected locations in the verification record]
- **Journey / location:** [task, step, screen, region, component, state]
- **Evidence:** [Interface observation / User observation / Expert hypothesis; specific element, comparison and visible property or behavior; include a screenshot/region, verified measurement, or other inspectable reference]
- **Principle:** [rule in plain language, followed by the Playbook ID and narrow printed page range or other named source]
- **Impact:** [consequence; distinguish observed effects from hypotheses]
- **Frequency / reach:** [known frequency or affected population and source, otherwise Unknown]
- **Scope / confidence:** [Isolated|Repeated|Systemic] / [High|Medium|Low]
- **Fix:** [affected element/variant and exact direction of change in emphasis, role, contrast, spacing, type or state]
- **Effort:** [rough estimate and basis, or Unknown; include when useful]
- **Verify:** [same viewport/state and observable before/after comparison; user validation if needed]

[Repeat in priority order. Merge repeated symptoms into a systemic finding.]

## Component-by-component verification against the book

Basis: [Playbook catalog, plus any original printed pages/figures actually inspected]. Inventory: [scoped screens, distinct components, repeated instances/samples, and unavailable states].

| Check ID | Screen / component / state / viewport | Rule and citation | Observed evidence / reference | Result | Finding / disposition |
|---|---|---|---|---|---|
| C1 | [exact location and conditions] | [plain-language rule, catalog ID and printed pages] | [specific observation, including evidence for a pass] | Pass / Concern / Fail / Not assessable / Not applicable | [F1, retain, lower-priority fix, validation needed, evidence gap, or justified exception] |

[Repeat for every inventoried component and applicable principle, including screen-level composition checks. Keep individual applicable rules visible. Briefly account for catalog sections and patterns excluded from this scope. Identify uninspected instances when sampling repeated components; separate differing variants and states. Explain all unavailable or non-applicable checks.]

## What is working

- [Evidence-backed strength and its user benefit]

## Recommended sequence

1. [First change and why it unlocks or protects the task]
2. [Next change or shared-system fix]
3. [Later refinement]

## Critical journeys

| Journey | Start | Successful completion | Observed outcome / evidence |
|---|---|---|---|
| [realistic task] | [entry state] | [observable criterion] | [Completed / Friction / Blocked / Not assessable; actual path and evidence reference] |

[On a static screen, replace this table with one sentence about the intended task.]

## Coverage

Record inspected states and conditions for each journey, including unavailable evidence. Adapt rows to scope; do not make every state mandatory.

| Area | Result | Note |
|---|---|---|
| Layout, spacing, alignment, and responsive fit | [results or main gaps] | [check IDs] |
| Hierarchy and visual balance | [results or main gaps] | [check IDs] |
| Typography and readability | ... | ... |
| Color roles and contrast | ... | ... |
| Component treatment, elevation, and states | ... | ... |
| Interaction, feedback, and recovery | ... | ... |
| Cross-screen consistency | ... | ... |
| Empty, loading, success, disabled, and permission states | ... | ... |
| Invalid input, missing data, interruption, and destructive-action recovery | ... | ... |
| Keyboard operation and focus visibility | ... | ... |
| Smaller viewports, enlarged text, and longer content | ... | ... |
| AI capabilities, output inspection, and user control, if applicable | ... | ... |

## Validation gaps

[For consequential hypotheses, state the missing evidence and a targeted validation: task, representative users or data source, observation needed, and decision it would inform. Omit when there are no material gaps.]
```

## Reporting rules

- Lead the visual judgment with layout and spacing, then hierarchy. Give each a concrete observation or an evidence limit. Put prioritized fixes before detailed checks and use the impact rubric to order them.
- Use numbered findings so the user can reference them during remediation.
- Include the component verification record for every audit; a broad coverage summary is optional for tightly bounded reviews and never replaces component checks.
- Use a compact journey statement for a single-screen review; do not invent a complete flow. Keep first-time reviewer walkthroughs distinct from representative-user sessions.
- Include `What is working` only when direct evidence exists.
- Do not add a score unless requested.
- Separate complete verification coverage from expanded priority findings. The usual 5-10 finding limit applies only to expanded fixes; keep passes, remaining failures, concerns, and unavailable checks visible in the component record.
- Apply all relevant book principles to each component. Avoid a cross-product of irrelevant principles, and label additional UX/accessibility checks separately rather than fabricating book citations.
- Before delivery, reconcile the component inventory, verification rows, fix references, and reasons for the verdict. No failed/concerning check may disappear without a fix or explicit disposition.
- When comparing variants, use one shared context section and evaluate both against the same task; declare the winner only when evidence supports it.
- When rechecking a fix, report each prior finding as `Resolved`, `Partially resolved`, `Unresolved`, or `Regressed`, with fresh evidence from affected journeys. State separately whether the interface correction and the claimed user outcome were verified.
