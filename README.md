# Microsoft Defender XDR – Suspicious Invoice Investigation

## 1. Business Context

FinRetail Global identified a suspicious invoice email reported by an employee. The email appeared to relate to an expected supplier invoice but contained inconsistencies in the sender information and email authentication results.

The objective of this investigation was to determine whether the reported invoice was malicious, identify affected recipients, review user exposure, and recommend appropriate security response actions.

**Case reference:** SOC-261021-03  
**Investigation date:** 21 October 2026  
**Environment:** Microsoft Defender XDR

## 2. Lab Scope

The project involved two evidence sources:

### Live Lab Observations

Practical activities were performed in a Microsoft 365 E5 environment with Microsoft Defender for Office 365 Plan 2.

Activities included:

- Verifying the Defender for Office 365 licence and pilot mailboxes.
- Configuring and reviewing Safe Links protection.
- Sending and investigating controlled test emails.
- Reviewing message details, URL information and available threat classifications in Microsoft Defender Explorer.
- Recording test results and telemetry limitations.

Live tests used benign email content and safe URLs. They were not used to reproduce the synthetic phishing incident.

### Synthetic Investigation Data

The supplied synthetic evidence was used to investigate the invoice incident. It included:

- Email headers and message records.
- Recipient and delivery information.
- URL click events.
- Post-delivery remediation events.
- Sign-in records.

Synthetic identifiers and domains are retained for the investigation analysis.

## 3. Investigation Findings

The investigation identified two invoice messages:

- **NW-4820:** Legitimate supplier invoice used as a comparison.
- **NW-4821:** Suspicious invoice classified as phishing with high confidence.

The suspicious message used sender information that did not align with its authentication results. The investigation also identified a separate internal training email with the same subject, which was distinguished using message identifiers and sender information.

## 4. Case Disposition

**Final disposition:** Phishing confirmed in the synthetic investigation evidence. No successful account compromise was established.

Key findings:

- Maya Perera's suspicious message was moved to quarantine through post-delivery remediation.
- Maya's interaction with the suspicious URL was recorded as blocked.
- A failed sign-in from an unrecognised source required further identity investigation.
- Liam Chen's suspicious message remained in the Inbox and required containment.
- Ava Morgan's legitimate invoice was distinguished from the suspicious follow-up message.
- No supplied evidence confirmed credential entry or successful compromise.

## 5. Key Response Decisions

1. Recommend quarantining or removing Liam's remaining suspicious message.
2. Review Maya's failed sign-in with the identity security team.
3. Confirm the legitimate invoice with Procurement through an established communication channel.
4. Retain the investigation evidence and document outstanding telemetry gaps.

## 6. Project Documentation

| Folder or file | Description |
|---|---|
| `investigation/` | Recipient impact, UTC timeline and investigation findings |
| `implementation/` | Live lab setup and email investigation activities |
| `validation/` | Validation checks, results and limitations |
| `soc-handover/` | SOC response recommendations and escalation decisions |
| `evidence/` | Sanitised screenshots, evidence excerpts and captions |

## 7. Evidence Integrity

This project distinguishes live lab observations from supplied synthetic investigation data. Synthetic incident events are not presented as events observed in the live Microsoft 365 tenant.

Screenshots and evidence uploaded publicly must be reviewed and sanitised to remove real tenant names, account addresses, identifiers, network information and secrets.

## 8. Conclusion

The investigation identified NW-4821 as a phishing message with high confidence. The available evidence supported email containment and further identity investigation, but did not establish successful account compromise.

The project demonstrates practical use of Microsoft Defender XDR investigation capabilities, email authentication analysis, recipient impact assessment, evidence validation and SOC handover documentation.
