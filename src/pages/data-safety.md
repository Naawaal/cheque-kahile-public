---
layout: ../layouts/ProseLayout.astro
title: Data Safety Summary
description: Summary of data collection and security practices for Cheque Kahile.
updated: 2026-12-18
---

This summary mirrors the declarations used for app store Data Safety listings.

| Category | Collected by Developer? | Shared with Third Parties? | Details |
|---|---|---|---|
| Financial info (cheque amounts, dates) | No | No | Stored encrypted locally on device only |
| Photos (cheque images) | No | No | Processed on-device by default |
| Contacts / phone numbers | No | No | Used locally only when you open a reminder message |
| Crash or analytics telemetry | No | No | No third-party ad or analytics SDKs |

## Security Practices
- **Data encrypted in local storage:** Cheque records are stored in an encrypted database on your device.
- **No account required:** Core features work fully offline without creating an account.
- **User-initiated actions only:** Outgoing reminder messages (such as WhatsApp) open only when you explicitly tap to send them.
