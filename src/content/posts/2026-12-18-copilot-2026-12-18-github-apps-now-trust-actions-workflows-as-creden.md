---
title: "GitHub AppがActionsワークフローを認証情報として信頼可能に"
description: "パブリックプレビューで、GitHub Appがワークロードフェデレーションに対応し、ワークフローのOIDCトークンで秘密鍵なしに短命のインストールトークンを取得できます。"
pubDate: 2026-12-18
category: copilot
type: news
tags: [GitHub Apps, GitHub Actions, OIDC, ワークロードフェデレーション, パブリックプレビュー]
source: https://blog.github.com/changelog/2026-12-18-github-apps-now-trust-actions-workflows-as-credentials/
draft: false
importance: medium
---

GitHubは2026年12月18日、GitHub Appのワークロードフェデレーションをパブリックプレビューで開始しました。信頼されたGitHub Actionsワークフローが、OpenID Connect(OIDC)トークンをフェデレーション認証情報としてAppとして認証できるため、Appの秘密鍵をActionsシークレットに保存・ローテーションする必要が減ります。

## 仕組み

これまでGitHub Appを使うワークフローは、Appの秘密鍵を保存してローテーションする必要がありました。今後は、ワークフローのOIDCトークンを実行時に短命のインストールアクセストークンと交換します。

1. 組織オーナーまたはAppマネージャーが、GitHub Appにワークロードフェデレーションポリシーを作成し、リポジトリ、ワークフローファイル、ブランチ、イベントの種類を指定します。
2. ワークフローで `actions/create-github-app-token` v3.5.0以降を使い、Appの `client-id` を指定し、`private-key` は省略して、`id-token: write` を付与します。
3. 実行がポリシーに一致すると、アクションが `token` 出力でインストールアクセストークンを発行します。権限とリポジトリは、Appのインストールに付与されたものに限られます。
4. すべてのワークフローを移行したら、Actionsシークレットから静的なシークレットを削除します。

1つのAppには最大10個のポリシーを設定でき、各ポリシーは1つのリポジトリの1つのブランチにある1つのワークフローファイルを信頼します。

## プレビューの制限

- 対象は、所有する組織にインストール可能なプライベートGitHub Appのみで、同じ組織内のワークフローに限られます。
- 現時点の発行元はGitHub Actionsのみです。より柔軟なポリシー設定や、ほかの信頼できる発行元の追加が予定されています。
