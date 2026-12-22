---
title: "OpenAI introduces GPT-6.2 Cyber for select Daybreak Red customers"
description: "OpenAI's strongest model for finding exploits and patching bugs is offered to select Daybreak Red customers, including via Amazon Bedrock. GPT-6.3 Astra opens to all Daybreak Red customers with fewer refusals."
pubDate: 2026-12-21
category: chatgpt
type: news
tags: [OpenAI, GPT-6.2 Cyber, Daybreak, Cybersecurity]
source: https://openai.com/index/introducing-gpt-6-2-cyber/
draft: false
importance: medium
---

OpenAI introduced GPT-6.2 Cyber and cyber-critical models in Daybreak, its program for security teams. The page itself shows no explicit date; OpenAI's news listing dates it December 21, 2026.

**Access**
- GPT-6.2 Cyber, described as OpenAI's strongest model for finding exploits, patching the bugs and red-teaming its own patches, is available to select Daybreak Red customers, including through Amazon Bedrock.
- GPT-6.3 Astra is available to all Daybreak Red customers with fewer refusals, though it stays restricted for certain offensive security tasks.
- Daybreak Blue invitees can test GPT-6 Astra and GPT-6.1 Sol with fewer refusals. OpenAI plans to bring more of its latest models to Daybreak Blue.
- Binary scanning is in private preview with design partners. Daybreak for Cryptography is a pilot with an application form.

**Reported results (OpenAI)**
- ExploitBench Plus: GPT-6.2 Cyber reached arbitrary code execution in 82.7% of cases, against 63.5% for Gemini Titanium and 36.5% for Mythos 5.2, using over 5x fewer output tokens than the Gemini model.
- GPT-6.2 Cyber and GPT-6.3 Astra each produced working exploits in over 75% of ExploitGym attempts and over 90% of Binary ExploitBench attempts.
- RemoteExploitBench at max reasoning effort: GPT-6.2 Cyber completed 100% of tasks, GPT-6.3 Astra 0%.
- On ExploitGym at max effort, GPT-6.2 Cyber succeeded in 78.3% of attempts and 75.4% with protections such as ASLR and stack canaries, a drop of 2.9 points; GPT-6 Cyber dropped 13.7 points.
- OpenAI describes chaining six vulnerabilities into remote root access on a network security appliance, reported to the vendor through coordinated disclosure.

**Safeguards.** OpenAI cites tighter account security, better misuse monitoring, controls that block high-risk activity even for approved users, and better detection of fraudulent applications. Extra safeguards on cryptography and cryptanalysis tasks may also block legitimate research.

**What is not disclosed.** Pricing, the approval criteria, customer counts per program and details of the redacted vulnerabilities are not given. Full evaluation methods are deferred to the system card.
