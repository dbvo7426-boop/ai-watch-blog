---
title: "CodeQL 2.27.5 and 2.27.6 add Rust deserialization detection, MCP input tracking and a JDK update"
description: "New releases add a Rust unsafe-deserialization query, MCP server input tracking in JS, TS and Python, wider language support and a bundled JDK update."
pubDate: 2026-12-04
category: copilot
type: news
tags: [CodeQL, Code Scanning, Application Security, Rust, MCP]
source: https://blog.github.com/changelog/2026-12-04-codeql-2-27-5-6-improves-precision-and-updates-bundled-jdk/
draft: false
importance: medium
---

GitHub has released CodeQL 2.27.5 and 2.27.6, the static analysis engine behind GitHub code scanning.

**CodeQL 2.27.5**

- Adds unsafe deserialization detection for Rust, with a new rust/unsafe-deserialization query.
- Tracks input to Model Context Protocol (MCP) servers in JavaScript, TypeScript and Python.
- Fewer false negatives in several Java and JavaScript queries, an update to the Python py/tarslip query, and broader cleartext detection in C/C++.

**CodeQL 2.27.6**

- Updates the bundled Temurin JDK to jdk-25.0.5.1+2 to mitigate Java4Shell (CVE-2026-114938).
- Disables HotSpot Base64 intrinsics when using the bundled JDK.

**Language support**

Coverage expands to Zod parsing in JavaScript and TypeScript, Reactor Mono<T> in Java and Kotlin, property patterns in C#, and certain Go maps functions.

**Deployment**

GitHub deploys the new versions automatically to github.com code scanning users. A future GitHub Enterprise Server 3.24 release will include them, and older GHES versions can upgrade CodeQL manually.
