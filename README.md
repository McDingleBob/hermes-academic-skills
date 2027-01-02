# Hermes Academic Skills

Seven Hermes Agent skills for reading coursework, coordinating assignments, and verifying submissions. Each skill lives in its own directory and can be installed independently.

## Install a skill

Pass the GitHub owner, repository, and skill directory to Hermes:

```sh
hermes skills install McDingleBob/hermes-academic-skills/academic-task-pipeline
hermes skills list --enabled-only
```

Replace the last part of the identifier with the directory of the skill you want.

If your coursework runs in a named Hermes profile, use the same profile for installation and verification. For an existing profile called `academic`, run:

```sh
hermes -p academic skills install McDingleBob/hermes-academic-skills/academic-task-pipeline
hermes -p academic skills list --enabled-only
```

If the skill appears only when you omit `--enabled-only`, enable it in that profile with `hermes -p academic skills config`.

| Skill | Use it when |
| --- | --- |
| [Academic task pipeline](academic-task-pipeline/SKILL.md) | An assignment needs intake, review, approval, and a confirmed submission. |
| [Academic draft review](academic-anti-slop-audit/SKILL.md) | A draft needs checking against the assignment and available evidence. |
| [Classroom monitor](classroom-metopen-monitor/SKILL.md) | You need to compare verified Google Classroom details with an earlier check. |
| [Campus LMS](spot-upi-lms/SKILL.md) | You need to inspect course materials or verify a submission in the campus LMS. |
| [Team routing](team-leadership-routing/SKILL.md) | A deliverable needs an owner, progress checks, and an independent review. |
| [WhatsApp triage](whatsapp-group-intel/SKILL.md) | A read-only class feed needs triage into notes and urgent private alerts. |
| [WhatsApp to Kanban](wa-intel-to-kanban/SKILL.md) | Confirmed class updates need to be reconciled with existing cards. |

Classroom, LMS, WhatsApp, and Kanban require access to the relevant account or integration. Use the account and destinations intended for that workflow. The task pipeline and LMS skills require approval for the exact submission. See the [workflow smoke tests](docs/workflow-smoke-tests.md) for examples that use fictional records.
