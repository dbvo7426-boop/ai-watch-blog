---
title: "GitHub MCP server adds a tool to list Code Quality findings"
description: "The new list_code_quality_findings tool lets AI agents list and triage a repository's GitHub Code Quality findings without looking up finding numbers first."
pubDate: 2026-12-17
category: copilot
type: news
tags: [GitHub MCP Server, GitHub Code Quality, AI Agents]
source: https://blog.github.com/changelog/2026-12-17-list-github-code-quality-findings-with-the-github-mcp-server/
draft: false
importance: low
---

On December 17, 2026, GitHub added a `list_code_quality_findings` tool to the GitHub MCP server. AI agents can now find and triage GitHub Code Quality findings in a repository without you looking up finding numbers first.

## What agents can do

- List a repository's open or dismissed code quality findings.
- Sort findings from newest or oldest and page through the results.
- Pass a finding to the existing `get_code_quality_finding` tool for more detail before working on a fix.

## Requirements

- Enable the `code_quality` toolset in your GitHub MCP server configuration.
- GitHub Code Quality must be enabled for the repository, and you need access to view its findings.
- Code Quality is available on GitHub Team and GitHub Enterprise Cloud, not on GitHub Enterprise Server.
