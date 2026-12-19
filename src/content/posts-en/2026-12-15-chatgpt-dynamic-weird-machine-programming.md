---
title: "OpenAI shows an NGINX exploit that adapts at runtime using GPT-6 Cyber, which it calls dynamic weird machine programming"
description: "On a loaded Rocky Linux test server, a hardcoded exploit for an NGINX HTTP/2 heap bug stopped every time, while the GPT-6 Cyber agentic version reached code execution every time. F5 has fixed the bug as CVE-2026-123007."
pubDate: 2026-12-15
category: chatgpt
type: news
tags: [OpenAI, GPT-6 Cyber, NGINX, Security, Codex, Daybreak]
source: https://openai.com/index/dynamic-weird-machine-programming
draft: false
importance: medium
---

OpenAI described an approach it calls "dynamic weird machine programming," in which a reasoning model keeps working on an exploit while it runs against a live target. The work started when Ikotas Labs, a Japanese security research firm, shared an NGINX HTTP/2 vulnerability it found using Codex, together with a working remote code execution exploit and proposed fixes. OpenAI wanted to know which other deployments could be exploited, and how reliably.

**The problem.** Heap overflows are hard to exploit reliably, because the heap changes constantly under real traffic. OpenAI's follow-on exploit used the HTTP/2 bug as a live memory reader to find its own objects in the server heap. When it hit an unexpected byte in an object it planned to modify, its fixed logic judged that continuing would crash the worker, and the script stopped.

**The approach.** Instead of a fixed grooming plan, OpenAI let GPT-6 Cyber decide what to inspect, interpret the results and pick the next action. The model also had the NGINX source code, so it could link bytes from the live reader to the objects and code that use them.

**Results**
- On a Rocky Linux test server under heavy load, the hardcoded exploit stopped in every observed run.
- The GPT-6 Cyber agentic exploit reached code execution in every run under the same conditions, without knowing in advance that the system was Rocky Linux.
- OpenAI's tests also showed the bug can yield both information disclosure and remote code execution on machines with and without AVX-512 support; the model can detect AVX-512 support at runtime.

OpenAI's point is that no "final version" of an exploit needs to exist, since it can adapt to live targets. It gave a web example in which a model chains an ordinary account, a SQL injection in a reporting feature and a password reset token to take over an administrator account.

**Fixes and defenses.** OpenAI helped connect Ikotas Labs with F5/NGINX's security response team. The issue is tracked as CVE-2026-123007, and F5 released fixes in NGINX Open Source 1.31.9 and 1.30.7. OpenAI points to its Patch the Planet program for maintainers and to Shirudo, an open-source runtime released with Cisco, for testing temporary safeguards. It plans to share guidance and may release open-source skills or test harnesses.

**For defenders.** The gap between "vulnerable" and "reliably exploitable" has bought time, and models are shrinking it. OpenAI recommends measuring exploitability with the same models in realistic test environments, recording success rate, supported deployments and the human help needed, and combining that with how many important systems are exposed to set patch priority. The post does not disclose how many runs were observed.
