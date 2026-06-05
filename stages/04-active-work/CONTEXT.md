# Stage 04: Active Work

Track execution and status from assignment through completion readiness. Includes blocker management as a sub-process.

## Inputs

| Source | File/Location | Section/Scope | Why |
|--------|--------------|---------------|-----|
| Previous stage | `../03-assign/output/[record-id]-assignment.md` | Full file | Task to execute against |
| Shared | `../../shared/escalation-protocol.md` | Full file | Govern the blocker sub-process |
| Shared | `../../shared/status-definitions.md` | "Active", "Blocked", and "Ready for Review" sections | Status labels for this stage |

## Process

1. Read assigned task
2. Log status updates and collaboration notes as work progresses
3. If blocked: flag blocker, notify PM team per escalation-protocol.md, append blocker entry to log, set status to Blocked; update to Active when resolved
4. Track completion percentage
5. When work is done, set status to Ready for Review and present to coordinator for sign-off routing

## Checkpoints

| After Step | Agent Presents | Human Decides |
|------------|---------------|---------------|
| 4 | Progress summary: current status, completion percentage, open blockers if any | Confirm ready for completion or continue active |

## Audit

| Check | Pass Condition |
|-------|---------------|
| Status current | Status reflects actual state (Active, Blocked, or Ready for Review) |
| Blocker log complete | Each blocker entry has a description, notification record, and resolution notes |
| Completion signal | If marking Ready for Review, acceptance criteria from Stage 03 are addressed |

## Outputs

| Artifact | Location | Format |
|----------|----------|--------|
| Progress log | `output/[record-id]-progress.md` | Structured markdown: all prior fields, status updates, collaboration notes, completion percentage, blocker log entries if any |
