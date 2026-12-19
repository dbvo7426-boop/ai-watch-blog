---
title: "OpenAI explains Intelligent UI, the format that lets ChatGPT answer with interfaces built for each question"
description: "The new response format combines Markdown, JavaScript and JSX with a server-side compiler, a sandboxed client runtime and native renderers. Codex helped cut the added CPU cost to a low single-digit percentage."
pubDate: 2026-12-18
category: chatgpt
type: news
tags: [OpenAI, ChatGPT, Intelligent UI, Codex, Engineering, Daybreak]
source: https://openai.com/index/how-we-built-intelligent-ui
draft: false
importance: medium
---

OpenAI described how it built Intelligent UI, a system that lets ChatGPT answer with a user interface designed for that answer, such as a side-by-side weather comparison or an interactive sunset simulator. The post says the change is among the largest to ChatGPT's response system since launch.

**Why a new format.** Markdown is text-only. Inline HTML was expressive, but slow to generate and, on mobile, had to run in a WebView, which sometimes crashed the apps when several were open and felt like a web page inside the chat. Prebuilt answer cards were fast and polished but broke down with small changes in the request, such as comparing two cities, and could not be built for every request. OpenAI wanted HTML's range, the cards' polish and the speed of everyday chat.

**The format.** The model writes Markdown, JavaScript and JSX built from a library of low-level components such as `box` and `text`, in an MDX-like style. OpenAI chose syntax the models already knew from pretraining. Every component looks good with no properties set, so the model needs fewer tokens and fewer decisions in a single streaming pass. JSX tags and Markdown are auto-closed so partial answers stream, and JavaScript sits in delimited blocks so a control can work before the rest of the answer arrives. For needs like 3D or Web Audio, the model can still write inline HTML styled with ChatGPT's shared styles.

**The stack**
- A server-side compiler turns the response into a JavaScript program and can start work such as image search as soon as a tag completes.
- A client runtime executes the program in an isolated sandbox, keeping component identity and state so, for example, a slider does not snap back while the answer streams.
- Platform-native renderers draw the interface; on mobile the components become native views.

**Security and performance**
- Because the runtime runs model-written code, OpenAI used Daybreak-enabled models for mass automated red-teaming, including attempts to send synthetic data to a decoy endpoint, and hardened against successful attempts until its most sophisticated models failed. It calls Intelligent UI one of its most tested codebases.
- In early load tests the new stack more than doubled server CPU use on every workload tried. Codex agents profiled parts of the stack in parallel, and engineers landed dozens of optimizations in a few days, cutting the incremental CPU cost to a low single-digit percentage by launch.

OpenAI says its product work is shifting from designing fixed interfaces to teaching models design and engineering principles. The post does not give rollout dates, plans or availability.
