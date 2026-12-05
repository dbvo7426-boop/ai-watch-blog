---
title: "GitHub Copilot、Azure DevOps・Trello・Cypressなど17のコネクタを追加"
description: "GitHub検証済みのMCPサーバー17件が、全プラン向けのパブリックプレビューでCopilotのコネクタとして利用可能に。"
pubDate: 2026-12-03
category: copilot
type: news
tags: [GitHub Copilot, コネクタ, MCP, Azure DevOps, Trello]
source: https://blog.github.com/changelog/2026-12-03-connect-azure-devops-trello-cypress-and-more-to-copilot/
draft: false
importance: medium
---

GitHubは、GitHub Copilotに接続できるサービスを17件追加しました。これらはコネクタと呼ばれるGitHub検証済みのMCPサーバーで、Slack、Figma、Sentryなど既存の30件以上に加わります。

**新しいコネクタ(パブリックプレビュー)**

Algolia、Attio、Azure DevOps、BrowserStack、ClickHouse、Cypress、Evernote、Fathom、Fireflies、Granola、Klaviyo、Plaid、PlanetScale、Sanity、Semgrep、Todoist、Trello。

**接続方法**

- Copilotアプリ: Customizeを開き、Connectを選択
- Copilot CLI: /mcp を実行し、Connectorsタブで Connect を選択
- VS Code: Agentsウィンドウの Customizations からサービスを接続
- github.com: Copilotのカスタマイズページでサービスを選択

**対象プランと要件**

- コネクタは全Copilotプランでパブリックプレビューです。
- Copilot BusinessとEnterpriseでは、管理者が「Editor preview features」ポリシーを有効にする必要があります。
- エンタープライズのMCP許可リストがワイルドカードではなくコネクタを個別に指定している場合、管理者が新しいコネクタを追加する必要があります。
- Azure DevOpsにはMicrosoft Entra IDアカウントが必要です。
- Cypressは、Cypress CloudのAdminがCloud MCP連携を有効にする必要があります。
