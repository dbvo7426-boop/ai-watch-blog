---
title: "Replit、Enterprise向けにCode Reviewer、ネットワークポリシー、マイグレーション検証、Daybreakスキャンの待機リストを追加"
description: "Replit Code ReviewerはGitHubのPRとGitLabのMRに重大度別の指摘を投稿し、承認やマージはしない。ネットワークポリシーで外部通信を制御し、マイグレーションは本番DBの一時コピーで検証される。"
pubDate: 2026-12-18
category: replit
type: news
tags: [Replit, Enterprise, コードレビュー, セキュリティ, データベース]
source: https://docs.replit.com/updates
draft: false
importance: medium
---

Replitは2026年12月18日、おもにEnterprise向けの更新を複数公開しました。

- Cloud Agents向けのReplit Code Reviewer:Replit Enterprise上で、GitHubのプルリクエストとGitLabのマージリクエストを自動でレビューします。重大度とカテゴリ別にインラインで指摘を投稿し、承認、マージ、デプロイは行いません。管理者がリポジトリごとに有効にします。
- ネットワークポリシー(Enterpriseワークスペース):EnvironmentsとProjectsの外部通信を、FullまたはLimitedに設定できます。ポリシーは最大25件まで付けられ、拒否ルールが許可ルールより優先されます。Replit管理のプリセットと、ホスト名、ワイルドカードサブドメイン、IPv4 CIDRに対応するカスタム一覧が使えます。ブロックされた通信先はチャットにカードで表示されます。
- データベース:改良されたマイグレーションエンジンが、公開前に生成SQLを本番DBの一時コピーで検証します。Replit管理の公開時マイグレーションをアプリ側でオプトアウトすることも可能です。新しいProduction Monitoringタブでは、実行中のクエリと性能を確認できます。バックアップと特定時点への復元も、より信頼性が上がったとされています。
- OpenAI Daybreakのセキュリティスキャン:Cloud Agentsで`/scan`から始める、Enterprise向け早期アクセスの待機リストです。隔離サンドボックスでアプリをビルド・テストし、優先度の高い指摘は概念実証で検証し、修正のプルリクエストも準備できます。モデルへのアクセスはReplitが管理し、Bring Your Own Cloudにも対応します。一般提供ではなく、待機リストの受付です。
- 小さな更新:MacとWindows向けデスクトップアプリv1.1.37のReplit Voice(ベータ)による音声入力、Cmd/Ctrl+KのあとEnterで新規チャットを開くショートカット、ライト・ダークテーマの配色刷新。
