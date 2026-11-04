# Audit UI Design

Version: **1.1.0**

An evidence-based Codex skill for reviewing screenshots, Figma exports, live interfaces, local frontends, and multi-screen product flows.

The skill starts with user goals and critical journeys, then verifies each scoped component against the applicable principles in its UI/UX Playbook rules reference. Every audit delivers an overall verdict with reasons, a component verification record, and prioritized fixes. Expert hypotheses remain separate from observed user problems.

## What it audits

- Critical journeys, first-time-user comprehension, and observable completion criteria
- Task clarity, hierarchy, navigation, and primary actions
- Layout, alignment, spacing, balance, and responsive fit
- Typography, color, contrast, icons, imagery, and state differentiation
- Interaction cost, feedback, error prevention, recovery, and mobile reach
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
Use $audit-ui-design to audit this checkout flow. Prioritize the five issues most likely to hurt completion.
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

1. **Overall verdict with reasons:** `Meets expectations`, `Needs revision`, `Substantial redesign needed`, or `Insufficient evidence`, supported by task outcomes, visual coherence, and decisive component checks.
2. **Component-by-component book verification:** exact component/state, applicable principle and book page range, observed evidence, result, and finding or disposition. Results include `Pass`, `Concern`, `Fail`, `Not assessable`, and `Not applicable`; satisfactory checks and evidence gaps remain visible.
3. **Prioritized fixes:** the most consequential issues, linked to component checks, with impact, concrete changes, and observable verification steps. If no fixes are justified, the report says so explicitly.

The expert workflow remains: establish context, choose critical journeys, walk them as a first-time user, review structure and visual clarity, inspect less visible states, validate assumptions, prioritize findings, and report/recheck. Journey outcomes, annotated screens when supported, and validation gaps supply the evidence behind the required outputs.

The usual 5-10 expanded findings do not limit component coverage. Repeated components may share checks when their locations and inspected samples are explicit; meaningful differences are recorded separately. The rules reference is a distillation of the book, not a claim that every original page was inspected.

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
    └── ui-design-rules.md
```

- `SKILL.md` defines the audit workflow and guardrails.
- `evaluation-rubric.md` defines overall verdicts, component check results, severity, confidence, scope, and optional scoring.
- `report-template.md` keeps audits concise, evidence-backed, and actionable.
- `ui-design-rules.md` contains the visual and interaction principles used during evaluation.

## Boundaries

This is an expert UI/UX review, not a substitute for user research, information-architecture validation, localization testing, or a complete accessibility conformance review. Available user sessions, analytics, and support evidence can validate assumptions; a reviewer walkthrough alone cannot. The skill flags visible accessibility risks but does not claim standards compliance without a dedicated audit.
