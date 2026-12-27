# SOC Handover Report

## 1. Case Details

| Field | Details |
|---|---|
| Case reference | SOC-261021-03 |
| Organisation | FinRetail Global |
| Incident date | 21 October 2026 |
| Incident type | Suspected phishing email |
| Investigation platform | Microsoft Defender XDR |
| Evidence source | Supplied synthetic investigation data |
| Final disposition | Phishing confirmed |
| Confidence | High |

## 2. Executive Summary

An employee reported an unexpected invoice email that appeared to relate to an expected supplier.

The investigation identified invoice NW-4821 as a phishing message. The findings were supported by sender-domain inconsistencies, DMARC failure, the supplied Defender phishing verdict and post-delivery remediation evidence.

The legitimate invoice NW-4820 was distinguished from the suspicious message.

No successful account compromise was established from the available evidence.

## 3. Affected Recipients

| Recipient | Finding | Latest message location |
|---|---|---|
| Maya Perera | Suspicious message; URL navigation blocked; failed sign-in requires review | Quarantine |
| Liam Chen | Suspicious message remains available | Inbox |
| Ava Morgan | Legitimate invoice received; suspicious follow-up blocked | Inbox for legitimate invoice; Quarantine for suspicious follow-up |

## 4. Recommended Containment Actions

| Action | Priority | Owner | Status |
|---|---|---|---|
| Quarantine or remove Liam's remaining NW-4821 message | High | Email Security Team | Recommended |
| Confirm Maya's suspicious message remains quarantined | High | Email Security Team | Remediation recorded; confirmation recommended |
| Confirm Ava's suspicious follow-up remains quarantined | High | Email Security Team | Quarantine recorded |
| Retain message and URL evidence for investigation records | Medium | SOC Analyst | Recommended |

These are proposed response actions based on the supplied evidence. They should be verified before being marked as completed.

## 5. Identity Security Escalation

Maya Perera had a failed Exchange Online sign-in from an unrecognised source.

The supplied evidence showed password validation failure and did not show a successful sign-in from that source.

**Recommendation:** Escalate the event to the Identity Security Team for further review.

Suggested follow-up:

- Review available Entra ID sign-in logs.
- Check for additional failed or successful sign-in attempts.
- Review MFA activity and any related identity alerts.
- Confirm whether any additional suspicious account activity occurred.

The failed sign-in alone does not establish account compromise.

## 6. Business and Procurement Follow-up

The legitimate invoice NW-4820 should be confirmed with Procurement using an established supplier communication channel.

The suspicious invoice NW-4821 should not be processed unless independently verified and approved through the organisation's normal payment procedures.

## 7. Outstanding Evidence and Follow-up

The next analyst should:

1. Confirm containment of Liam's suspicious email.
2. Review Maya's sign-in activity with the Identity Security Team.
3. Confirm the quarantine status of the affected messages.
4. Retain the relevant message identifiers and investigation evidence.
5. Record any new findings and update the case disposition if necessary.

## 8. Final SOC Assessment

Invoice NW-4821 is classified as phishing with high confidence.

The available evidence supports email containment and further identity investigation. However, no successful credential compromise or unauthorised account access was established.

The case should remain subject to follow-up until the outstanding containment and identity review actions are completed.
