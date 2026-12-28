---
title: "Google starts rolling out Gemini safeguards against breaking widely used cryptography"
description: "New guardrails on the Carbon and Neon models aim to stop Gemini being used to break common cryptographic schemes. Google will also make the ban more explicit in its Generative AI Prohibited Use Policy."
pubDate: 2026-12-27
category: gemini
type: news
tags: [Google, Gemini, Safety, Cryptography, Policy]
source: https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/
draft: false
importance: medium
---

Google DeepMind has started rolling out safeguards on its latest Gemini models, presently Carbon and Neon, intended to prevent their use for breaking widely used cryptographic schemes.

**What is restricted**

- Breaking widely used cryptographic schemes.
- Weakening the hardness assumptions underlying cryptography.
- Reducing the gap between computational complexity classes in ways that affect cryptography.

Google will also update its Generative AI Prohibited Use Policy to make it more explicit that using its models to reduce the security of widely used cryptography is prohibited.

**What stays available**

- Porting code to post-quantum cryptography and securing software with cryptographic libraries.
- Security reviews, rewriting parts of a system for stronger security, and defensive security operations.
- Educational and textbook study of cryptography and cryptanalysis algorithms.
- Generating and checking mathematical proofs, and broader math and science queries.

**Why now**

Google says AI use in cryptanalysis is rapidly accelerating the risk of breaking widely used cryptography. It cites a December 2 advisory from the NSA, CISA and the Office of the National Cyber Director urging faster migration to post-quantum encryption, and says it joined seven other AI labs and internet companies in pledging support.

Google expects the guardrails to affect a limited number of very specific requests, but acknowledges that unnecessary refusals can occur and says it is working to reduce them. The date of the policy update, a rollout completion date, the timing for other models and a measured false-positive rate are undisclosed.
