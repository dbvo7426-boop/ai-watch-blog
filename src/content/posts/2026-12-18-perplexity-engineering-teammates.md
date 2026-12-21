---
title: "Perplexity、コードレビューやCI失敗対応、オンコール監視を担う12種の「Engineering Teammates」を追加"
description: "常駐エージェントは隔離されたクラウドサンドボックスで動き、GitHub、GitLab、Linear、Jira、Datadog、Sentry、Grafanaと連携する。マージやデプロイにはエンジニアの承認が必要。MaxとEnterpriseプランで利用できる。"
pubDate: 2026-12-18
category: perplexity
type: news
tags: [Perplexity, Teammates, エンジニアリング, コードレビュー, エージェント]
source: https://www.perplexity.ai/hub/blog/engineering-teammates-take-on-everyday-work
draft: false
importance: medium
---

Perplexityは、Perplexity for Engineeringの一部として、あらかじめ用意された「Engineering Teammates」を発表しました。コードレビュー、CIの失敗、依存関係の変更、本番エラーといった繰り返し発生する仕事を担う、常駐型のエージェントです。

**仕組み**

- エンジニアは、一文でTeammateに担当を割り当てます。
- Teammateは隔離されたクラウドサンドボックスで動き、Webのドキュメントやセキュリティ勧告を取得でき、各ステップを適したフロンティアモデルへ振り分けます。
- 連携先はGitHub、GitLab、Linear、Jira、Datadog、Sentry、Grafanaです。
- 共有のProjectワークスペースで、チームが内容を確認し、指示を出せます。
- Teammateは調査結果を報告し、プルリクエストの下書きを作ります。マージ、デプロイなど影響の大きい変更は、エンジニアの承認が必要です。

**用意された12のTeammates**

- Ship and Verify:Formal Verifier、Deep Code Reviewer、Shadow Engineer
- Optimize and Research:Performance Hill Climber、Performance & DB Engineer、Cloud Infrastructure Optimizer
- Secure and Test:Supply Chain Reviewer、AppSec Exploit & Auth Tester、Browser QA Engineer
- Operate and Coordinate:Production & On-Call Monitor、Release & Migration Captain、Engineering Chief of Staff

**提供状況**

MaxとEnterpriseプランで、Web、iOS、Android、Perplexity Mac版アプリから使えます。Enterpriseでは管理者がアクセスを制御します。FreeとProの利用者は、設定の「アカウント > サブスクリプション」からアップグレードできます。
