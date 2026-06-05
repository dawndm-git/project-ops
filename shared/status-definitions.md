# Status Definitions

Canonical source for all status labels. Every stage uses these definitions -- do not define statuses elsewhere.

---

## Status Labels

| Status | Meaning | First Used In |
|--------|---------|--------------|
| New | Request submitted, not yet reviewed | 01-intake |
| In Triage | Request under review for classification and priority | 02-triage |
| Assigned | Owner and due date confirmed, work not yet started | 03-assign |
| Active | Work is in progress | 04-active-work |
| Blocked | Work is paused pending resolution of a blocker | 04-active-work |
| Ready for Review | Work complete, awaiting leadership sign-off | 04-active-work |
| Complete | Work confirmed done, sign-off received | 05-complete |

---

## Status Flow

```
New --> In Triage --> Assigned --> Active --> Ready for Review --> Complete
                                     |               ^
                                     v               |
                                  Blocked -----------+
                                     |
                                     v (unresolved)
                               Escalated to Leadership
```

---

## Reporting Buckets

For Stage 06 reporting, statuses group as:

| Bucket | Statuses Included |
|--------|------------------|
| Pipeline (active) | In Triage, Assigned, Active |
| Needs Attention | Blocked |
| Closed This Period | Complete |
