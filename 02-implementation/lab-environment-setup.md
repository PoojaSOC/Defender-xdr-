# Lab Environment Setup

## 1. Environment Overview

A Microsoft 365 lab environment was used to practise email security investigation and protection using Microsoft Defender.

The environment was configured for controlled testing with authorised pilot mailboxes and benign test emails.

## 2. Microsoft 365 and Defender

| Component | Configuration or observation |
|---|---|
| Microsoft 365 licence | Microsoft 365 E5 |
| Security platform | Microsoft Defender XDR |
| Email security | Microsoft Defender for Office 365 Plan 2 |
| Email investigation | Microsoft Defender Explorer |
| URL protection | Safe Links |
| Test environment | Microsoft 365 pilot environment |

The Defender for Office 365 Plan 2 licence was verified in the lab.

## 3. Pilot Group and Mailboxes

A pilot security group named `SG-FR-P03-Finance-Pilot` was created for the practical activities.

Three test mailboxes were prepared:

| Pilot user | Purpose |
|---|---|
| Maya Perera | Test mailbox for email investigation |
| Liam Chen | Test mailbox for email sending and investigation |
| Ava Morgan | Recipient mailbox for controlled email testing |

Mailbox availability and access were checked before testing.

## 4. Safe Links Configuration

Safe Links Built-in protection was reviewed in the Microsoft Defender environment.

The built-in protection setting was observed as enabled.

Controlled tests used harmless URLs to review email delivery, URL extraction and available Defender investigation information.

## 5. Lab Activities

The following activities were completed:

1. Verified the Microsoft 365 E5 and Defender for Office 365 Plan 2 licensing.
2. Created the pilot security group and prepared the test mailboxes.
3. Confirmed mailbox access through Outlook.
4. Reviewed Safe Links Built-in protection.
5. Sent controlled test emails between pilot mailboxes.
6. Examined available message details and URL information in Microsoft Defender Explorer.
7. Recorded the results and limitations of the live tests.

## 6. Security and Privacy

Testing was restricted to authorised pilot accounts and benign email content.

No real phishing payloads, credential collection or malicious attachments were used.

Real tenant identifiers, account addresses and other sensitive environment details must be removed before publishing screenshots or configuration evidence.

## 7. Evidence Source

This document describes the live Microsoft 365 lab setup and practical observations.

It does not describe the synthetic invoice incident. That investigation is documented separately under `01-investigation/`.
