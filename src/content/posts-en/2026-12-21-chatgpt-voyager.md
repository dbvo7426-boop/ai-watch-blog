---
title: "OpenAI launches Voyager, a partner program for GPT-Ada, its most capable model so far"
description: "Voyager gives a small group of companies and research organizations access to GPT-Ada in Codex, the API and partner platforms. OpenAI reports gains in chip design, kernels, robotics and forecasting."
pubDate: 2026-12-21
category: chatgpt
type: news
tags: [OpenAI, Voyager, GPT-Ada, Codex, Robotics, Chip Design]
source: https://openai.com/index/voyager
draft: false
importance: high
---

OpenAI announced OpenAI Voyager, a program that gives companies and research organizations access to its next major AI capabilities. It starts with a small group of partners. GPT-Ada is the first model offered through it, and customers will be able to use it in Codex, through the OpenAI API and on partner platforms. OpenAI says it also plans to bring many of these capabilities to its broadly available models. Pricing, the partner list and general availability dates are undisclosed.

**Results OpenAI reports**
- **Chip design:** Given a written specification, GPT-Ada designed a 64-bit out-of-order RISC-V CPU core from scratch (RV64GC) under a fixed chip-area limit. At maximum reasoning effort, 90% of designs met all three criteria, and the passing designs averaged an estimated 5.0x the throughput of the reference core, against 2.1x for GPT-6.3 Astra and 1.6x for GPT-6.2 Astra. On the chip design part of SemiAnalysis's GDPx benchmark it scored 37.1 in persistent mode, against 15.6 for Claude Fable 5.2.
- **Kernel optimization:** A team of agents using GPT-Ada raised GPT-6.3 Astra throughput in Codex by more than 30% at comparable latency. On Kimi K3.1-Pro, OpenAI says SemiAnalysis-validated benchmarks suggest the software could cut a $100 million hardware bill to as little as $28 million for the same traffic, depending on the target generation speed.
- **Robotics:** On OpenAI's internal 50-task benchmark, GPT-Ada beat earlier OpenAI models in simulation and on a real robot. In one demonstration a robot went from missing 12 of 59 piano notes to playing all 59 in under 20 minutes.
- **Engineering:** With Mazda, a candidate Voyager model found a design that cut simulated CX-5 drag by 9.3%. On the hardest problems in Diode's PCB Gym benchmark, GPT-Ada posted the highest score to date, more than double that of competing frontier models.
- **Forecasting:** In a backtest on 824 ForecastBench questions, a candidate model cut forecast error by 14.5% against the consensus of prediction markets and forecasting communities.
- **Software engineering:** An OpenAI engineer used about 70 GPT-Ada agents at a time over two days to build a JavaScript engine (jillclimb) in safe Rust. It reached a pass rate above 98% on 99,162 selected tests, using 4,157 words of prompts across 178 messages and producing more than 375,000 lines of code and tests.
- **Games and animation:** With the CRITTERZ team, GPT-Ada turned CRITTERZ Island into a playable Unreal Engine game. The model built the characters, animations, environment and mechanics, and only the music came from elsewhere.

**Safety.** OpenAI says GPT-Ada went through its full safety, security and alignment testing, including third-party evaluators. Under the Preparedness Framework it meets the Critical threshold for cybersecurity and the High thresholds for biological and chemical capabilities and for AI self-improvement, as GPT-6.3 Astra does. Access will be granted by use case, and the details are in the system card. Most figures here are OpenAI's own and come from its internal evaluations and a few third-party benchmarks.
