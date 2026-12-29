# SOC Handover Report

## 1. Case Details

| Field | Details |
|---|---|
| Case reference | SOC-261021-03 |
| Organisation | FinRetail Global |
| Incident date | 21 October 2026 |
| Investigation window | 00:00–00:45 UTC |
| Incident type | Supplier impersonation and phishing |
| Investigation platform | Microsoft Defender XDR |
| Evidence source | Supplied synthetic investigation data |
| Final disposition | Phishing confirmed |
| Confidence | High |

## 2. Executive Summary

A Finance employee reported an unexpected invoice email, identified as NW-4821, which appeared to originate from a supplier.

The investigation identified NW-4821 as a phishing message. The findings were supported by inconsistencies between the visible sender domain and Return-Path, DMARC failure, the supplied Microsoft Defender phishing verdict and post-delivery remediation evidence.

The legitimate supplier invoice NW-4820 was also examined and distinguished from the suspicious message using its message identifiers and authentication results.

The suspicious NW-4821 email was delivered to Maya Perera and Liam Chen.

Maya's attempted access to the suspicious URL was blocked. Her message was subsequently moved to quarantine by Zero-hour Auto Purge (ZAP).

Liam's copy remained in his Inbox in the latest supplied message record and requires containment.

A suspicious follow-up email sent to Ava Morgan was blocked and quarantined.

The available evidence does not confirm that any user account was compromised. However, Maya's failed sign-in attempt from an unrecognised source requires further identity investigation.

## 3. Affected Recipients

| Recipient | Investigation finding | Latest message location |
|---|---|---|
| Maya Perera | Received suspicious NW-4821; URL navigation was blocked; failed sign-in requires review | Quarantine |
| Liam Chen | Received suspicious NW-4821; no matching suspicious-message click record was supplied | Inbox |
| Ava Morgan | Received legitimate NW-4820 and a suspicious follow-up email; follow-up was blocked and quarantined | Inbox for legitimate invoice; Quarantine for suspicious follow-up |

## 4. Recommended Containment Actions

| Action | Priority | Owner | Status |
|---|---|---|---|
| Quarantine or remove Liam's remaining NW-4821 message | High | Email Security Team | Recommended |
| Confirm Maya's suspicious message remains quarantined | High | Email Security Team | ZAP remediation recorded; confirmation recommended |
| Confirm Ava's suspicious follow-up remains quarantined | High | Email Security Team | Quarantine recorded; confirmation recommended |
| Retain message and URL evidence for investigation records | Medium | SOC Analyst | Recommended |

These are proposed response actions based on the supplied evidence. They should be verified before being marked as completed.

## 5. Identity Security Escalation

Maya Perera had a failed Exchange Online sign-in attempt from an unrecognised source.

The supplied evidence showed password validation failure. It did not establish a successful sign-in from that source.

**Recommendation:** Escalate the event to the Identity Security Team for further review.

Suggested follow-up actions:

- Review available Microsoft Entra ID sign-in logs.
- Check for additional failed or successful sign-in attempts.
- Review MFA activity and any related identity alerts.
- Check for suspicious account or session activity.
- Determine whether further identity protection measures are required based on the findings.

The failed sign-in alone does not establish account compromise or successful unauthorised access.

## 6. Business and Procurement Follow-up

The legitimate invoice NW-4820 should be confirmed with Procurement using an established supplier communication channel.

The suspicious invoice NW-4821 should not be processed unless independently verified and approved through the organisation's normal payment procedures.

Procurement should also confirm whether the suspicious sender domain is associated with the approved supplier.

## 7. Outstanding Evidence and Follow-up

The next SOC analyst or response team should:

1. Confirm containment of Liam's suspicious NW-4821 email.
2. Review Maya's sign-in activity with the Identity Security Team.
3. Confirm the quarantine status of the affected suspicious messages.
4. Retain the relevant Network Message IDs and investigation evidence.
5. Confirm the legitimate invoice details with Procurement.
6. Record any new findings and update the case disposition if necessary.

## 8. Final SOC Assessment

Invoice NW-4821 is classified as phishing with high confidence.

The classification is supported by sender-domain inconsistencies, DMARC failure, the supplied Microsoft Defender phishing verdict and post-delivery remediation evidence.

The available evidence supports email containment and further identity investigation. However, no successful credential compromise or unauthorised account access was established.

The case should remain subject to follow-up until the outstanding containment, identity review and Procurement verification actions have been completed.
