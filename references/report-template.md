# Report template

Adapt this structure to the request. Keep the report answer-first and omit empty sections.

```markdown
# UI design audit: [artifact or flow]

## Overall judgment

[State whether the design supports the primary task, the most consequential strength or failure, and the first decision to make. Keep this to 2-4 sentences.]

## Audit context

- Artifact and states: [what was inspected]
- Primary user and task: [known or inferred]
- Viewport/platform: [observed]
- Scope: [screens, flow, component, or sample]
- Evidence limits: [missing states or `None material`]

## Priority findings

### 1. [Blocker|Major|Minor|Polish] - [judgment as a concise title]

- **Location:** [screen, region, component, state]
- **Evidence:** [specific visible or observed fact]
- **Principle:** [rule and playbook page range]
- **Impact:** [task, comprehension, error, efficiency, access, or trust consequence]
- **Scope / confidence:** [Isolated|Repeated|Systemic] / [High|Medium|Low]
- **Fix:** [smallest concrete change that addresses the cause]
- **Verify:** [observable condition that proves the fix worked]

[Repeat in priority order. Merge repeated symptoms into a systemic finding.]

## What is working

- [Evidence-backed strength and its user benefit]

## Recommended sequence

1. [First change and why it unlocks or protects the task]
2. [Next change or shared-system fix]
3. [Later refinement]

## Coverage

| Area | Result | Note |
|---|---|---|
| Task clarity and hierarchy | Pass / Concern / Not observed / Not assessable | [short evidence] |
| Layout, spacing, and responsive fit | ... | ... |
| Readability and visual language | ... | ... |
| Interaction, feedback, and recovery | ... | ... |
| Cross-screen consistency | ... | ... |
```

## Reporting rules

- Put the decision and highest-risk issue before background explanation.
- Use numbered findings so the user can reference them during remediation.
- Include coverage for comprehensive or multi-screen audits; omit it for tightly bounded reviews when it adds no value.
- Include `What is working` only when direct evidence exists.
- Do not add a score unless requested.
- Do not turn every playbook principle into a checklist row. Report material consequences and mark unavailable evidence honestly.
- When comparing variants, use one shared context section and evaluate both against the same task; declare the winner only when evidence supports it.
- When rechecking a fix, report each prior finding as `Resolved`, `Partially resolved`, `Unresolved`, or `Regressed`, with fresh evidence.
