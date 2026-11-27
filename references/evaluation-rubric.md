# Evaluation rubric

Use this rubric to make prioritization consistent without pretending design judgment is mathematically precise.

## Overall verdict, required

Choose one verdict for the inspected scope and support it with reasons:

| Verdict | Decision criteria |
|---|---|
| Meets expectations | Available evidence supports clear visual priorities and a coherent visual system within the scoped task; no observed Blocker or Major issues remain. Minor or Polish fixes may remain. |
| Needs revision | Concrete defects require correction, but evidence supports retaining the overall structure. Explain what works, what must change, and which task or component checks drive the decision. |
| Substantial redesign needed | Evidence shows fundamental structure or repeated system rules undermining critical journeys or visual comprehension; isolated component fixes would leave the underlying failure in place. Name that failure and its reach. |
| Insufficient evidence | Missing primary screens, states, or context prevents a defensible verdict for the requested scope. State what can still be concluded from observed defects and the minimum evidence needed to decide. |

Explain visual coherence (hierarchy, color roles, layout, readability, consistency) through specific Playbook checks and findings. Include identifiers when useful for traceability. Reference journey evidence when available and relevant. An observable visual defect can merit revision without a demonstrated task failure. State the platform, states, and evidence limits; a verdict on inspected designs is not production approval or proof of user outcomes.

Use `Insufficient evidence` when gaps prevent the requested decision, not merely because some states were unavailable. A screenshot can support a verdict on visual design even when behavior cannot be assessed. Conversely, do not declare `Meets expectations` when a critical gap could reverse that verdict. Verdicts reflect the nature and reach of problems, not a count or average: many passes cannot cancel a critical failure, and one isolated severe defect does not automatically require redesign.

## Component verification results

Apply these results separately to each component/principle check. Result is distinct from finding severity.

- **Pass:** observed evidence supports the applicable principle for the named state and viewport. Describe why; absence of a noticed problem alone is not evidence. A justified contextual exception may pass when its task benefit and tradeoff are explicit.
- **Concern:** evidence suggests a problem, but missing context, behavior, or measurement prevents a definite failure judgment. State the uncertainty and how to resolve it.
- **Fail:** direct evidence shows an applicable principle is not met, with a concrete task or design consequence. Link the issue or proposed fix.
- **Not assessable:** the principle applies, but necessary evidence is unavailable. Name the gap; never count this as a pass.
- **Not applicable:** the principle does not apply to this component/state; give the reason. Do not use this for missing evidence or expand a meaningless component-by-principle cross-product.

For every distinct component, cover all applicable principles from the rules reference and preserve their individual results. One generic `Pass` for an entire toolbar or form cannot stand in for its hierarchy, spacing, labeling, readability, and interaction checks. Summarize irrelevant principles where useful rather than adding repetitive rows.

## Finding severity

### Blocker

Use when the interface prevents a critical task, creates a serious safety or irreversible-action risk, hides required information, or makes the intended path effectively unavailable.

Evidence should show a direct task failure or unavoidable high-risk outcome. Do not use `Blocker` merely because a screen looks poor.

### Major

Use when the issue is likely to cause substantial misunderstanding, errors, abandonment, inaccessible key content, or repeated friction in a primary task. Also use for a systemic component or token defect that degrades several important screens.

### Minor

Use when the issue creates localized hesitation, inefficiency, scanning difficulty, or inconsistency but does not prevent the task or materially change its outcome.

### Polish

Use for a credible improvement to coherence, craft, or perceived quality with little task impact. Make clear when the recommendation is optional or stylistic.

## Confidence

- **High:** direct visual or interactive evidence supports the finding; little missing context could reverse it.
- **Medium:** evidence is visible, but product intent, behavior, or a missing state could change severity or the best fix.
- **Low:** the concern is plausible but depends on behavior, user context, responsive state, or a constraint not present in the artifact.

Omit confidence only when every reported finding is High. Never state an unobserved behavior as fact.

## Evidence and consequence

Identify evidence as **Interface observation**, **User observation**, or **Expert hypothesis**, combining labels when needed. Name the screen/state or source so the finding is inspectable. Analytics and support evidence should include the relevant population and period when available.

Keep confidence in a defect separate from confidence in its consequence. For example, a reviewer can confirm that delivery cost appears late without establishing that users abandon checkout because of it. Label that impact as a hypothesis until supported by user or product evidence.

## Scope

- **Isolated:** one component or state.
- **Repeated:** the same pattern appears in several places.
- **Systemic:** a shared rule, token, component, or information model causes the issue.

Use scope to select the fix. Do not duplicate a systemic problem as many isolated findings.

## Impact tests

A material finding should affect at least one dimension. Concrete breaks in visual hierarchy, grouping, or stylistic consistency can qualify on the visual evidence; do not require a failed journey:

1. **Task completion:** Can the user identify and finish the primary job?
2. **Comprehension:** Can the user understand content, controls, state, and consequence?
3. **Error and recovery:** Does the design prevent mistakes and help users recover?
4. **Efficiency:** Does it reduce unnecessary decisions, movement, memory, typing, or waiting?
5. **Perceptual access:** Can users perceive and read the essential interface under expected conditions?
6. **Visual coherence, consistency, and trust:** Does the system behave predictably and feel intentionally constructed?

If a claimed issue affects none of these and violates no explicit design-system constraint, classify it as optional taste or omit it.

## Priority order

Rank findings using judgment in this order:

1. severity and risk to the primary task;
2. frequency and number of affected users, when known;
3. confidence in the evidence and claimed consequence;
4. systemic or repeated scope.

Unknown frequency is an evidence gap, not zero impact. Repeated screens establish design scope, not usage frequency. A plausible severe issue with weak evidence may warrant validation before implementation.

When severity, reach, confidence, and scope are comparable, prioritize layout, spacing, and grouping first, then visual hierarchy, then other visual refinements. A task blocker, accessibility barrier, or misleading status can rank ahead of layout refinements when its user impact is greater.

Record implementation effort separately as a rough estimate with its basis, or `Unknown`. Use dependencies and effort to sequence similarly important fixes; they do not downgrade user harm.

## Strengths

Report a strength only when the artifact provides direct evidence that a principle is working. Name the user benefit. Avoid praise such as "clean" or "modern" without explaining what the design makes clearer, faster, safer, or more coherent.

## Scoring, only when requested

Do not calculate a default overall score. If the user requests scoring, rate each assessable dimension from 0-4:

- **0 - Failing:** critical task or comprehension failure.
- **1 - Weak:** serious, repeated problems dominate the experience.
- **2 - Mixed:** task is possible, but material issues create friction or inconsistency.
- **3 - Solid:** clear and usable with limited, non-critical issues.
- **4 - Excellent:** unusually clear, efficient, coherent, and resilient in the evidence reviewed.

Use these dimensions:

- task clarity and hierarchy;
- layout, spacing, and responsive fit;
- readability and visual language;
- interaction efficiency, feedback, and recovery;
- consistency across the assessed scope.

Mark unobservable dimensions `Not assessable`. Do not create a composite score unless the user supplies or accepts explicit weights; an unweighted average implies false precision.
