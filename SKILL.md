---
name: audit-ui-design
metadata:
  version: "1.1.0"
description: Review UI/UX through critical user journeys and component-by-component checks against the UI/UX Playbook. Use for screenshots, Figma exports, prototypes, live interfaces, and local frontends. Deliver an overall verdict with reasons, book-referenced component verification, and prioritized fixes. Distinguish expert hypotheses from validated user problems; do not claim complete user research or accessibility conformance.
---

# Audit UI Design

Start with what users need to accomplish and what success looks like. Evaluate how the interface supports that journey, including structure, interaction, visual clarity, and recovery. Produce evidence-backed decisions, not generic design advice or taste presented as fact.

## Load the references

- Read [references/ui-design-rules.md](references/ui-design-rules.md) fully before every audit, then select the principles applicable to each component. It distills the book; do not claim to have inspected original book pages unless you did.
- Read [references/evaluation-rubric.md](references/evaluation-rubric.md) before assigning severity, confidence, or any score.
- Use [references/report-template.md](references/report-template.md) to structure the result. Adapt supporting sections, but always include the three required outputs below unless the user explicitly limits the deliverable.

## Required outputs

1. **Overall verdict with reasons:** choose a verdict from the rubric and explain task support, visual coherence, and the most consequential component results. Tie reasons to evidence and state the inspected scope and material limits.
2. **Component-by-component book verification:** show what was checked, which playbook principles and pages apply, the evidence, and each result, including passes and unavailable checks. A journey summary or broad coverage table cannot replace this record.
3. **Prioritized fixes:** link actionable fixes to failed or concerning checks, with severity, consequence, and verification. If no fixes are justified, explicitly say so; do not manufacture issues.

## Set the audit depth

Adapt depth instead of asking the user to choose a named mode.

- Default to verifying the complete artifact in scope. Keep expanded priority findings to the highest-value issues, usually 5-10; this limit does not remove component checks or hide other failures from the verification record.
- Treat requests such as "full," "comprehensive," "every screen," or "design-system review" as systematic audits. Include coverage, strengths, cross-screen patterns, and every material issue without padding the report with trivial observations.
- Follow explicit limits such as "top three issues" or "only review typography."
- When the artifact is too large for the requested depth, state the sampled screens and the evidence gap.

## Audit workflow

### 1. Establish context and success

Identify or reasonably infer:

- the primary users, their main tasks, experience level, and constraints;
- the business goal and the user outcome that would demonstrate success;
- the design stage: concept, prototype, or live product;
- the platform, device, viewport, and relevant state;
- known product, brand, or design-system constraints.

Ask a question only when missing context would materially change the judgment. Otherwise state the assumption and proceed.

### 2. Choose critical journeys

- For a product or multi-screen review, select three to five realistic tasks based on user importance, business consequence, and risk. Follow explicit scope; use fewer when only one flow or screen is supplied.
- Define each journey's starting condition, intended outcome, and observable completion criterion before judging the design.
- Include a consequential decision or recovery task where relevant, not only the happy path.
- For a static screen, identify its role in the journey and which preceding or subsequent steps are unavailable. Do not invent missing screens.

### 3. Acquire evidence and walk each journey

- Inspect the actual screenshot, design, rendered page, or running interface before judging it.
- For a live URL or local frontend, capture the relevant viewport and states. Inspect responsive behavior when it is in scope.
- Walk each available journey as a first-time user, using only information the interface reveals. Record the actual path, friction, feedback, and whether the completion criterion was met.
- At each step ask: Where am I? What can I do next? Do I have enough information to decide? Did the action work? Can I go back, correct it, or recover?
- A reviewer walkthrough is expert evidence, not a session with a representative user.
- For variants, compare them against the same user task and constraints.
- Do not infer hidden behavior from a static image. Mark it `Not assessable` or lower confidence.
- Treat source code as supporting evidence, not a substitute for inspecting the rendered UI.

### 4. Review structure, interaction, and visual clarity

Inventory the distinct visible regions and components on each scoped screen: for example, app shell, navigation, headings, toolbars, filters, buttons, inputs, tables, cards, dialogs, and state messages. Include a screen-level row for hierarchy, layout, and balance; a collection of individually acceptable controls does not establish a coherent screen.

For each component and relevant state:

- Select all applicable principles from the complete rules reference, not only principles that explain an already-noticed defect.
- Record a row per component/principle check with a stable check ID, exact location/state/viewport, principle and playbook page range, observed evidence, and `Pass`, `Concern`, `Fail`, `Not assessable`, or `Not applicable` using the rubric.
- Keep satisfactory checks visible. Explain uncertainty or non-applicability; missing evidence is never a pass. Identify justified exceptions to a book recommendation and explain why they serve the task.
- Group genuinely identical repeated instances only when you name their locations and inspected sample. Record meaningful variants and differing results separately; do not imply uninspected instances were verified.

Use these passes to guide the checks and explain where a journey succeeds or breaks down:

1. **Task comprehension:** navigation, information hierarchy, terminology, primary action, content order, and misleading cues.
2. **Spatial system:** proximity, alignment, whitespace, layout, balance, consistency, and responsive fit.
3. **Visual language:** contrast, color, typography, icons, imagery, depth, texture, and state differentiation.
4. **Interaction cost:** controls, defaults, unnecessary decisions or steps, repeated work, hidden options, recall between screens, target placement, input effort, feedback, recovery, and mobile reach.
5. **System behavior:** repeated components, cross-screen consistency, empty/error/success states, and design-system causes.

Evaluate principles in context. A deliberate exception is acceptable when it improves the task and preserves readability, predictability, and access.

Where the artifact permits, check keyboard operation, focus visibility, smaller viewports, enlarged text, and longer content. Record conditions tested and gaps; a screenshot cannot establish keyboard behavior or accessibility conformance.

### 5. Inspect less visible states

For the selected journeys, inspect relevant empty, loading, error, success, disabled, and permission states. Check invalid input, missing data, interrupted tasks, and recovery. Review destructive actions for clear consequences, safe exit, and undo or recovery where appropriate; do not execute irreversible actions merely to inspect them.

For AI products, also check whether users understand capabilities and limitations, can inspect consequential outputs, and can correct, interrupt, or undo actions where relevant.

Mark states as inspected, unavailable, or outside scope. Do not treat unavailable evidence as a pass or require every state for every artifact.

### 6. Validate important assumptions

- Separate directly observed interface behavior, observed user behavior, and expert hypotheses. A visible defect may be certain while its effect on abandonment remains a hypothesis.
- When representative-user sessions or recordings are available within scope, examine task attempts with minimal coaching. Record completion, hesitation, errors, and recovery without presenting reviewer behavior as user behavior.
- For a live product, use available analytics and support evidence to check prevalence and consequences. State the source, population, and period; do not infer causation from correlation.
- When validation is unavailable, finish the expert review, label uncertain impacts, and propose targeted validation for the highest-risk assumptions. Do not invent users, research results, or usage frequency.

### 7. Build findings and prioritize

Every finding must connect:

`journey and location -> observed evidence -> principle -> user or business consequence -> priority -> concrete fix -> verification`

For each finding:

- name the exact screen, region, component, or state;
- describe what is visible without exaggeration;
- cite the relevant playbook page range when the finding uses a rule from the rules reference; otherwise name the applicable heuristic, product constraint, or research evidence without attributing it to the playbook;
- explain the effect on task completion, comprehension, error risk, efficiency, access, or trust;
- propose the smallest fix that addresses the cause, not merely the symptom;
- distinguish observed consequences from hypotheses, and state how to verify the fix against the journey's success criterion.

Merge repeated symptoms into one systemic finding, referencing every affected check ID. Preserve the component verification rows; grouping fixes must not erase coverage. Do not manufacture a finding for every passed check.

- Use `Blocker`, `Major`, `Minor`, or `Polish` from the rubric.
- Add `High`, `Medium`, or `Low` confidence when evidence is incomplete or interpretation is material.
- Rank by task impact and risk, known frequency or reach, and strength of evidence. Mark unknown frequency explicitly rather than substituting screen repetition for affected-user counts.
- Estimate implementation effort separately when useful; leave it unknown if implementation context is missing. A cheap cosmetic change does not outrank a difficult task failure.
- Identify systemic causes when one token, component, or layout rule creates several defects.
- Do not assign a numeric score unless the user requests one. If requested, show dimension ratings and unknowns; do not hide them in an arbitrary composite.

### 8. Report and, when requested, recheck

- Lead with an explicit overall verdict from the rubric and evidence-backed reasons. Synthesize journey outcomes and component checks; do not substitute a list of problems or an unexplained adjective for the verdict.
- Include the component verification table and prioritized fixes even in a short review. Scale the rows to the scoped artifact; follow explicit user requests to restrict the output.
- Include strengths only when direct evidence supports them.
- Include journey outcomes, a prioritized improvement list, and annotated screens when evidence capture and annotation are supported. Otherwise link or identify exact screens and regions; do not claim annotations were produced.
- Separate rule violations from optional stylistic improvements.
- If the user asks for implementation, audit first, change the interface, capture affected states again, and retest the affected journeys against their completion criteria. Distinguish a verified interface correction from a user outcome that still needs validation.
- If the user asks only for evaluation, do not modify the design or code.

Before delivery, confirm that the verdict follows the rubric, every inventoried component has recorded checks or an explicit evidence gap, every applicable book check has a result and evidence, and every failed/concerning check links to a prioritized fix or an explicit disposition (such as lower priority or validation needed). Confirm the three required outputs are present. This completion check applies even when no material issues are found.

## Guardrails

- Do not claim the playbook covers complete UX research, information architecture, localization, inclusive design, or accessibility conformance.
- Flag obvious readability and accessibility risks, but recommend a dedicated standards-based audit for compliance claims.
- Do not enforce heuristics mechanically when platform conventions, localization, user needs, or product constraints justify a different solution.
- Do not call a design "confusing," "clean," "intuitive," or "modern" without visible evidence and a consequence.
- Do not prescribe exact pixels or colors unless the artifact, design system, or applicable standard supports them.
- Do not reward visual novelty when it increases task cost or hides meaning.
