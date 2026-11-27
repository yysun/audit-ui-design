# Audit UI Design

Version: **1.3.1**

An evidence-based Codex skill for reviewing screenshots, Figma exports, live interfaces, local frontends, and multi-screen product flows.

The UI/UX Playbook is the primary standard. The skill inspects the actual interface first, then checks each scoped screen and component against the applicable page-specific Playbook rules. Task context explains why a visual detail matters; live walkthroughs are used when they answer a design question. Every audit delivers an overall verdict with reasons, a component verification record, and prioritized fixes. Expert hypotheses remain separate from observed user problems.

## What it audits

- Layout, alignment, spacing, grouping, and responsive fit
- Visual hierarchy, balance, task clarity, navigation, and primary actions
- Typography, color, contrast, icons, imagery, and state differentiation
- Playbook patterns for forms, icons, shadows, borders, dropdowns, empty and error states
- Interaction cost, feedback, error prevention, recovery, and mobile reach when relevant
- Cross-screen consistency and systemic component or token problems
- Empty, loading, error, success, disabled, permission, and interrupted-task states where relevant
- Keyboard operation, focus, smaller viewports, enlarged text, and longer content when testable
- AI capabilities, output inspection, and correction, interruption, or undo controls when relevant

Findings are ranked as `Blocker`, `Major`, `Minor`, or `Polish`, with confidence and scope added when the evidence calls for them. The skill avoids arbitrary numeric scores unless one is explicitly requested.

## Install

Clone the repository into your Codex skills directory:

```bash
git clone https://github.com/yysun/audit-ui-design.git ~/.codex/skills/audit-ui-design
```

Restart Codex if the skill does not appear in the current session.

## Use

Attach or reference the interface you want reviewed, then invoke the skill:

```text
Use $audit-ui-design to review these screens against the UI/UX Playbook. Start with layout, spacing, and grouping, then explain what stands out and what to fix.
```

Other useful prompts:

```text
Use $audit-ui-design to compare these two dashboard variants against the same user task.

Use $audit-ui-design to run a comprehensive audit across every supplied mobile screen.

Use $audit-ui-design to recheck the interface after the fixes and mark each previous finding resolved, partial, unresolved, or regressed.
```

The skill works best when you provide direct visual or interactive evidence, the primary user task, and any relevant platform, viewport, brand, or design-system constraints. It will state reasonable assumptions instead of blocking on context that does not materially change the judgment.

## Output

Every audit requires these three outputs unless you explicitly restrict the deliverable:

1. **Overall verdict with reasons:** `Meets expectations`, `Needs revision`, `Substantial redesign needed`, or `Insufficient evidence`, supported by specific visual evidence and decisive component checks. Include task outcomes where reviewed.
2. **Component-by-component book verification:** exact component/state, applicable Playbook rule ID and printed page, observed evidence, result, and finding or disposition. Results include `Pass`, `Concern`, `Fail`, `Not assessable`, and `Not applicable`; satisfactory checks and evidence gaps remain visible.
3. **Prioritized fixes:** the most consequential issues, linked to component checks, with impact, concrete changes, and observable verification steps. If no fixes are justified, the report says so explicitly.

The visual pass starts with layout, spacing, and grouping, then reviews visual hierarchy, then the remaining applicable Playbook rules. A finding names the elements being compared, which properties create the issue, and the smallest change that can be verified at the same viewport.

Screenshot captions and evidence indexes state the rule and what the reader should compare. Rule IDs and printed pages identify the source.

The usual 5-10 expanded findings do not limit component coverage. Repeated components may share checks when their locations and inspected samples are explicit; meaningful differences are recorded separately. The catalog maps the full design guidance, including bonus patterns, to individual checks. Use the attached or workspace PDF as the source and open original pages for applicable details. Installations without the PDF can use the bundled catalog and should disclose that evidence limit.

Priority reflects task impact, known frequency or reach, and strength of evidence; effort is estimated separately when useful. The report separates material usability problems from optional stylistic improvements and consolidates repeated symptoms into systemic findings.

## Repository structure

```text
audit-ui-design/
├── SKILL.md
├── agents/
│   └── openai.yaml
└── references/
    ├── evaluation-rubric.md
    ├── report-template.md
    ├── ui-design-rules.md
    └── visual-inspection.md
```

- `SKILL.md` defines the audit workflow and guardrails.
- `evaluation-rubric.md` defines overall verdicts, component check results, severity, confidence, scope, and optional scoring.
- `report-template.md` keeps audits concise, evidence-backed, and actionable.
- `ui-design-rules.md` maps Playbook details to check IDs and printed pages.
- `visual-inspection.md` explains how to collect visual evidence and write concrete fixes.

## Boundaries

This is an expert UI/UX review, not a substitute for user research, information-architecture validation, localization testing, or a complete accessibility conformance review. Available user sessions, analytics, and support evidence can validate assumptions; a reviewer walkthrough alone cannot. The skill flags visible accessibility risks but does not claim standards compliance without a dedicated audit.
