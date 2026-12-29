# Investigation Findings

## 1. Live Email Investigation – Attachment and Security Review

This section records findings from the controlled live email investigation performed in Microsoft Defender XDR. These results are separate from the synthetic suspicious invoice investigation documented in the following sections.

### 1.1 Attachment Investigation

- **Attachment status:** No attachments.
- **Finding:** Microsoft Defender did not identify any attachments in the investigated email.
- **Security significance:** No email attachments were present for further investigation or attachment scanning.

### 1.2 Authentication Results

The email authentication section in Microsoft Defender displayed:

| Authentication check | Result displayed |
|---|---|
| DMARC | None |
| DKIM | None |
| SPF | Not displayed |
| Composite authentication | Not displayed |

**Finding:** Authentication could not be verified from the available Microsoft Defender details. No conclusion about sender authenticity can be made from these results alone.

**Evidence limitation:** The displayed results do not confirm that authentication checks passed or failed. Further investigation would require access to the original message headers or additional authentication details.

### 1.2 Live Email Investigation Summary

| Investigation area | Finding |
|---|---|
| Email delivery | Delivered |
| Email authentication | SPF, DKIM and DMARC passed |
| URL investigation | 11 URLs identified; all returned `Threat: None` |
| Attachment investigation | No attachments identified |

The controlled live investigation demonstrates how a SOC analyst reviews email delivery, authentication results, URLs and attachments in Microsoft Defender XDR.

**Evidence note:** These findings relate only to the controlled live lab email. They must not be interpreted as findings from the synthetic suspicious invoice incident.

---

## 2. Synthetic Incident – Investigation Overview

**Case reference:** SOC-261021-03  
**Organisation:** FinRetail Global  
**Investigation date:** 21 October 2026  
**Investigation window:** 00:00–00:45 UTC  
**Investigation source:** Supplied synthetic evidence

The investigation examined a reported invoice email to determine whether it was legitimate or malicious, identify affected recipients, review user interactions and assess whether there was evidence of account compromise.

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

A blocked URL click does not establish that an account was compromised.

## 7. Sign-in Analysis

The sign-in evidence showed:

- Maya Perera had a successful sign-in with MFA from a known managed device.
- A later sign-in attempt from an unrecognised source failed password validation.
- Liam Chen had a successful sign-in with MFA from a known managed device.

No successful sign-in from the unrecognised source was supplied.

The failed sign-in requires further identity investigation, but it does not establish successful unauthorised access or credential compromise.

## 8. Post-delivery Remediation

The supplied post-delivery evidence recorded that Maya's suspicious NW-4821 message was moved to quarantine through Zero-hour Auto Purge (ZAP).

Liam's suspicious message remained in the Inbox in the latest supplied message record. It therefore requires further containment.

Ava's suspicious follow-up message was recorded as blocked and quarantined.

## 9. Final Findings and Disposition

| Finding | Disposition | Confidence |
|---|---|---|
| Invoice NW-4820 | Legitimate | High |
| Invoice NW-4821 | Phishing | High |
| Internal training email | Separate legitimate training message | High |
| Maya's blocked URL interaction | Blocked navigation recorded | High |
| Maya's failed sign-in | Requires identity investigation | Medium |
| Successful account compromise | Not established by supplied evidence | High |

## 10. Evidence Limitations

The synthetic incident investigation was based on the supplied evidence. The following limitations were identified:

- No matching suspicious-message click record was supplied for Liam.
- A failed sign-in was recorded for Maya, but no successful sign-in from the unrecognised source was supplied.
- The available evidence did not establish credential entry or successful account compromise.

These limitations should remain visible in the investigation record and SOC handover.

## 11. Conclusion

Invoice NW-4821 was identified as a phishing message with high confidence based on sender-domain inconsistencies, authentication misalignment and the supplied Defender verdict and remediation evidence.

The investigation supports containment of Liam's remaining suspicious message and further identity investigation for Maya's failed sign-in.

There is insufficient evidence to conclude that either account was successfully compromised.
