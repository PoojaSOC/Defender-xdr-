# Investigation Findings

## 1. Live Validation and Practical Email Investigations

This section documents the practical email investigations and live mail-flow validation performed in Microsoft Defender XDR. These activities were conducted in the live Microsoft 365 lab environment and are separate from the synthetic suspicious invoice incident documented in Sections 2–11.

### 1.1 Practical Investigation 01 – Microsoft PIM Digest

#### Email overview

- **Email:** Microsoft PIM Digest
- **Recipient:** Recorded in the live Defender investigation
- **Delivery status:** Delivered

#### Security observations

| Security field | Defender result |
|---|---|
| SPF | Passed |
| DKIM | Passed |
| DMARC | Passed |
| URLs | 11 identified; all returned `Threat: None` |
| Attachments | None |

#### Analyst assessment

The email was delivered successfully. The available authentication results showed that SPF, DKIM and DMARC passed.

Microsoft Defender identified 11 URLs, and all returned `Threat: None`. No attachments were identified.

Based on the available Defender results, no suspicious URL or attachment activity was identified during this practical investigation. These results relate only to this email and do not establish that all email activity in the environment was safe.

### 1.2 Practical Investigation 02 – Tailspin Toys Proposal Review + Lunch

#### Email overview

- **Sender:** Lidia Holloway
- **Recipient:** Recorded in the live Defender investigation
- **Subject:** Tailspin Toys Proposal Review + Lunch
- **Directionality:** Intra-org
- **Delivery action:** Delivered to Deleted Items
- **Original location:** Deleted Items
- **Latest location:** Deleted Items

#### Security observations

| Security field | Defender result |
|---|---|
| Original threats | None |
| Latest threats | None |
| Threat classification | Not displayed |
| SPF | Not displayed |
| DKIM | None |
| DMARC | None |
| Composite authentication | Not displayed |
| URLs | None |
| Attachments | None |

#### Analyst assessment

The available Defender details showed no threat classification, URLs or attachments. The message was delivered to the Deleted Items folder.

The available authentication information was incomplete. SPF and composite authentication were not displayed, while DKIM and DMARC showed `None`. These results do not establish successful email authentication.

Sender authenticity could therefore not be fully assessed. The available information was insufficient to classify the email as malicious or definitively safe.

#### Evidence

**Email authentication results**

![Email authentication results](../Screenshots-Sanitized/02-Authentication-Results.png)

**Message header view limitation**

![Message header view limitation](../Screenshots-Sanitized/P03-02-Email-Header-View-Limitation.png)

#### Investigation limitation

The plain-text message header could not be retrieved through the available header view. This prevented further analysis of the complete message header and its authentication details.

### 1.3 Live Mail-Flow Validation

A live mail-flow test was attempted using the lab administrator account to check how Microsoft Defender captured and displayed a test message.

#### Test results

| Investigation area | Result |
|---|---|
| Test activity | Email attempted from the lab administrator account |
| Defender visibility | Message captured in Defender Explorer |
| Delivery status | Failed |
| Delivery action | Blocked |
| Threat classification | None |
| DMARC | None |
| DKIM | None |
| SPF | Not provided |
| URLs | None |
| Attachments | None |
| Delivery failure reason | Recipient mailbox unavailable |

#### Analyst assessment

Microsoft Defender Explorer captured the attempted test message. However, delivery failed because the recipient mailbox was unavailable, and the delivery action was recorded as Blocked.

No threat classification, URLs or attachments were identified in the available details. The authentication fields did not provide successful authentication results.

This test demonstrates that the attempted message was visible in Defender Explorer even though delivery did not succeed.

**Important:** This was a live mail-flow validation test. The delivery failure should not be interpreted as a phishing detection or evidence of a malicious email.

#### Evidence

**Live mail-flow test – Defender message details**

![Live mail-flow Defender details](../Screenshots-Sanitized/P03-Live-Mail-Flow-Defender-Details.png)

**Live mail-flow test – Delivery failure**

![Live mail-flow delivery failure](../Screenshots-Sanitized/P03-Live-Mail-Flow-Delivery-Failure.png)

### 1.4 Live Validation Summary

| Practical investigation | Main findings |
|---|---|
| Microsoft PIM Digest | Delivered; SPF, DKIM and DMARC passed; 11 URLs returned `Threat: None`; no attachments |
| Tailspin Toys Proposal Review + Lunch | Delivered to Deleted Items; no threat classification displayed; authentication information incomplete; no URLs or attachments |
| Live mail-flow test | Message captured in Defender Explorer; delivery blocked because the recipient mailbox was unavailable |

These practical investigations demonstrate how a SOC analyst can review message delivery, authentication information, URL and attachment details, and mail-flow outcomes in Microsoft Defender XDR.

**Evidence distinction:** The results in this section come from live lab investigations. They are not evidence about the synthetic suspicious invoice messages in the incident investigation that follows.

---

## 2. Synthetic Incident – Investigation Overview

**Case reference:** SOC-261021-03  
**Organisation:** FinRetail Global  
**Investigation date:** 21 October 2026  
**Investigation window:** 00:00–00:45 UTC  
**Investigation source:** Supplied synthetic evidence

The investigation examined a reported invoice email to determine whether it was legitimate or malicious, identify affected recipients, review user interactions and assess whether there was evidence of account compromise.

The incident analysis in this section is based on the supplied synthetic evidence pack, not events observed in the live Microsoft 365 lab.

## 3. Message Identification and Correlation

Two invoice messages were examined:

| Message | Network Message ID | Finding |
|---|---|---|
| Invoice NW-4820 | `8c4b9d20-01d0-4c78-8c46-354bb2c7a022` | Legitimate supplier invoice |
| Invoice NW-4821 | `8c4b9d20-01d0-4c78-8c46-354bb2c7a021` | Suspicious phishing invoice |

The Network Message ID was used to correlate recipient records and distinguish the messages from other emails with similar subjects.

The suspicious invoice NW-4821 was delivered to Maya Perera and Liam Chen. Both records contained the same Network Message ID, indicating that they received copies of the same message.

## 4. Email Header and Authentication Analysis

The legitimate invoice NW-4820 used the approved supplier domain `northwind-supply.example`.

Its SPF, DKIM and DMARC results passed and aligned with the visible sender domain.

The suspicious invoice NW-4821 showed inconsistencies:

- The visible From address used `northwind-billing.example`.
- The Return-Path used `relay-promo.example`.
- SPF and DKIM passed for the relay domain.
- DMARC failed for the visible From domain.

The authentication results did not establish alignment between the sending domain and the visible From domain. This was a significant indicator of suspicious email activity.

The suspicious message therefore could not be treated as an authenticated communication from the approved supplier domain.

## 5. Subject Collision Analysis

An internal training email sent to Liam Chen had the same invoice subject, `Invoice NW-4821`.

However, it had a different sender and a different Network Message ID.

The internal training email was therefore treated as a separate message rather than being incorrectly grouped with the suspicious invoice.

This demonstrates why subject lines alone are not sufficient for email investigation. Message identifiers and sender information are important for accurate correlation.

## 6. URL Click Analysis

The supplied URL click evidence showed:

- Maya Perera clicked the suspicious NW-4821 URL. The navigation was blocked.
- Ava Morgan clicked the legitimate supplier URL associated with NW-4820. The click was allowed.
- Liam Chen clicked a URL in the internal training email, not the suspicious invoice.

No matching suspicious-message click record was supplied for Liam. This is a telemetry limitation and does not prove that he did not interact with the suspicious message.

A blocked URL click does not establish that an account was compromised. It records that the navigation was blocked in the available managed Outlook client telemetry.

## 7. Sign-in Analysis

The sign-in evidence showed:

- Maya Perera had a successful sign-in with MFA from a known managed device.
- A later sign-in attempt from an unrecognised source failed password validation.
- Liam Chen had a successful sign-in with MFA from a known managed device.

No successful sign-in from the unrecognised source was supplied.

The failed sign-in requires further identity investigation, but it does not establish successful unauthorised access or credential compromise.

Additional identity and session evidence would be required to assess whether any account activity was associated with the suspicious email.

## 8. Post-delivery Remediation

The supplied post-delivery evidence recorded that Maya's suspicious NW-4821 message was moved to quarantine through Zero-hour Auto Purge (ZAP).

Liam's suspicious message remained in the Inbox in the latest supplied message record. It therefore requires further containment.

Ava's suspicious follow-up message was recorded as blocked and quarantined. This was a separate message from the legitimate NW-4820 invoice.

## 9. Final Findings and Disposition

| Finding | Disposition |
|---|---|
| Invoice NW-4820 | Legitimate supplier invoice |
| Invoice NW-4821 | Phishing |
| Internal training email | Separate legitimate training message |
| Maya's blocked URL interaction | Blocked navigation recorded |
| Maya's failed sign-in | Requires further identity investigation |
| Successful account compromise | Not established by the supplied evidence |

The phishing classification is supported by the sender-domain inconsistencies, authentication misalignment, supplied Defender phishing verdict and post-delivery remediation evidence.

The evidence does not establish that either Maya's or Liam's account was successfully compromised.

## 10. Evidence Limitations

The synthetic incident investigation was based on the supplied evidence. The following limitations were identified:

- No matching suspicious-message click record was supplied for Liam.
- Click evidence covered managed Outlook clients only.
- Browser history, unmanaged-client telemetry, mailbox audit records and session data were not furnished.
- A failed sign-in was recorded for Maya, but no successful sign-in from the unrecognised source was supplied.
- The available evidence did not establish credential entry or successful account compromise.

These limitations should remain visible in the investigation record and SOC handover. Further evidence would be required before making a conclusion about successful account compromise or the full extent of user interaction.

## 11. Conclusion

Invoice NW-4821 was identified as a phishing message with high confidence based on sender-domain inconsistencies, authentication misalignment, the supplied Defender verdict and remediation evidence.

The investigation supports containment of Liam's remaining suspicious message and further identity investigation for Maya's failed sign-in.

There is insufficient evidence to conclude that either account was successfully compromised. Additional identity, mailbox and session evidence would be required to assess potential account exposure.
