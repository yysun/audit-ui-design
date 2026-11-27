---
name: audit-ui-design
metadata:
  version: "1.6.1"
description: Audit rendered UI design against the UI/UX Playbook using screenshots, Figma exports, prototypes, or live interfaces. Inspect layout, spacing, and grouping first, then visual hierarchy and other visual rules. Rank fixes by user impact. Use an operational audit for workflow effort alone.
---

# Audit UI Design

Judge the rendered interface against the UI/UX Playbook and the user’s primary task. Match the audit depth to the request. Cover the agreed screens and states, and identify any sampled or unavailable areas.

## Pass 1 — Inspect and draft

1. **Establish scope and preserve evidence.** Identify the intended user, task, screen state, viewport, and relevant product constraints. At the start, save original baseline views in the project’s review location. Preserve them before any UI change. Use the [visual evidence guide](references/visual-evidence.md) for capture, metadata, and storage. Inspect the whole screen at its original size, including relevant scroll positions and variants.
2. **Inspect in order.** Use the [visual inspection guide](references/visual-inspection.md) for concrete comparisons.
   - **Layout, spacing, and grouping.** Check alignment, padding, fit, and the gaps within and between groups. Verify that content, controls, and feedback stay associated with the right group across relevant viewports and states.
   - **Visual hierarchy.** Compare the action, information, or state that should lead against nearby controls and supporting copy.
   - **Other applicable rules.** Check typography, color and non-color cues, component consistency, and meaningful states.
3. **Verify applicable rules.** Use the headings in the [Playbook catalog](references/ui-design-rules.md) to find checks for the scoped components and states. For a comprehensive audit, account for each relevant catalog section, including applicable bonus patterns. Use the original Playbook pages when available and consult their figures where they affect the judgment. Disclose when evidence rests on the catalog alone. Use DOM measurements or design specs to substantiate numeric claims. Walk the task only where behavior would affect the visual judgment or the requested outcome.
4. **Draft the Markdown report.** Use the [rubric](references/evaluation-rubric.md) and [report template](references/report-template.md). Finish the overall verdict, prioritized findings, component-by-component verification, and evidence index before opening pass 2.
   - Lead the visual judgment with layout and spacing, then hierarchy. Rank fixes by user impact, evidence, and reach using the rubric.
   - For each applicable component and rule, record its location, state, evidence, and result. Distinguish a supported pass from missing evidence. Link each failure or concern to a finding or disposition.
   - Give each finding a title that names the specific problem. State the applicable rule in plain language. Explain what you observed, why it matters, the smallest useful fix, and how to verify it. Consolidate repeated causes while preserving affected locations.

## Pass 2 — Independently verify the draft

Start a fresh agent without the first audit’s context. Follow the [two-stage handoff](references/independent-review.md). Send the task, scope, and original evidence first. Share the draft only after the reviewer returns their own observations. Have the reviewer check priority order, omissions, and disputed conclusions against the originals.

Resolve discrepancies against the actual evidence before using the report to direct fixes or delivering it as final. Correct supported errors and record unresolved gaps. When a fresh reviewer or evidence access is unavailable, complete the applicable checks directly and identify the limits in the report. Honor user limits on delegation.

## Deliver and, when requested, verify fixes

- **Audit handoff.** Save the Markdown report and original screenshots together. Link findings to exact images and regions, including evidence added during independent review. Report the scope of that review.
- **Repairs and rechecks.** Implement requested changes after the independent check. When verifying an existing fix, start from the saved baseline. Recapture affected states under matching conditions and retest relevant behavior when possible. For a screenshot-only recheck, use the supplied matched pair and record live verification gaps. Produce one before-and-after PDF using the [visual evidence guide](references/visual-evidence.md). Keep the Markdown report current with linked originals, measured differences, and outcomes. Use same-scale crops for subtle changes. Caption each pair with the rule and what changed.
- **Report wording.** Use specific issue titles and named rules in Markdown, PDF, and captions. Keep reference-document page numbers in the working references. End each report that uses finding, check, or rule codes with a plain-language key for every code used.
- **Final check.** Make sure every scoped component has checks or a named gap, all claims are backed by evidence, and comparison pairs show the same intended state and scale. Inspect the PDF for readability and confirm the image links open. Refer new or disputed post-fix claims to the independent reviewer where available. Keep a visual finding separate from any unverified effect on users.
