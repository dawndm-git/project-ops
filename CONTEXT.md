# Project Ops

Single source of truth for operational project and task management.

## Task Routing

| Task Type | Go To | Description |
|-----------|-------|-------------|
| Log a new request | `stages/01-intake/CONTEXT.md` | Capture the form submission as a structured record |
| Triage an intake record | `stages/02-triage/CONTEXT.md` | Classify, prioritize, and tag before assignment |
| Assign a triaged ticket | `stages/03-assign/CONTEXT.md` | Set owner, due date, and acceptance criteria |
| Update work in progress | `stages/04-active-work/CONTEXT.md` | Log status, collaboration, and blocker management |
| Close out completed work | `stages/05-complete/CONTEXT.md` | Confirm resolution and collect sign-off |
| Generate the weekly report | `stages/06-report/CONTEXT.md` | Aggregate all records into the leadership dashboard |

## Shared Resources

| Resource | Location | Contains |
|----------|----------|----------|
| Org roster | `shared/org-roster.md` | Team names, roles, and escalation contacts |
| Status definitions | `shared/status-definitions.md` | Canonical meaning of every status label |
| Work type criteria | `shared/work-type-criteria.md` | Definitions of small and medium work items |
| Escalation protocol | `shared/escalation-protocol.md` | Blocker notification chain and thresholds |
