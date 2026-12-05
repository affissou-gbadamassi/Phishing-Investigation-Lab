# IR-001 — Phishing tabletop and decision log

**Format:** Solo, written simulation. Role assignments represent hypothetical teams. No live email, account, or endpoint changes were performed.

## Starting scenario

An employee reports a rewards email consistent with the [PHISH-001 sample](../README.md). The email claims that points expire the same day and urges the recipient to redeem them. At intake, one recipient is known. Other deliveries and user interaction remain to be checked.

## Decisions

| Scenario update | Decision | Evidence or confirmation requested |
|---|---|---|
| Employee initially reports receipt and says they did not click | SOC opens the case and preserves the original message. Email administrator searches for matching deliveries and quarantines confirmed copies. | Original message and headers, matched deliveries, recipients, and quarantine outcomes. |
| Employee later reports clicking the link | SOC records the approximate time, checks whether credentials were entered, MFA was approved, or files were downloaded, and requests available web and endpoint evidence. | Click time, relevant log records, and coverage gaps. |
| Employee confirms entering a work password | SOC escalates to the incident lead and Identity. Identity is assigned a password reset, session revocation, and a review of sign-ins and mailbox changes. | Named containment owner, completion timestamps, confirmation, and signs of possible misuse. |

## Closing decision

The written exercise ended with credential exposure reported and containment assigned. In a live case, I would keep the ticket open until the responsible teams verified actions and the incident lead reviewed remaining risks. This exercise supplies no evidence of successful containment or actual account compromise.

[Revisions and remaining validation](after-action.md)
