# Project Evidence

## 1. Purpose

This folder contains sanitised screenshots and supporting evidence from the Microsoft Defender XDR practical investigation.

The evidence demonstrates the live Microsoft 365 lab configuration, controlled email tests and available Defender investigation observations.

The supplied synthetic invoice investigation evidence is documented separately in `01-investigation/`.

## 2. Live Lab Evidence

| Evidence file | What it verifies |
|---|---|
| `P03-01-Defender-Office-365-Plan-2-Licence.png` | Microsoft Defender for Office 365 Plan 2 licence availability |
| `P03-02-Maya-Outlook-Mailbox-Verified.png` | Maya's pilot mailbox access |
| `P03-03-Maya-Test-Email-Received.png` | Successful delivery of a controlled test email |
| `P03-04-Maya-Test-Email-Defender-Details-Redacted.png` | Available Defender Explorer message details |
| `P03-05-Safe-Links-Built-In-Protection-Enabled.png` | Safe Links Built-in protection observed as enabled |
| `P03-08-Liam-Outlook-Mailbox-Verified.png` | Liam's pilot mailbox access |
| `P03-09-Ava-Safe-Links-Test-Defender-Details.png` | Defender Explorer details for Ava's controlled test email |
| `P03-Live-Mail-Flow-Delivery-Failure.png` | Initial external mail-flow test failure due to unavailable recipient mailbox |

## 3. Synthetic Investigation Evidence

The supplied synthetic evidence was used to analyse the invoice incident.

Supporting evidence included:

- Case intake and coverage notes.
- Reported and legitimate invoice email headers.
- Message evidence records.
- URL click evidence.
- Post-delivery remediation events.
- Sign-in evidence.

These records are analysed in the `01-investigation/` folder.

## 4. Evidence Captions and Integrity

Each uploaded screenshot should have a clear filename and caption explaining what it verifies.

Only reviewed and sanitised screenshots should be uploaded publicly.

Before uploading, check that screenshots do not expose:

- Real tenant names or tenant identifiers.
- Real user or account email addresses.
- Real network identifiers or IP addresses.
- Passwords, access keys, tokens or other secrets.

The fictional identifiers and domains supplied in the synthetic case evidence may be retained.

## 5. Live Test Limitations

The controlled live tests used benign email content and safe URLs.

URL click telemetry was not visible in the reviewed Explorer records. One test email was received in Outlook but its matching Explorer record was not visible.

The initial external mail-flow test failed because the recipient mailbox was unavailable.

These limitations are documented in `03-validation/validation-results.md`.

## 6. Evidence Source Separation

Live screenshots demonstrate activities performed in the Microsoft 365 lab.

Synthetic case records support the invoice investigation findings.

Neither source should be presented as evidence of events from the other environment.
