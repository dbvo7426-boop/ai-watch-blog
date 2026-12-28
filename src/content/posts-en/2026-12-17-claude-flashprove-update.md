---
title: "Anthropic updates FlashProve, making proofs of AI model replies up to 30x faster to generate"
description: "The open-source research prototype can now hide a model's architecture, prove that safeguards ran, and handle up to 256k tokens. It has not had an independent security audit."
pubDate: 2026-12-17
category: claude
type: news
tags: [Anthropic, FlashProve, Cryptography, Zero-knowledge proofs, Open source]
source: https://www.anthropic.com/research/progress-on-flashprove
draft: false
importance: low
---

Anthropic released an update to FlashProve, an open-source research prototype that lets a provider attach a cryptographic proof that a model's replies are consistent with the model it committed to, without revealing its weights.

**What is new**

- **Speed:** up to 3,680 tokens per second per H100 on 1k-token requests, up from 110. Anthropic estimates the overhead at 3-5x the cost of vLLM's prefill. Verification takes 0.3-0.6 seconds on one CPU core at 1k tokens.
- **Architecture hiding:** the provider publishes only a class of architectures, not which one it uses. This was demonstrated with Llama 4 Maverick and NVIDIA's Nemotron 3 Super.
- **Proof of safeguards:** a provider can prove that safeguards ran on a request and reply.
- **Longer context:** up to 256k tokens, from about 1k. The architecture-hiding and bf16 variants reach 128k.
- **Original weights:** a proof-of-concept variant commits to bf16 weights without quantizing them.
- **Faster verifier:** a Rust verifier whose core logic is formally proven to accept only what the Lean verifier accepts. It can also run in a browser.

**Limits**

- A proof shows that a reply is close to what the committed model would produce, not that it matches token for token. In tests, replies from a 4-bit version of the same model generally passed on English text.
- Real traffic costs more. On synthetic loads, the fast variant took 6-16 times vLLM's serving time for chats and 160-190 times for long agent sessions.
- The protocol and implementation were largely designed and written by Claude under human direction. There has been no independent security audit.

Anthropic describes FlashProve as a research prototype. Any plan to use it in Claude products is undisclosed.
