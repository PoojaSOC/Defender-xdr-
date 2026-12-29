# Microsoft Defender XDR – Suspicious Invoice Investigation

## 1. Business Context

FinRetail Global identified a suspicious invoice email reported by an employee in Accounts Payable. The message appeared to relate to an expected supplier invoice but contained inconsistencies in the sender information and email authentication results.

The investigation aimed to determine which messages were associated with the incident, identify affected recipients, assess potential user exposure and recommend appropriate security response actions.

**Case reference:** SOC-261021-03  
**Investigation date:** 21 October 2026  
**Investigation window:** 00:00–00:45 UTC  
**Environment:** Microsoft Defender XDR and Microsoft 365 E5

## 2. Lab Scope

This project used two separate evidence sources.

### Live Lab Observations

Practical activities were performed in a Microsoft 365 E5 environment with Microsoft Defender for Office 365 Plan 2 availability.

Activities included:

- Verifying Defender for Office 365 licensing and pilot mailbox availability.
- Reviewing Safe Links protection configuration.
- Sending and investigating controlled test emails.
- Reviewing available message details, URL information and threat classifications in Microsoft Defender Explorer.
- Recording test results and available telemetry limitations.

**Defender for Office 365 Plan 2 licence verification**

![Defender for Office 365 Plan 2 licence](Screenshots-Sanitized/P03-01-Defender-Office-365-Plan-2-Licence.png)

**Safe Links protection configuration**

![Safe Links protection enabled](Screenshots-Sanitized/P03-05-Safe-Links-Built-In-Protection-Enabled.png)

**Defender email investigation details**

![Defender email investigation](Screenshots-Sanitized/P03-04-Maya-Test-Email-Defender-Details-Redacted.png)

**Live mail-flow validation**

![Live mail-flow Defender details](Screenshots-Sanitized/P03-Live-Mail-Flow-Defender-Details.png)

Live tests used benign email content and safe URLs. They were not used to reproduce the synthetic phishing incident.

### Synthetic Investigation Data

The supplied synthetic evidence pack was used to investigate the invoice incident.

It included:

- User case intake and evidence coverage notes.
- Suspicious and legitimate message-header excerpts.
- Recipient-level message delivery records.
- URL click observations.
- Post-delivery remediation events.
- Exchange Online sign-in observations.

The synthetic evidence represents the investigation scenario and is kept separate from observations made in the live Microsoft 365 environment.

## 3. Project Investigation Workflow

The project included two separate evidence activities: practical testing in a live Microsoft 365 lab and investigation of the supplied synthetic invoice incident.

```mermaid
flowchart TD
    A["Project 03: Microsoft Defender XDR"]

    A --> B["Live Microsoft 365 Lab"]
    A --> C["Synthetic Invoice Investigation"]

    B --> D["Pilot Mailboxes and Safe Links"]
    D --> E["Controlled Email Testing"]
    E --> F["Defender Explorer Review"]
    F --> G["Authentication, Headers, URLs and Attachments"]

    C --> H["Suspicious Invoice NW-4821"]
    H --> I["Message and Recipient Analysis"]
    I --> J["URL Click and Sign-in Evidence"]
    J --> K["ZAP and Quarantine Review"]
    K --> L["Phishing Confirmed"]

    G --> M["Validation and Documentation"]
    L --> M
    M --> N["SOC Handover and Follow-up Actions"]
```

## 3. Investigation Findings

The investigation identified four relevant message records involving three recipients.

### Message classification

- **NW-4820:** Legitimate Northwind supplier invoice delivered to Ava Morgan.
- **NW-4821:** Suspicious invoice classified as phishing and delivered to Maya Perera and Liam Chen.
- **Internal training message:** Used the same subject, Invoice NW-4821, but had a different message identifier and was classified as non-threat.
- **NW-4821 follow-up:** A separate suspicious follow-up message addressed to Ava Morgan. It was blocked and remained in quarantine.

### Email authentication

The suspicious NW-4821 message used a visible sender domain that differed from its envelope sender and authentication domains.

SPF and DKIM passed for the relay-promo.example domain, while DMARC failed for the visible northwind-billing.example sender domain.

The authentication results therefore did not establish that the message was authorised by the approved Northwind supplier domain.

The legitimate NW-4820 comparison message passed SPF, DKIM and DMARC for northwind-supply.example.

## 4. Case Disposition

**Final disposition:** Phishing confirmed in the supplied synthetic investigation evidence.  
**Confidence:** High for the phishing classification. Successful account compromise was not established.

Key findings:

- Maya Perera's suspicious NW-4821 message was initially delivered to the Inbox and subsequently moved to quarantine through Zero-hour Auto Purge (ZAP).
- Maya's recorded URL interaction was blocked in the managed Outlook client.
- A failed Exchange Online sign-in from an unrecognised source was observed for Maya and requires further identity investigation.
- Liam Chen's suspicious NW-4821 message remained in the Inbox and requires containment.
- Liam's separate internal training message was distinguished using its message identifier and sender information.
- Ava Morgan's legitimate NW-4820 invoice was distinguished from the suspicious NW-4821 follow-up message.
- Ava's suspicious follow-up message was blocked and remained in quarantine.
- The supplied evidence did not confirm credential entry or successful account compromise.

## 5. Key Response Decisions

1. Recommend quarantining or removing Liam's remaining suspicious NW-4821 message.
2. Review Maya's failed sign-in with the identity security team and assess relevant authentication and session evidence.
3. Confirm the legitimate NW-4820 invoice with Procurement through an established communication channel.
4. Verify that Ava's suspicious follow-up remains contained.
5. Preserve relevant message, click, authentication and remediation evidence.
6. Request additional telemetry where the supplied evidence does not establish user or account activity conclusively.


## 6. Evidence Integrity

This project distinguishes live lab observations from supplied synthetic investigation data.

Synthetic incident events are not presented as events observed in the live Microsoft 365 tenant.

The supplied evidence pack has limitations. Click observations cover managed Outlook clients only. Browser history, unmanaged-client telemetry, mailbox audit records and session data were not furnished.

Screenshots and evidence uploaded publicly must be reviewed and sanitised to remove real tenant names, account addresses, identifiers, network information and secrets. Synthetic case identifiers and domains may be retained for analysis.

Each screenshot should have a descriptive caption explaining what it verifies.

## 7. Conclusion

The investigation identified NW-4821 and its related follow-up as phishing messages within the supplied synthetic evidence. The evidence supported containment of remaining suspicious messages and further identity investigation.

The available observations did not establish successful account compromise. Additional identity and session evidence would be required to determine whether the failed sign-in was associated with any broader account exposure.

This project demonstrates practical use of Microsoft Defender XDR investigation capabilities, email authentication analysis, recipient impact assessment, evidence validation and SOC handover documentation.
