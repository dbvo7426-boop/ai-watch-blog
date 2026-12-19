---
title: "Google introduces Gemini Titanium, a frontier cyber defense model for approved partners"
description: "Gemini Titanium targets vulnerability discovery, patching, reverse engineering and security operations. It is limited to a new Fairwind Beacon tier and priced at $6 per million input tokens and $30 per million output tokens."
pubDate: 2026-12-16
category: gemini
type: news
tags: [Google, Gemini Titanium, Cybersecurity, Fairwind, CodeMender, Pricing]
source: https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/
importance: high
---

Google introduced Gemini Titanium, a frontier model for defensive cybersecurity. It is available only to approved partners through Fairwind Beacon, a new tier in the Fairwind Program with stricter vetting and security controls than the core Fairwind tier.

**Designed for seven areas**

Vulnerability discovery, exploitation, penetration testing, patching, malware reverse engineering, security operations support and AI red teaming. Google says reverse engineering, enterprise security operations and AI red teaming had not previously been trained into Gemini models.

**Reported results (from Google and partners; most are not independently verified)**

- Chrome with CodeMender: 5x more verified vulnerabilities than competing models in its class, including 140 previously unknown ones; its patches were rated higher quality than other leading models' in over 97% of cases.
- Wiz Red Agent: a previously unknown route to unauthenticated cloud access in 15 minutes, where earlier agent runs totaling 370+ hours found no critical findings.
- Mandiant: about 99.05% of a standalone program rebuilt byte-for-byte versus under 1% for a prior cyber model; on a 9-computer test network with 37 vulnerabilities, all known privilege escalation paths found in under two hours.
- Google Security Operations: 85.2% on real customer alert benchmarks and 79.9% on simulated root-cause analysis, over 2.3x faster than the prior top scorer.
- Early testing: five researchers or groups had 48 hours of access and reported more than 100 zero-day vulnerabilities, now in responsible disclosure.

**Benchmarks**

- SEC-bench Pro 92.2% pass@1; SRE-Bench 99.2% success rate
- ExploitBench PLUS 63.5% successful Chrome arbitrary code executions; ExploitBench V8 100%
- WebExploitBench v1.2: 14.6 points above Gemini 4 Neon
- PostExploitBench: top of the public leaderboard with 40% fewer tool calls than Neon
- AI red teaming: 65.3% attack success on prompt injection and 58.4% on cyber jailbreaking

**Safety**

Gray Swan Indirect Prompt Injection Benchmark 1.0 shows a 0.0% attack success rate. On version 2.0 it is 0.3% at 15 attempts versus 2.3% for Neon. CBRN and anti-distillation protections stay on, while cyber-misuse controls can be configured for authorized testing in Fairwind Beacon.

**Availability**

- Currently limited to select Fairwind Beacon partners and critical infrastructure customers via API and CodeMender. Google says more partners, government agencies and critical infrastructure providers will get access through Gemini for business via API over time, with CodeMender availability expected in the coming weeks.
- Pricing: $6 per million input tokens and $30 per million output tokens.
- Fairwind Beacon is for approved critical infrastructure operators, allied governments and authorized red-team and security research providers. Organizations can apply via the Fairwind Program site or their Google Cloud account team.
- Wiz is integrating Titanium into Red Agent, including its Scan for Good program. Wider access timing was not disclosed.
