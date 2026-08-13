# Evaluation rubric

Use this rubric to make prioritization consistent without pretending design judgment is mathematically precise.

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

## Scope

- **Isolated:** one component or state.
- **Repeated:** the same pattern appears in several places.
- **Systemic:** a shared rule, token, component, or information model causes the issue.

Use scope to select the fix. Do not duplicate a systemic problem as many isolated findings.

## Impact tests

A material finding should affect at least one dimension:

1. **Task completion:** Can the user identify and finish the primary job?
2. **Comprehension:** Can the user understand content, controls, state, and consequence?
3. **Error and recovery:** Does the design prevent mistakes and help users recover?
4. **Efficiency:** Does it reduce unnecessary decisions, movement, memory, typing, or waiting?
5. **Perceptual access:** Can users perceive and read the essential interface under expected conditions?
6. **Consistency and trust:** Does the system behave predictably and feel intentionally constructed?

If a claimed issue affects none of these and violates no explicit design-system constraint, classify it as optional taste or omit it.

## Priority order

Rank findings using judgment in this order:

1. severity and risk to the primary task;
2. confidence in the evidence;
3. systemic or repeated scope;
4. frequency and number of affected users, when known;
5. dependency order and implementation effort.

Effort changes sequencing among similarly important fixes. It does not downgrade user harm.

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
