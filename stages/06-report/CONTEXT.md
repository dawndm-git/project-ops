# Stage 06: Report

Aggregate all task records into a live tracker update and weekly leadership dashboard.

## Inputs

| Source | File/Location | Section/Scope | Why |
|--------|--------------|---------------|-----|
| Previous stage | `../05-complete/output/` | All closure records for the report period | Completed items |
| Stage 04 | `../04-active-work/output/` | All in-progress records | Live items still active |
| Shared | `../../shared/status-definitions.md` | "Status Labels" and "Reporting Buckets" sections | Group and label correctly |
| Shared | `../../shared/work-type-criteria.md` | Full file | Group report by work type |

## Process

1. Collect all closure records from Stage 05 output for the current report period
2. Collect all in-progress records from Stage 04 output
3. Group items by team, work type, and status bucket (per status-definitions.md)
4. Surface all blocked items in a dedicated section
5. Update the live tracker section with current counts and statuses
6. Produce the weekly leadership dashboard artifact and save to output/

## Audit

| Check | Pass Condition |
|-------|---------------|
| Full coverage | All active Stage 04 records and all Stage 05 records for the period are included |
| Status accuracy | Every item uses a label from status-definitions.md |
| Blocked items surfaced | All items with Blocked status appear in the dedicated blocked section |
| Period labeled | Report header states the correct date range |

## Outputs

| Artifact | Location | Format |
|----------|----------|--------|
| Weekly report | `output/weekly-report-[YYYY-MM-DD].md` | Structured markdown: summary counts, status breakdown by team and work type, blocked items, completed this period, live tracker update |
