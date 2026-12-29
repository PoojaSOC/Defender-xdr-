# Validation Results

## 1. Objective

The objective of validation was to assess whether the email investigation evidence was complete, whether message records could be correlated correctly, and whether the practical Microsoft Defender lab activities produced the expected observations.

Validation covered both the supplied synthetic investigation evidence and the separate live Microsoft 365 lab.

## 2. Synthetic Investigation Validation

| Validation check | Expected result | Observation | Status |
|---|---|---|---|
| Reported message identification | Correlate the reported invoice with recipient records | NW-4821 matched the supplied recipient records using its Network Message ID | Passed |
| Legitimate invoice comparison | Distinguish the expected supplier invoice from the suspicious message | NW-4820 was identified as the legitimate comparison message | Passed |
| Subject collision | Distinguish messages sharing a subject | Internal training email had a different sender and Network Message ID | Passed |
| Recipient impact | Identify affected recipients and message locations | Maya's copy was quarantined; Liam's copy remained in Inbox | Passed |
| URL interaction review | Identify available click and navigation evidence | Maya's suspicious URL interaction was blocked; Liam's suspicious-message click evidence was unavailable | Partial |
| Sign-in review | Identify suspicious sign-in activity and assess compromise evidence | Maya's failed sign-in required further identity investigation; successful unauthorised access was not established | Partial |
| Post-delivery remediation | Confirm available remediation evidence | ZAP moved Maya's suspicious message to quarantine | Passed |

## 3. Live Microsoft Defender Lab Validation

| Validation activity | Observation | Status |
|---|---|---|
| Microsoft 365 E5 licence | Licence verified | Passed |
| Defender for Office 365 Plan 2 | Licence verified | Passed |
| Pilot mailbox access | Mailboxes accessed through Outlook | Passed |
| Safe Links Built-in protection | Observed as enabled | Passed |
| Controlled email delivery | Benign test emails delivered to pilot mailboxes | Passed |
| Defender Explorer review | Message details and available URL information examined | Passed |
| URL threat information | Tested safe URL showed no threat classification | Observed |
| URL click telemetry | Expected click records were not visible in reviewed records | Not confirmed |
| Liam test email in Explorer | Email received in Outlook, but matching Explorer record was not visible | Not confirmed |
| Initial external mail-flow test | Delivery failed because the recipient mailbox was unavailable | Failed |

## 4. Separate Microsoft Security PIM Digest Validation

A separate Microsoft Security weekly PIM digest email was reviewed in Microsoft Defender Explorer on 26 December 2026.

This was a practical investigation using a recent email record. It was not part of the October synthetic invoice incident.

| Validation activity | Observation | Status |
|---|---|---|
| Email delivery | Email was delivered | Passed |
| Directionality | Inbound | Observed |
| SPF authentication | Pass | Passed |
| DKIM authentication | Pass | Passed |
| DMARC authentication | Pass | Passed |
| Composite authentication | Pass | Passed |
| Message header review | Email message headers were reviewed | Completed |
| URL extraction | 11 URLs identified | Completed |
| URL threat classification | All 11 URLs showed `Threat: None` | Observed |
| Attachment review | No attachments displayed | Completed |

The URL results indicate that Defender did not display a threat classification for the reviewed URLs. They do not independently guarantee that every URL is safe.

The Defender Explorer date selector did not allow selection of the historical October 2026 investigation dates during this exercise.

## 5. Validation Limitations

The following limitations were identified:

- The supplied synthetic evidence did not include a matching suspicious-message click record for Liam.
- The available sign-in evidence did not establish successful unauthorised access.
- URL click telemetry was not visible for the reviewed live safe URL tests.
- One live email was received in Outlook but its matching Defender Explorer record was not visible.
- The initial external mail-flow test failed because the recipient mailbox was unavailable.
- Historical October 2026 records were unavailable in the live Defender Explorer date selector during the PIM Digest investigation.
- The PIM Digest investigation was separate from the synthetic invoice incident.

These limitations were documented rather than treated as proof of a security control failure.

## 6. Overall Validation Assessment

The synthetic investigation evidence supported the identification of NW-4821 as phishing with high confidence.

The live Microsoft Defender lab confirmed the availability of the relevant licensing, pilot mailboxes, Safe Links configuration and basic email investigation capabilities.

The separate PIM Digest investigation demonstrated successful email delivery, passing displayed authentication checks, URL extraction and attachment review.

However, the live tests did not reproduce the synthetic phishing incident or demonstrate successful phishing remediation. The synthetic investigation and live lab observations remain separate evidence sources.

## 7. Conclusion

The validation activities demonstrated the ability to review email records, correlate messages, assess recipient impact and identify evidence gaps.

The synthetic investigation findings support containment of Liam's remaining suspicious message and further identity investigation for Maya's failed sign-in.

No successful account compromise was established by the supplied synthetic evidence.

The live practical exercises provided additional experience with Microsoft Defender Explorer, email authentication, message headers, URL investigation and attachment review.
