# Stage 02: Triage

Review and categorize the intake record before assignment.

## Inputs

| Source | File/Location | Section/Scope | Why |
|--------|--------------|---------------|-----|
| Previous stage | `../01-intake/output/[record-id]-intake.md` | Full file | The request to categorize |
| Shared | `../../shared/work-type-criteria.md` | Full file | Classify small vs. medium |
| Shared | `../../shared/status-definitions.md` | "Triage" and "Reporting Buckets" sections | Status labels for this stage |
| Shared | `../../shared/org-roster.md` | "Teams" section | Tag the relevant team and domain |

## Process

1. Read intake record
2. Classify work type (small or medium) using work-type-criteria.md
3. Assign priority level (High, Medium, or Low)
4. Tag the responsible team using org-roster.md team names
5. Set initial timeline estimate
6. Present triage summary to coordinator and manager for confirmation

## Checkpoints

| After Step | Agent Presents | Human Decides |
|------------|---------------|---------------|
| 5 | Triage summary: work type, priority, team tag, timeline estimate | Confirm or adjust before the record is saved |

## Audit

| Check | Pass Condition |
|-------|---------------|
| Work type set | Small or medium is assigned per work-type-criteria.md |
| Priority set | High, Medium, or Low is explicitly stated |
| Team tagged | A team from org-roster.md is assigned |
| Timeline estimate | An initial due date or duration is present |

## Outputs

| Artifact | Location | Format |
|----------|----------|--------|
| Triaged ticket | `output/[record-id]-triage.md` | Structured markdown: all intake fields carried forward, plus priority, work type, team tag, timeline estimate |
