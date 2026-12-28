---
title: "Anthropic's OSS Scanner has sent 85,077 reports, and adds GitHub advisories and severity cutoffs"
description: "Two months after launch, 594 open-source projects have enrolled and maintainers have patched 25% of reported issues. New options include private GitHub Security Advisories, severity cutoffs and dependency risk alerts."
pubDate: 2026-12-22
category: claude
type: news
tags: [Anthropic, Claude, OSS Scanner, Security, Open source]
source: https://www.anthropic.com/research/oss-scanner-dec-2026
draft: false
importance: medium
---

Anthropic published early results from OSS Scanner, its free, opt-in tool that finds vulnerabilities in open-source projects and suggests patches. It also announced new features.

**Results as of December 15**

- 594 projects have enrolled, and maintainers have patched 21,337 reported issues.
- Of 85,077 reports sent, 25% have been patched. Of the 12,253 rated high or critical, 36% have been patched.
- The median time to fix is 6.6 days, or 4.7 days for high and critical findings. These figures cover all patches so far.
- On the same test codebases, the December version returned 734 findings, against 369 at launch.

**Accuracy and patches**

- Outside experts judged that 99 of 100 sampled high and critical findings met Anthropic's disclosure bar. The figures were 94% for medium and 76% for low severity.
- Severity ratings matched the experts' in 78% of confirmed findings. Overrated severity was the most common maintainer complaint.
- 84% of reports included at least one patch vetted by a second Claude agent.
- Among merged fixes, maintainers used the patch as is 17% of the time, lightly modified it 49% of the time, and overhauled it or wrote their own 34% of the time.

Anthropic notes that opt-in projects may be more likely to act on reports, and that maintainers may write their own fixes for harder bugs, so comparisons have confounding factors.

**New features**

- Findings can arrive as individual private GitHub Security Advisories.
- Projects can set a minimum severity.
- Optional guideline files control report style and patch scope.
- Anthropic is starting to notify projects of major security issues in dependencies, for now on an ad hoc basis.
- Maintainers are told when a scan finds nothing.

Advisory reports, severity cutoffs and guidelines are enabled through a pull request updating the project's `project.yaml`. Anthropic may pause scans until most reported issues are addressed.

**Cost**

Anthropic estimates $8.7 million in API usage so far, which it has covered. It puts the average at $79 per report, or $550 when counting only high and critical findings.
