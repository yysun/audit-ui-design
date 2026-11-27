---
name: audit-ui-design
metadata:
  version: "1.3.1"
description: Audit visual UI design on screenshots, Figma exports, prototypes, live interfaces, and local frontends against the UI/UX Playbook. Review layout, spacing, and grouping first, then visual hierarchy, then typography, color, and component states. Rank fixes by user impact. Use an operational audit for workflow effort alone.
---

# Audit UI Design

Use the UI/UX Playbook as the primary audit standard. Start from the rendered interface. Determine what stands out, what belongs together, and what each visual style means. Use the primary user task to judge whether those choices work. Finding that a user can finish a flow does not establish that its visual design works.

## Load the references

- Read [references/visual-inspection.md](references/visual-inspection.md) for the visual pass, including how to compare elements, substantiate observations, and specify fixes.
- Read the full [Playbook check catalog](references/ui-design-rules.md) before every audit and use its rule IDs to cover all applicable details. Locate the user-supplied original in the attachments or project workspace. When available, read the original pages for the applicable checks and inspect their figures where the visual example matters. Use the catalog alone if the PDF is unavailable and say so.
- Read [references/evaluation-rubric.md](references/evaluation-rubric.md) before assigning severity, confidence, or any score.
- Use [references/report-template.md](references/report-template.md) to structure the result. Adapt supporting sections, but always include the three required outputs below unless the user explicitly limits the deliverable.

## Required outputs

1. **Overall verdict with reasons:** choose a verdict from the rubric and name the decisive visual findings and their consequences. Include task support when reviewed. Tie reasons to evidence and state the inspected scope and material limits.
2. **Component-by-component book verification:** show what was checked, which playbook principles and pages apply, the evidence, and each result, including passes and unavailable checks. A journey summary or broad coverage table cannot replace this record.
3. **Prioritized fixes:** link actionable fixes to failed or concerning checks, with severity, consequence, and verification. If no fixes are justified, explicitly say so; do not manufacture issues.

## Set the audit depth

Adapt depth instead of asking the user to choose a named mode.

- Default to verifying the complete artifact in scope. Keep expanded priority findings to the highest-value issues, usually 5-10; this limit does not remove component checks or hide other failures from the verification record.
- Treat requests such as "full," "comprehensive," "every screen," or "design-system review" as systematic audits. Include coverage, strengths, cross-screen patterns, and every material issue without padding the report with trivial observations.
- Follow explicit limits such as "top three issues" or "only review typography."
- When the artifact is too large for the requested depth, state the sampled screens and the evidence gap.

## Audit workflow

### 1. Establish context and capture the interface

Identify the primary user, the purpose of the screen, and the content or action that should lead. Note the design stage, viewport, state, and relevant design-system or brand constraints. State reasonable assumptions; ask only when missing context materially changes the judgment.

Inspect the actual screenshot, rendered design, or live UI before judging it. Capture the first visible viewport of each scoped screen and inspect relevant component states at their actual size. Review responsive behavior when in scope. Source code and DOM can confirm rendered details but cannot replace visual inspection.

### 2. Inspect the visual design before walking flows

Use the [visual inspection guide](references/visual-inspection.md). For each scoped screen, start with the whole layout at its actual viewport and inspect in this order unless the user requests a narrower focus:

1. **Layout, spacing, and grouping.** Check alignment, shared edges, padding, and the gaps between related elements and between groups. Confirm that labels, actions, and feedback stay with their content as space changes. Record a specific screen-level result for layout and spacing, including the material evidence gap when the available view cannot establish the result.
2. **Visual hierarchy and balance.** Verify the intended reading and action order. Compare the focal point, primary and secondary actions, current state, and supporting information using placement, size, weight, and contrast.
3. **Other applicable Playbook rules.** Check typography and readability, color roles and non-color cues, and component styling, consistency, and states.

This order sets the emphasis of inspection and visual reporting. Keep every applicable component check. Use the [rubric](references/evaluation-rubric.md#priority-order) to rank fixes by user impact.

Record concrete visual observations or evidence gaps for applicable dimensions. Use measured values or verified design tokens when obtainable and useful; otherwise describe visible relationships. Do not infer user gaze from visual prominence. Do not invent pixel values, source tokens, contrast ratios, or brand rules.

### 3. Verify each component against the book

Inventory visible regions and distinct components on each scoped screen, such as navigation, headings, toolbars, buttons, fields, tables, cards, dialogs, and state messages. Include screen-level composition checks: individually sound controls can still compete when combined.

- Apply all relevant principles from the rules reference. Use a row per component and applicable Playbook rule with a stable check ID, exact location/state/viewport, rule ID and printed page, evidence, and rubric result. If one defect implicates several rules, keep their check results distinct and link them to the same finding. A section name or an adjective alone is not evidence for a pass or failure.
- Preserve passes, justified exceptions, and evidence gaps. Account for all catalog sections in scope; briefly group rules excluded for the same reason (for example, no dark theme supplied or no overlapping imagery). Use `Not assessable` when a relevant rule lacks evidence and `Not applicable` when its design pattern does not occur. Group repeated instances only when the inspected locations and sample are explicit. Separate variants that differ in visual treatment or outcome.
- Document visual issues that affect reading, emphasis, grouping, or consistency even if nobody has demonstrated a task failure. Use the rubric to distinguish material defects, optional polish, and matters of taste.

### 4. Walk journeys where they answer a design question

For a static screen, state the user task in one sentence and judge the visible design. Mark material behavior that cannot be assessed. For a live or multi-screen review, walk the tasks needed to confirm the findings or meet the requested scope. A full flow review may warrant several paths, including recovery.

Define the intended outcome and an observable completion criterion before walking a flow. Record actual friction, feedback, and completion. Match variants to the same task and constraints. A reviewer walkthrough is expert evidence; distinguish it from observed user behavior. If the user asks for visual critique, prioritize inspecting relevant views and states over tracing end-to-end paths.

### 5. Inspect relevant states and conditions

Review applicable loading, empty, error, success, disabled, focused, and permission states. Check whether each state looks different enough, retains context, and explains what changed or what to do next. Where the artifact permits and scope warrants, check keyboard focus, smaller viewports, enlarged text, and longer content. A screenshot cannot establish keyboard behavior or accessibility conformance.

Inspect consequences and recovery for relevant destructive or AI-assisted actions without executing irreversible actions just to observe them. Mark unavailable states explicitly; do not assume hidden behavior or require every state for every artifact.

### 6. Validate important assumptions

- Separate directly observed interface behavior, observed user behavior, and expert hypotheses. A visible defect may be certain while its effect on abandonment remains a hypothesis.
- When representative-user sessions or recordings are available within scope, examine task attempts with minimal coaching. Record completion, hesitation, errors, and recovery without presenting reviewer behavior as user behavior.
- For a live product, use available analytics and support evidence to check prevalence and consequences. State the source, population, and period; do not infer causation from correlation.
- When validation is unavailable, finish the expert review, label uncertain impacts, and propose targeted validation for the highest-risk assumptions. Do not invent users, research results, or usage frequency.

### 7. Build findings and prioritize

Every finding must connect:

`location and element -> visual comparison or behavior -> principle -> consequence -> priority -> specific change -> verification`

For each finding:

- name the exact screen, region, component, or state;
- for a visual finding, identify the relevant element and comparison (another element, state, background, or verified reference), the properties that differ or clash, and why that relationship matters;
- state the applicable rule in plain language and cite its ID and printed page range when it comes from the Playbook. For product conventions or other standards, name their source;
- explain the effect on task completion, comprehension, error risk, efficiency, access, or trust;
- propose the smallest fix that addresses the cause. Name which element or shared style changes and how its relative emphasis, role, grouping, or legibility should change;
- distinguish observed consequences from hypotheses, and state what should visibly change at the same viewport and state or how the fix should affect the scoped task.

Merge repeated symptoms into one systemic finding, referencing every affected check ID. Preserve the component verification rows; grouping fixes must not erase coverage. Do not manufacture a finding for every passed check.

- Use `Blocker`, `Major`, `Minor`, or `Polish` from the rubric.
- Add `High`, `Medium`, or `Low` confidence when evidence is incomplete or interpretation is material.
- Rank by task impact and risk, known frequency or reach, and strength of evidence. Mark unknown frequency explicitly rather than substituting screen repetition for affected-user counts.
- Estimate implementation effort separately when useful; leave it unknown if implementation context is missing. A cheap cosmetic change does not outrank a difficult task failure.
- Identify systemic causes when one token, component, or layout rule creates several defects.
- Do not assign a numeric score unless the user requests one. If requested, show dimension ratings and unknowns; do not hide them in an arbitrary composite.

### 8. Report and, when requested, recheck

- Lead with an explicit overall verdict from the rubric and evidence-backed reasons. Name the visual evidence that drives the verdict. Summarize workflow results separately when reviewed; an operational finding can outrank a visual issue without displacing the visual assessment.
- Include the component verification table and prioritized fixes even in a short review. Scale the rows to the scoped artifact; follow explicit user requests to restrict the output.
- Include strengths only when direct evidence supports them.
- Include annotated screens when supported, or link to the exact screen and identify the affected region. Put the prioritized fixes before the detailed verification table in the main report.
- Give each screenshot, comparison, or screenshot group a self-contained title or caption that names the rule and what to compare. Use the same convention in PDFs, appendices, and evidence indexes. Use rule IDs and source pages for citations, and label internal links with the rule or checked behavior. For example, “Proximity (PX01): Keep the label closer to its own field than to the next field.”
- Separate rule violations from optional stylistic improvements.
- If the user asks for implementation, audit first, change the interface, capture affected states again, and retest the affected journeys against their completion criteria. Distinguish a verified interface correction from a user outcome that still needs validation.
- If the user asks only for evaluation, do not modify the design or code.

Before delivery, confirm that the visual verdict is supported by named elements and observable relationships, every Playbook section has been considered within scope, every inventoried component has recorded checks or an explicit evidence gap, every applicable book check has a result and evidence, and every failed/concerning check links to a prioritized fix or an explicit disposition (such as lower priority or validation needed). Confirm the three required outputs are present. This completion check applies even when no material issues are found.

## Guardrails

- Do not claim the playbook covers complete UX research, information architecture, localization, inclusive design, or accessibility conformance.
- Flag obvious readability and accessibility risks, but recommend a dedicated standards-based audit for compliance claims.
- Do not enforce heuristics mechanically when platform conventions, localization, user needs, or product constraints justify a different solution.
- Do not call a design "confusing," "clean," "intuitive," or "modern" without visible evidence and a consequence.
- Do not prescribe exact pixels or colors unless the artifact, design system, or applicable standard supports them.
- Do not reward visual novelty when it increases task cost or hides meaning.
