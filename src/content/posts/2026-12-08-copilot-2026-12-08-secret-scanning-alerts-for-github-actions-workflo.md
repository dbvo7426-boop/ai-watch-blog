---
title: "ActionsワークフローログのシークレットスキャンがGAに"
description: "ワークフロー実行の完了後、ログを対応プロバイダーのパターンでスキャンしてアラートを作成します。Secret ProtectionまたはAdvanced Securityを使うEnterprise Cloud顧客が対象です。"
pubDate: 2026-12-08
category: copilot
type: news
tags: [GitHub, シークレットスキャン, GitHub Actions, セキュリティ]
source: https://blog.github.com/changelog/2026-12-08-secret-scanning-alerts-for-github-actions-workflow-logs/
draft: false
importance: medium
---

GitHub Actionsのワークフローログに対するシークレットスキャンのアラートが、11月のパブリックプレビューを経て一般提供(GA)になりました。実行の完了後、ログを対応プロバイダーのパターンでスキャンしてアラートを作成し、Actionsの既存のマスキングと併せて機能します。

## 詳細

- **アラートの探し方:** リポジトリのシークレットスキャンのアラートを`location:actions-logs`で絞り込めます。
- **対処:** アラートはログから認証情報を消すものではありません。GitHubは、漏えいした認証情報をローテーションし、同じワークフローの他の実行にも露出がないか確認するよう勧めています。
- **範囲:** 有効化した後に完了した実行のみがスキャンされ、既存のログは対象外です。汎用パターン、カスタムパターン、AIが検出するシークレットも対象外です。
- **アラート数の上限:** プライベート・内部リポジトリでは、ワークフローごと・シークレットの種類ごとに最大10件までアラートが作られ、クローズ済みのアラートも数に含まれます。パブリックリポジトリには上限がありません。
- **既存のマスキング:** Actionsは、ジョブに渡されたシークレット、`GITHUB_TOKEN`、`add-mask`の値、特定の認証情報形式(GitHubのパーソナルアクセストークン、一部のAzureキー、npmトークン、NuGet APIキーなど)をすでにマスクします。マスクされた値はアラートになりませんが、見えたままの対応シークレットはアラートの対象です。
- **提供条件:** GitHub Secret ProtectionまたはGitHub Advanced Securityを使うGitHub Enterprise Cloudの顧客が対象です。Enterpriseオーナーが、Policies > Advanced SecurityでAll repositoriesを「Enabled」にして有効化します。既定は無効で、シークレットスキャンが有効なリポジトリにのみ適用され、パブリックリポジトリ向けの無料のシークレットスキャンには含まれません。
