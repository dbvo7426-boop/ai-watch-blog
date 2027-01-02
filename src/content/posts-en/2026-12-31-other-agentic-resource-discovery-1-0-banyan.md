---
title: "Agentic Resource Discovery reaches 1.0, alongside Banyan, a search service for public statistics"
description: "ARD 1.0 is a standard that lets AI agents search for MCP servers, skills and data in a common format. Banyan covers more than 125,000 variables from sources such as the SEC and the World Bank and works on Hugging Face without an API key."
pubDate: 2026-12-31
category: other
type: news
tags: [Hugging Face, Agents, MCP, Open Data]
source: https://huggingface.co/blog/agentic-resource-discovery
draft: false
importance: low
---

Agentic Resource Discovery (ARD), a standard for AI agents to find the tools and data they need while running, has reached version 1.0. It was announced on the Hugging Face blog, and Banyan, a data search service built on the standard, is now available on the site.

## What ARD 1.0 is

Instead of listing every capability an agent might need in a configuration file, ARD lets the agent search for it when needed. It covered MCP servers, skills and similar resources when introduced in June, and data can now be found the same way. Search services can also be linked together while keeping track of where each result came from.

## What Banyan does

- **Coverage**: more than 125,000 variables published by the US Securities and Exchange Commission (SEC), the World Bank, Eurostat, the US Census and others
- **How it works**: it does not copy the data itself. It returns a description of what a variable means, its units, caveats and how to retrieve it, and the agent then fetches live figures directly from the publisher
- **How to use it**: add `https://huggingface-banyan-search.hf.space/mcp` to an MCP client. No API key is required

## Results

In a test of 18 questions using public data, average time fell from 130.8 to 45.9 seconds and inference cost dropped by about half, with accuracy matching or improving on every model tested. These are the developers' own measurements.
