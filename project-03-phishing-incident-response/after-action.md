# IR-001 — After-action report

## Exercise outcome

The written walkthrough tested whether a SOC analyst could reassess priority as a report escalated from email delivery to link interaction and then credential submission. The decisions progressed from message preservation and scoping to account containment and verification.

## Findings and changes

| Finding | Change made to the playbook | Owner for follow-up |
|---|---|---|
| Asking only whether the employee clicked could miss credential submission, MFA approval, or downloads. | Added separate yes, no, or unknown intake fields with approximate timestamps. | SOC lead |
| Assigning action to Identity did not establish that it succeeded. | Added responsibility for reporting action status and evidence, with incident-lead follow-up for incomplete actions. | Identity administrator and incident lead |
| An open request could be mistaken for case completion. | Added explicit recovery and closure criteria, including access restoration and unresolved scope or telemetry gaps. | Incident lead |

## Remaining validation

In a follow-up exercise, check that the intake record preserves unknowns, identity containment is auditable, and failed or delayed actions remain visible. A future hands-on lab could validate these checks against an isolated mail and identity environment. No recovery times or production effectiveness were measured.

[Return to the playbook](playbook.md)
