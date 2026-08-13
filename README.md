# Audit UI Design

An evidence-based Codex skill for reviewing screenshots, Figma exports, live interfaces, local frontends, and multi-screen product flows.

The skill turns visual observations into prioritized product decisions. Each finding connects visible evidence to a design principle, explains the user or business consequence, proposes a concrete fix, and defines how to verify the result.

## What it audits

- Task clarity, hierarchy, navigation, and primary actions
- Layout, alignment, spacing, balance, and responsive fit
- Typography, color, contrast, icons, imagery, and state differentiation
- Interaction cost, feedback, error prevention, recovery, and mobile reach
- Cross-screen consistency and systemic component or token problems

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

A typical audit includes:

1. An answer-first overall judgment
2. The highest-value findings in priority order
3. Exact locations and observed evidence
4. User or business impact
5. The smallest fix that addresses each cause
6. An observable verification step
7. Coverage and evidence limits when the audit spans multiple screens

The report separates material usability problems from optional stylistic improvements and consolidates repeated symptoms into systemic findings.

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
- `evaluation-rubric.md` standardizes severity, confidence, scope, and optional scoring.
- `report-template.md` keeps audits concise, evidence-backed, and actionable.
- `ui-design-rules.md` contains the visual and interaction principles used during evaluation.

## Boundaries

This is a UI design audit, not a substitute for user research, information-architecture validation, localization testing, or a complete accessibility conformance review. It flags visible accessibility risks but does not claim standards compliance without a dedicated audit.
