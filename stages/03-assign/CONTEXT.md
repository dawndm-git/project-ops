# Stage 03: Assign

Assign the triaged ticket to an owner with clear expectations.

## Inputs

| Source | File/Location | Section/Scope | Why |
|--------|--------------|---------------|-----|
| Previous stage | `../02-triage/output/[record-id]-triage.md` | Full file | Triaged ticket to assign |
| Shared | `../../shared/org-roster.md` | Full file | Select the right owner by team and role |

## Process

1. Read triaged ticket
2. Select owner from the team tagged in triage using org-roster.md
3. Set due date aligned with the timeline estimate from triage
4. Confirm acceptance criteria: what "done" looks like, directly linked to the desired end state
5. Present assignment to manager or lead for confirmation

## Checkpoints

| After Step | Agent Presents | Human Decides |
|------------|---------------|---------------|
| 4 | Assignment summary: owner, due date, acceptance criteria | Confirm or adjust before the record is saved |

## Audit

| Check | Pass Condition |
|-------|---------------|
| Owner assigned | A named owner from org-roster.md is set |
| Due date set | A specific due date is present |
| Acceptance criteria | At least one criterion is present and links back to the desired end state |

## Outputs

| Artifact | Location | Format |
|----------|----------|--------|
| Assigned task | `output/[record-id]-assignment.md` | Structured markdown: all prior fields carried forward, plus owner, due date, acceptance criteria |
