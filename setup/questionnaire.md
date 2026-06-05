# Onboarding Questionnaire: Project Ops

<!-- Agent instructions: Read this file when the user types "setup". Ask ALL questions
     in a single conversational pass. The user should be able to answer everything in one
     message. Collect answers. Replace placeholders across the specified files. After all
     replacements, scan the entire workspace for remaining {{ patterns. If any remain,
     ask for the missing information before confirming setup is complete. -->

---

### Q1: What is your organization's name?
- Placeholder: `{{ORG_NAME}}`
- Files: `shared/org-roster.md`
- Type: free text
- Example: "City of Riverside Operations Division"

### Q2: What are the names of your operational teams?
- Placeholder: `{{TEAM_NAMES}}`
- Files: `shared/org-roster.md`
- Type: free text (list each team, one per line or comma-separated)
- Example: "Operations Team, IT Team, Finance Team, Facilities Team"

### Q3: Who is the primary escalation contact for blocked tasks?
- Placeholder: `{{ESCALATION_CONTACT}}`
- Files: `shared/org-roster.md`, `shared/escalation-protocol.md`
- Type: free text (name and role)
- Example: "Jane Smith, Director of Operations"

### Q4: How many business days before a blocked task escalates to leadership?
- Placeholder: `{{ESCALATION_THRESHOLD}}`
- Files: `shared/escalation-protocol.md`
- Type: number
- Default: 2

### Q5: How do you define a small work item? Give one sentence and one example.
- Placeholder: `{{WORK_TYPE_SMALL_CRITERIA}}`
- Files: `shared/work-type-criteria.md`
- Type: free text
- Example: "A task completable by one person within 1-2 business days with no cross-team dependencies. Example: pulling a one-time data report for a manager."

### Q6: How do you define a medium work item? Give one sentence and one example.
- Placeholder: `{{WORK_TYPE_MEDIUM_CRITERIA}}`
- Files: `shared/work-type-criteria.md`
- Type: free text
- Example: "A task requiring 3-10 business days, cross-team coordination, or multiple approval steps. Example: coordinating a process change that affects two departments and needs director sign-off."

### Q7: What fields does your intake form collect?
- Placeholder: `{{FORM_FIELDS}}`
- Files: `stages/01-intake/references/intake-form-fields.md`
- Type: free text (list each field name; mark optional ones)
- Example: "Requester name, Department, Problem statement (required), Preferred end state (required), Priority preference, Deadline if known (optional)"

---

## After Onboarding

1. Replace every placeholder across the files listed above
2. Scan the entire workspace for any remaining `{{` patterns
3. If any remain, ask for the missing information
4. Tell the user: "Setup complete. Your Project Ops workspace is ready. To log your first request, start with Stage 01 -- go to `stages/01-intake/CONTEXT.md`."
