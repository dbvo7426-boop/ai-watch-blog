---
title: "Targeted organization model rules for Copilot are closing down on January 12, 2027"
description: "GitHub is ending the preview of targeted organization model rules for Copilot Business and Enterprise and will migrate remaining rules on January 12, 2027."
pubDate: 2026-12-01
category: copilot
type: news
tags: [GitHub Copilot, Copilot Business, Copilot Enterprise, Model Policy, Deprecation]
source: https://blog.github.com/changelog/2026-12-01-deprecation-of-org-model-targeting-rules-preview/
draft: false
importance: medium
---

GitHub is closing the preview of targeted organization model rules for Copilot Business and Copilot Enterprise on github.com and GHE.com. Support ends on January 12, 2027.

**Key dates**

- **December 1, 2026:** Enterprises that do not already use targeted model rules can no longer start using them.
- **January 12, 2027:** GitHub migrates any remaining rules and removes the feature.

**What GitHub will do on January 12, 2027**

- For each rule that enables a model, GitHub sets that model to Enabled in each organization the rule names, so users keep access.
- If the enterprise disables that model, GitHub sets the enterprise setting to "Let organizations decide" and sets the model to Disabled in all other organizations.
- GitHub then removes all rules, including those that make a model optional.

**Migrating yourself**

Before January 12, 2027, set the model in each organization's model settings, or change your enterprise model settings, and then delete your rules.

**Enterprise teams mode preview**

If your enterprise uses the enterprise teams mode preview for model policy, your targeted model rules currently have no effect and no action is needed. You can migrate existing rules yourself only if you turn off enterprise teams mode before January 12, 2027, because GitHub removes those rules on that date. If you turn it off after that date, GitHub will make a best-effort restoration of model access for your users.

For details, see GitHub's documentation on Copilot model policy and granting access to enterprise teams (opt-in preview).
