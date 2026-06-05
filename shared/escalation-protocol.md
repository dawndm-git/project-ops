# Escalation Protocol

Rules for managing blocked tasks. Used by Stage 04 during the blocker sub-process.

---

## Notification Chain

When a task is blocked:

1. Owner flags the blocker in the progress log with a description
2. Coordinator notifies the PM team
3. PM team reviews and attempts resolution
4. If unresolved after {{ESCALATION_THRESHOLD}} business days, escalate to leadership

**Primary escalation contact:** {{ESCALATION_CONTACT}}

---

## Blocker Log Format

Each blocker entry appended to the progress log must include:

- **Date flagged:** the date the blocker was identified
- **Description:** what is blocking progress
- **Notified:** who was notified and when
- **Escalation notes:** if escalated, who received the escalation and when
- **Resolution:** how the blocker was resolved and the date resolved

---

## Return to Active

After a blocker is resolved:

1. Update the blocker entry with resolution notes and date
2. Change status from Blocked back to Active
3. Update the completion percentage if the timeline was affected
