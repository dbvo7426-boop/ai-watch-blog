---
title: "GitHub MCPサーバーにCode Qualityの検出結果を一覧するツールが追加"
description: "新しいlist_code_quality_findingsツールにより、AIエージェントが検出番号を調べなくても、リポジトリのGitHub Code Quality検出結果を一覧・トリアージできます。"
pubDate: 2026-12-17
category: copilot
type: news
tags: [GitHub MCPサーバー, GitHub Code Quality, AIエージェント]
source: https://blog.github.com/changelog/2026-12-17-list-github-code-quality-findings-with-the-github-mcp-server/
draft: false
importance: low
---

GitHubは2026年12月17日、GitHub MCPサーバーに `list_code_quality_findings` ツールを追加しました。AIエージェントは、検出番号を事前に調べなくても、リポジトリのGitHub Code Qualityの検出結果を見つけてトリアージできます。

## エージェントにできること

- リポジトリの未解決または却下済みのコード品質検出結果を一覧する。
- 新しい順または古い順に並べ替え、ページ送りで確認する。
- 既存の `get_code_quality_finding` ツールに検出結果を渡し、修正に取りかかる前に詳細を取得する。

## 利用条件

- GitHub MCPサーバーの設定で `code_quality` ツールセットを有効にします。
- リポジトリでGitHub Code Qualityが有効で、検出結果を閲覧する権限が必要です。
- Code QualityはGitHub TeamとGitHub Enterprise Cloudで利用でき、GitHub Enterprise Serverでは利用できません。
