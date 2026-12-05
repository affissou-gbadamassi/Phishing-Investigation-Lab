# Phishing Incident Response Playbook

**Version:** 1.1, revised after the IR-001 tabletop  
**Scope:** Suspicious email reported by an employee, including link interaction, potential credential exposure, and suspected account misuse. Use established organizational incident authority and escalation channels.

## Roles

| Role | Responsibility |
|---|---|
| SOC analyst | Opens the case, preserves evidence, assesses severity, correlates telemetry, and tracks actions. |
| Email administrator | Finds and quarantines matching messages, then reports delivery and quarantine results. |
| Identity administrator | Reviews sign-ins, executes authorized account containment, and confirms recovery steps. |
| Endpoint analyst | Reviews endpoint activity and investigates suspected downloads or execution. |
| Incident lead | Sets priority, assigns owners, approves exceptions or closure, and coordinates escalation. |
| Help desk | Contacts the employee through a trusted channel and coordinates recovery instructions. |

## 1. Intake and preserve

Open a case and record the reporter, affected account and device, report time, time zone, and original message details. Preserve the original email with headers and record where it is stored. Collect the subject, sender, Message-ID, and defanged indicators in the case.

Ask separately about clicks, credential submission, MFA approval, downloads, and opening or running files. Record each answer as **yes**, **no**, or **unknown**, with an approximate time when available. Recheck uncertain answers through a trusted contact channel. Record the existence of suspected credential exposure without collecting the password in the ticket.

## 2. Scope and prioritize

Ask the email administrator to search for copies using multiple message or destination indicators. Record the search period, number of matched deliveries, recipients, and any coverage gaps. Correlate mail, web, endpoint, and identity evidence where available. Treat absence of telemetry as a coverage limit.

| Confirmed or reported condition | Decision and owner |
|---|---|
| Delivery only | SOC investigates message evidence. Email administrator quarantines confirmed matches under the organization’s procedure. |
| Link clicked, credential submission unknown | SOC establishes click time and checks web and endpoint evidence. Endpoint analyst investigates evidence of download or execution. Escalate if new evidence indicates exposure or compromise. |
| Work credentials submitted or unexpected MFA approved | Escalate urgently to the incident lead and Identity. Identity applies authorized account containment and verifies completion. |
| Suspicious sign-ins, mailbox changes, or endpoint execution | Incident lead expands scope to account or endpoint compromise and assigns the appropriate specialist team. |

## 3. Contain and confirm

- **Email:** Email administrator records which messages were quarantined and identifies any remaining deliveries. Consider narrowly scoped blocking only after reviewing the indicators and likely impact.
- **Identity:** For reported credential submission, Identity resets the exposed credential, revokes active sessions using the relevant identity platform, and applies any additional restrictions required by policy. Review unusual sign-ins and changes to MFA methods, delegated access, mailbox rules, or forwarding.
- **Endpoint:** If evidence suggests a downloaded file ran or the device was compromised, the endpoint analyst escalates and follows the authorized endpoint containment procedure.
- **Verification:** The ticket records the action, owner, requested time, completion time, outcome, and supporting evidence. The incident lead assigns follow-up for failed, partial, or unverified actions.

## 4. Recover and close

Confirm that affected accounts and devices are safe to return to use under the organization’s procedure. Help desk validates the employee’s access through a trusted channel. SOC checks that known copies were handled, reviews available post-containment telemetry, and documents any residual risk.

The incident lead closes the case when containment and recovery are verified or exceptions are documented and accepted. Record the final disposition, affected scope, evidence references, and owners for open improvements.

## 5. Improve the playbook

Review gaps in intake, evidence coverage, ownership, or verification. Assign corrective actions and retest after changes. See the [IR-001 after-action report](after-action.md).

This lab workflow uses [NIST SP 800-61 Rev. 3](https://csrc.nist.gov/pubs/sp/800/61/r3/final) as a reference for incident detection, response, recovery, and improvement.
