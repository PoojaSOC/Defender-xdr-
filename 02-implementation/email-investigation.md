# Email Investigation Using Microsoft Defender Explorer

## 1. Objective

The objective of these practical exercises was to investigate email activity using Microsoft Defender Explorer, review message details, examine authentication results, inspect URLs and attachments, and understand the available email threat protection telemetry.

Testing was conducted using authorised pilot mailboxes and benign emails in a Microsoft 365 lab environment.

## 2. Investigation Environment

| Component | Details |
|---|---|
| Platform | Microsoft Defender XDR |
| Email security | Microsoft Defender for Office 365 Plan 2 |
| Investigation tool | Microsoft Defender Explorer |
| URL protection | Safe Links |
| Pilot test accounts | Maya Perera, Liam Chen and Ava Morgan |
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

## 4. Practical Investigation – Microsoft Security Weekly PIM Digest

A separate investigation was performed using a Microsoft Security weekly PIM digest email in Microsoft Defender Explorer.

This exercise provided additional practice in reviewing email authentication, message headers, URLs and attachments.

### Investigation details

| Item | Observed details |
|---|---|
| Email | Microsoft Security weekly PIM digest |
| Recipient | Authorised lab administrator mailbox (address redacted) |
| Date received | 26 December 2026 |
| Time received | 4:01 PM |
| Platform | Microsoft Defender XDR |
| Investigation area | Email & collaboration – Explorer |

### Email delivery and authentication

The following results were displayed in Defender Explorer:

| Check | Observed result |
|---|---|
| Delivery action | Delivered |
| Directionality | Inbound |
| SPF | Pass |
| DKIM | Pass |
| DMARC | Pass |
| Composite authentication | Pass |
| Threat classification | None displayed |

The email message headers were also reviewed to examine message routing information and transport details.

**Microsoft Security PIM Digest – email message header review**

![Email message header review](../Screenshots-Sanitized/Live-01-Email-Message-Header.png)

### URL investigation

The URL list was opened through the email details panel and exported to CSV.

The investigation identified:

- Total URLs: 11
- URLs displaying a threat classification: None
- All 11 URLs showed `Threat: None`.
- The URLs included Microsoft documentation, Azure portal, Microsoft image resources and social media links.

**Exported URL evidence:** `evidence/Live-02-Email-URLs.csv`

A threat value of `None` means Defender did not display a threat classification for the URL during this investigation. It does not independently guarantee that the URL is safe.

### Attachment investigation

The Attachments section displayed **No Attachments**.

No attachments were identified in the reviewed email.

### Historical date limitation

The Defender Explorer environment did not allow selection of the October 2026 investigation dates. The available date range was limited to more recent email records.

Therefore, this PIM digest investigation was a separate practical exercise. It does not represent the October 2026 synthetic invoice incident.

## 5. Live Lab Observations

| Test | Observation | Result |
|---|---|---|
| Licence verification | Microsoft 365 E5 and Defender for Office 365 Plan 2 verified | Successful |
| Pilot mailbox access | Test mailboxes accessed through Outlook | Successful |
| Safe
