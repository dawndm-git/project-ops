# Stage 01: Intake

Capture the incoming request as a structured record.

## Inputs

| Source | File/Location | Section/Scope | Why |
|--------|--------------|---------------|-----|
| User | Form submission | All fields | Raw request data |
| Reference | `references/intake-form-fields.md` | Full file | Expected field names from the intake form |
| Shared | `../../shared/org-roster.md` | Full file | Validate submitter identity against known roles |

## Process

1. Receive form submission
2. Validate required fields: problem statement, preferred end state, submitter name
3. Check submitter against org-roster.md -- flag if unrecognized
4. Assign a unique record ID (format: YYYYMMDD-NNN) and timestamp
5. Generate the intake record, carrying the desired end state forward for all downstream stages
6. Save to output/

## Audit

| Check | Pass Condition |
|-------|---------------|
| Required fields | Problem statement, preferred end state, submitter name, and date are all present |
| Record ID | A unique ID is assigned and matches the output filename |
| Desired end state | The desired end state is clearly stated and specific enough to evaluate at completion |

## Outputs

| Artifact | Location | Format |
|----------|----------|--------|
| Intake record | `output/[record-id]-intake.md` | Structured markdown: ID, submitter, date, problem statement, desired end state, work type (TBD) |
