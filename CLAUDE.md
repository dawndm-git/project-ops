# Project Ops

Track projects and tasks from intake through completion with full leadership visibility.

## Folder Map

```
project-ops/
├── CLAUDE.md                  (you are here)
├── CONTEXT.md                 (start here for task routing)
├── setup/
│   └── questionnaire.md       (onboarding)
├── shared/
│   ├── org-roster.md          (teams, roles, escalation contacts)
│   ├── status-definitions.md  (canonical status labels)
│   ├── work-type-criteria.md  (small vs. medium definitions)
│   └── escalation-protocol.md (blocker escalation rules)
└── stages/
    ├── 01-intake/             (capture the incoming request)
    ├── 02-triage/             (classify, prioritize, and tag)
    ├── 03-assign/             (set owner, due date, and criteria)
    ├── 04-active-work/        (track execution and blockers)
    ├── 05-complete/           (sign-off and closure)
    └── 06-report/             (weekly leadership dashboard)
```

## Triggers

| Keyword | Action |
|---------|--------|
| `setup` | Run onboarding questionnaire |
| `status` | Show pipeline completion for all stages |

## Routing

| Task | Go To |
|------|-------|
| Log a new request | `stages/01-intake/CONTEXT.md` |
| Triage an intake record | `stages/02-triage/CONTEXT.md` |
| Assign a triaged ticket | `stages/03-assign/CONTEXT.md` |
| Update work in progress | `stages/04-active-work/CONTEXT.md` |
| Close out completed work | `stages/05-complete/CONTEXT.md` |
| Generate the weekly report | `stages/06-report/CONTEXT.md` |

## What to Load

| Task | Load These | Do NOT Load |
|------|-----------|-------------|
| Intake | `shared/org-roster.md`, `stages/01-intake/references/intake-form-fields.md` | All other stages |
| Triage | `shared/work-type-criteria.md`, `shared/status-definitions.md`, `shared/org-roster.md`, stage 01 output | Stages 03-06 |
| Assign | `shared/org-roster.md`, stage 02 output | Stages 04-06, shared/escalation-protocol.md |
| Active work | `shared/escalation-protocol.md`, `shared/status-definitions.md`, stage 03 output | Stages 05-06 |
| Complete | `shared/status-definitions.md`, stage 04 output | Stages 01-03, stage 06 |
| Report | `shared/status-definitions.md`, `shared/work-type-criteria.md`, stage 04 output, stage 05 output | Stages 01-03 |

## Stage Handoffs

Each stage writes its output to its own `output/` folder. The next stage reads from there. If you edit an output file, the next stage picks up your edits.
