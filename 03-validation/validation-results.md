# Validation Results

## 1. Objective

The objective of validation was to assess whether the email investigation evidence was complete, whether the message records could be correlated correctly, and whether the practical Microsoft Defender lab activities produced the expected observations.

Validation covered both the supplied synthetic investigation evidence and the separate live Microsoft 365 lab.

## 2. Synthetic Investigation Validation

| Validation check | Expected result | Observation | Status |
|---|---|---|---|
| Reported message identification | Correlate the reported invoice with recipient records | NW-4821 matched the supplied recipient records using its Network Message ID | Passed |
| Legitimate invoice comparison | Distinguish the expected supplier invoice from the suspicious message | NW-4820 was identified as the legitimate comparison message | Passed |
| Subject collision | Distinguish messages sharing a subject | Internal training email had a different sender and Network Message ID | Passed |
| Recipient impact | Identify affected recipients and message locations | Maya's copy was quarantined; Liam's copy remained in Inbox | Passed |
| URL interaction review | Identify available click and navigation evidence | Maya's suspicious URL interaction was blocked; Liam's suspicious-message click evidence was unavailable | Partial |
| Sign-in review | Identify suspicious sign-in activity and assess compromise evidence | Maya's failed sign-in required further identity investigation; no successful unauthorised sign-in was supplied | Partial |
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
| URL threat information | Tested safe URL showed no threat classification | Passed |
| URL click telemetry | Expected click records were not visible in reviewed records | Not confirmed |
| Liam test email in Explorer | Email received in Outlook, but matching Explorer record was not visible | Not confirmed |
| Initial external mail-flow test | Delivery failed because the recipient mailbox was unavailable | Failed |

## 4. Validation Limitations

The following limitations were identified:

- The supplied synthetic evidence did not include a matching suspicious-message click record for Liam.
- The available sign-in evidence did not establish successful unauthorised access.
- URL click telemetry was not visible for the reviewed live safe URL tests.
- One live email was received in Outlook but its matching Defender Explorer record was not visible.
- The initial external mail-flow test failed because the recipient mailbox was unavailable.

These limitations were documented rather than treated as proof of a security control failure.

## 5. Overall Validation Assessment

The synthetic investigation evidence supported the identification of NW-4821 as phishing with high confidence.

The live Microsoft Defender lab confirmed the availability of the relevant licensing, pilot mailboxes, Safe Links configuration and basic email investigation capabilities.

However, the live tests did not reproduce the synthetic phishing incident or demonstrate successful phishing remediation. The two evidence sources remain separate.

## 6. Conclusion

The validation activities demonstrated the ability to review email records, correlate messages, assess recipient impact and identify evidence gaps.

The investigation findings support containment of Liam's remaining suspicious message and further identity investigation for Maya's failed sign-in.

No successful account compromise was established by the supplied synthetic evidence.
