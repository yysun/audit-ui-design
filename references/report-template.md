# Report template

Adapt supporting sections to the request. The overall verdict with reasons, component verification record, and prioritized fixes are required unless the user explicitly restricts the deliverable. When evidence or fixes are absent, state that explicitly rather than dropping a required section.

```markdown
# UI/UX audit: [artifact or flow]

## Overall verdict: [Meets expectations / Needs revision / Substantial redesign needed / Insufficient evidence]

[State the verdict for the inspected scope and the first decision to make. Apply the rubric; avoid implying release approval or user validation.]

- **Visual judgment:** [start with layout, spacing, and grouping evidence. Follow with hierarchy, then other visual checks that drive the verdict]
- **Task support, if reviewed:** [separate observation tied to the journey]
- **Decisive component results:** [titles of the decisive checks or findings and their checked impact]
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

[Keep this Markdown evidence index with the report. Link each key finding or check directly to the original images using relative paths where possible, and identify the region. Record the verification result and measured change when available. After fixes, link to the PDF comparison. Name the design rule and visible relationship in each caption.]

| View ID / finding | Screen, state, viewport, and region | Baseline | Audit-close evidence | After fix |
|---|---|---|---|---|
| [stable ID] | [task, state, dimensions, and anchor or scroll position] | [original image and version] | [baseline reference or additional image] | [matched original image and version, status, or evidence gap] |

[Use one entry per distinct view. With a read-only audit, omit the after-fix column. Record capture conditions and any differences needed to interpret the evidence. Use precise screen locations if visual evidence is unavailable.]

## Prioritized fixes

[If none are warranted, explicitly state that no material fixes are supported by the inspected evidence, and identify any remaining validation gaps. Otherwise list fixes below in priority order.]

### [Optional F1.] [Blocker|Major|Minor|Polish] · [specific problem in a concise title]

- **Checks:** [titles of affected checks, with IDs when useful. Retain all affected locations]
- **Journey / location:** [task, step, screen, region, component, state]
- **Evidence:** [Interface observation / User observation / Expert hypothesis; specific element, comparison and visible property or behavior; include a screenshot/region, verified measurement, or other inspectable reference]
- **Principle:** [rule in plain language and source name or link when useful. List any code in the identifier key]
- **Impact:** [consequence; distinguish observed effects from hypotheses]
- **Frequency / reach:** [known frequency or affected population and source, otherwise Unknown]
- **Scope / confidence:** [Isolated|Repeated|Systemic] / [High|Medium|Low]
- **Fix:** [affected element/variant and exact direction of change in emphasis, role, contrast, spacing, type or state]
- **Effort:** [rough estimate and basis, or Unknown; include when useful]
- **Verify:** [same viewport/state and observable before/after comparison; user validation if needed]

[Repeat in priority order. Merge repeated symptoms into a systemic finding.]

## Component-by-component verification against the book

Basis: [Playbook catalog and any original material consulted]. Inventory: [scoped screens, distinct components, repeated instances/samples, and unavailable states].

| Check title / optional ID | Screen / component / state / viewport | Named rule | Observed evidence / reference | Result | Finding / disposition |
|---|---|---|---|---|---|
| [specific check title] | [exact location and conditions] | [rule title or description in plain language] | [specific observation, including evidence for a pass] | Pass / Concern / Fail / Not assessable / Not applicable | [F1, retain, lower-priority fix, validation needed, evidence gap, or justified exception] |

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
| Layout, spacing, alignment, and responsive fit | [results or main gaps] | [check titles or defined IDs] |
| Hierarchy and visual balance | [results or main gaps] | [check titles or defined IDs] |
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

## Independent review

[State whether a fresh reviewer completed, partially completed, or could not perform the second pass. Name the evidence and scope they inspected. Summarize material additions, reordered findings, corrected checks, or any remaining disagreements or gaps. If no material discrepancies were found, state the reviewed scope. If unavailable or limited, identify where only the first auditor’s self-check was possible.]

## Validation gaps

[For consequential hypotheses, state the missing evidence and a targeted validation: task, representative users or data source, observation needed, and decision it would inform. Omit when there are no material gaps.]

## Identifier key

[If the report displays finding, check, or rule codes, put this section last. Include one entry for each used code and give its specific meaning in plain language. Omit the section when the report has no codes.]

| Identifier | Meaning |
|---|---|
| [e.g. F1] | [specific finding title] |
| [e.g. C1] | [component and property checked] |
| [e.g. AL01] | [align related elements to a shared edge] |
```

## Reporting rules

- Lead the visual judgment with layout and spacing, then hierarchy. Give each a concrete observation or an evidence limit. Put prioritized fixes before detailed checks and use the impact rubric to order them.
- Name the issue or check in every title. Use identifiers when they help cross-reference findings. Verify that every used code has a meaning in the closing key. Keep source-document page numbers out of the delivered report.
- Include the component verification record for every audit; a broad coverage summary is optional for tightly bounded reviews and never replaces component checks.
- Integrate confirmed second-pass corrections in the relevant findings and verification rows. Keep the independent-review summary brief and specific about coverage. A lack of new findings does not establish exhaustive coverage.
- Use a compact journey statement for a single-screen review; do not invent a complete flow. Keep first-time reviewer walkthroughs distinct from representative-user sessions.
- Include `What is working` only when direct evidence exists.
- Do not add a score unless requested.
- Separate complete verification coverage from expanded priority findings. The usual 5-10 finding limit applies only to expanded fixes; keep passes, remaining failures, concerns, and unavailable checks visible in the component record.
- Apply each relevant rule independently. Give any check ID a stable meaning. Record what supports a pass, use Not assessable for missing evidence, and use Not applicable for an inapplicable rule. Group repeated instances only when their locations are explicit. Give distinct variants and states their own checks. Identify additional UX or accessibility checks separately from Playbook citations.
- Before delivery, reconcile the component inventory, verification rows, fix references, and reasons for the verdict. No failed/concerning check may disappear without a fix or explicit disposition.
- When comparing variants, use one shared context section and evaluate both against the same task; declare the winner only when evidence supports it.
- Use the [visual evidence guide](visual-evidence.md) for matched screenshot pairs, explanatory captions, and the comparison artifact.
- When rechecking a fix, report each prior finding as `Resolved`, `Partially resolved`, `Unresolved`, or `Regressed`, with fresh evidence from affected journeys. State separately whether the interface correction and the claimed user outcome were verified. If a prior report is unavailable, identify the visible baseline issue directly from the supplied evidence and record the limits of live verification.
