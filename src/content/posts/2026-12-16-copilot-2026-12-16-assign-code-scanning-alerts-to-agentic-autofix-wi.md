---
title: "コードスキャンのアラートをREST APIでエージェント型自動修正に割り当て可能に"
description: "新しいREST APIエンドポイントで、同じリポジトリのコードスキャンアラートを最大25件、1つのエージェント型自動修正セッションに割り当てられます。"
pubDate: 2026-12-16
category: copilot
type: news
tags: [コードスキャン, エージェント型自動修正, REST API, セキュリティ]
source: https://blog.github.com/changelog/2026-12-16-assign-code-scanning-alerts-to-agentic-autofix-with-github-rest-api/
draft: false
importance: low
---

GitHub REST APIで、同じリポジトリのコードスキャンアラートを最大25件、1つのエージェント型自動修正(agentic autofix)セッションに割り当てられるようになりました。これまでアラート一覧で選んでCopilotに割り当てていた操作を自動化できます。

## 使い方

`/repos/{owner}/{repo}/code-scanning/agentic-autofixes`に、`alert_numbers`配列を付けてPOSTします。`202 Accepted`が返れば、セッションがキューに入ったことを意味します。

## 要件

- リポジトリへの書き込みアクセス。
- コードスキャンアラートを管理する権限。
- リポジトリでエージェント型自動修正が有効であること。

## 提供状況

データレジデンシー付きEnterprise Cloudを含む、GitHub Enterprise CloudのGitHub Code SecurityおよびGitHub Advanced Securityの顧客が利用できます。GitHub Enterprise Serverでは利用できません。
