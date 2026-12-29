# Email Investigation Using Microsoft Defender Explorer

## 1. Objective

The objective of this practical exercise was to investigate email activity using Microsoft Defender Explorer, review message details, examine URL information and understand the available email threat protection telemetry.

Testing was conducted using authorised pilot mailboxes and benign test emails in a Microsoft 365 lab environment.

## 2. Investigation Environment

| Component | Details |
|---|---|
| Platform | Microsoft Defender XDR |
| Email security | Microsoft Defender for Office 365 Plan 2 |
| Investigation tool | Microsoft Defender Explorer |
| URL protection | Safe Links |
| Test accounts | Maya Perera, Liam Chen and Ava Morgan |
| Test content | Harmless test emails and safe URLs |

## 3. Investigation Procedure

### Step 1: Verify Email Security Configuration

The Microsoft 365 E5 licence and Microsoft Defender for Office 365 Plan 2 availability were checked.

The pilot mailboxes were prepared and access was verified through Outlook.

**Defender for Office 365 Plan 2 licence verification**

![Defender for Office 365 Plan 2 licence](../Screenshots-Sanitized/P03-01-Defender-Office-365-Plan-2-Licence.png)

### Step 2: Review Safe Links Protection

Safe Links Built-in protection was reviewed in the Microsoft Defender portal.

The configuration was observed as enabled.

**Safe Links Built-in protection configuration**

![Safe Links protection enabled](../Screenshots-Sanitized/P03-05-Safe-Links-Built-In-Protection-Enabled.png)

### Step 3: Send Controlled Test Emails

Benign test emails were sent between authorised pilot mailboxes.

A safe Microsoft URL was used to examine email delivery and available URL-related information.

No malicious attachments, phishing payloads or credential collection activities were used.

**Maya pilot mailbox verification**

![Maya Outlook mailbox verified](../Screenshots-Sanitized/P03-02-Maya-Outlook-Mailbox-Verified.png)

**Maya test email received**

![Maya test email received](../Screenshots-Sanitized/P03-03-Maya-Test-Email-Received.png)

**Liam pilot mailbox verification**

![Liam Outlook mailbox verified](../Screenshots-Sanitized/P03-08-Liam-Outlook-Mailbox-Verified.png)

### Step 4: Investigate Messages in Explorer

Microsoft Defender Explorer was used to review available message records.

The investigation included checking:

- Sender and recipient information.
- Email subject and delivery status.
- Threat classification.
- Message details.
- Extracted URLs and available URL threat information.

**Maya test email – Defender message details**

![Maya test email Defender details](../Screenshots-Sanitized/P03-04-Maya-Test-Email-Defender-Details-Redacted.png)

**Ava test email – Defender message details**

![Ava Safe Links test Defender details](../Screenshots-Sanitized/P03-09-Ava-Safe-Links-Test-Defender-Details.png)

### Step 5: Review URL Information

The extracted URL information was examined to determine whether URLs were available and whether Defender had assigned a threat classification.

For the controlled safe URL tests, the available URL threat information showed no threat classification.

**Maya Safe Links URL analysis**

![Maya Safe Links URL analysis](../Screenshots-Sanitized/P03-07-Maya-Safe-Links-URL-Analysis.png)

### Step 6: Review URL Click Telemetry

The URL clicks information was checked after the controlled tests.

Although test URLs were opened by users, corresponding URL click telemetry was not visible in the reviewed Explorer records.

Therefore, successful URL opening and the availability of click telemetry were documented as separate observations.

## 4. Live Lab Observations

| Test | Observation | Result |
|---|---|---|
| Licence verification | Microsoft 365 E5 and Defender for Office 365 Plan 2 verified | Successful |
| Pilot mailbox access | Test mailboxes accessed through Outlook | Successful |
| Safe Links configuration | Built-in protection observed as enabled | Verified |
| Maya test email | Test email delivered and message details reviewed | Observed |
| Ava test email | Test email delivered and Explorer record reviewed | Observed |
| Liam test email | Email delivered in Outlook, but matching Explorer record was not visible | Telemetry limitation |
| Safe URL analysis | Extracted URL showed no threat classification | Observed |
| URL click telemetry | Expected click records were not visible in reviewed records | Not confirmed |
| External mail-flow test | Initial delivery attempt failed because the recipient mailbox was unavailable | Unsuccessful |

## 5. Investigation Limitations

The live tests were controlled benign tests, not a reproduction of the synthetic phishing incident.

The following limitations were recorded:

- URL click telemetry was not visible for the reviewed safe URL tests.
- The Liam test email was received in Outlook, but a corresponding Explorer record was not visible.
- The initial external mail-flow attempt failed because the recipient mailbox was unavailable.
- A successful email delivery or URL opening does not by itself confirm that all expected Defender telemetry was generated.

These observations were recorded without assuming that the protection feature had failed.

## 6. Security Considerations

- Testing was restricted to authorised pilot mailboxes.
- Only harmless email content and safe URLs were used.
- No real phishing payloads or credential-harvesting activities were performed.
- Test results were recorded separately from the supplied synthetic incident evidence.

## 7. Conclusion

The practical exercise demonstrated how Microsoft Defender Explorer can be used to review email activity, message details, delivery information and extracted URL threat information.

Safe Links Built-in protection was observed as enabled. The controlled tests also highlighted the importance of validating telemetry availability rather than assuming that every email or URL interaction will produce a visible investigation record.

These live lab observations are separate from the synthetic invoice investigation documented in `01-investigation/`.
