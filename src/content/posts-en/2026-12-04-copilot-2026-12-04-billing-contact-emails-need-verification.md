---
title: "GitHub adds billing contact email verification for organizations and enterprises"
description: "Admins can now see whether each billing contact address is verified; billing emails keep being delivered either way."
pubDate: 2026-12-04
category: copilot
type: news
tags: [GitHub, Billing, Account Management, Security]
source: https://blog.github.com/changelog/2026-12-04-billing-contact-emails-need-verification/
importance: low
---

GitHub now offers billing email verification as an added safeguard for organizations and enterprise accounts. It confirms access to billing contact addresses and shows admins each contact verification status.

**Why**

Previously, billing contacts could not be verified, so anyone could list another company address as a billing contact. That created a risk of brand impersonation.

**How it works**

- Automatic verification: a personal email added on GitHub.com, or an EMU admin email that matches a verified email on an owner account for that organization or enterprise, is verified immediately.
- Unverified contacts: addresses that are not verified, such as shared aliases like ap@company.com, show an Unverified badge and still receive billing emails.
- Banner: the billing contacts page shows a banner when any contact is unverified, and admins can resend the verification email from there.
- Existing contacts: for contacts added before this release, select Resend verification. If the address matches a verified owner email, it is verified right away; otherwise the contact must verify through the email link.

Verification does not stop billing emails: they continue to be delivered regardless of status.

**Where to find it**

- Enterprise accounts: `{enterprise}/billing/contacts`
- Organizations: `settings/billing/subscriptions`

**Availability**

Available now on GitHub.com and GitHub Enterprise Cloud. Separate plan tiers are not described.
