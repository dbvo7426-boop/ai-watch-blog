---
title: "GitHub Enterprise Server 3.23が一般提供"
description: "GHES 3.23では、エアギャップ環境向けのAIシークレット検出、悪意あるパッケージ検出の拡大、Dependabotのクールダウン、OAuthトークンの有効期限が加わりました。"
pubDate: 2026-12-15
category: copilot
type: news
tags: [GitHub Enterprise Server, Security, GA]
source: https://blog.github.com/changelog/2026-12-15-github-enterprise-server-3-23-ga/
draft: false
importance: medium
---

GitHub Enterprise Server（GHES）3.23が一般提供になりました。発表の主な内容は次のとおりです。

- **プロジェクトのフィルター：** GitHub Projectsのフィルターで、`OR`、明示的な`AND`、括弧を使って条件を組み合わせられます。
- **AIシークレット検出（パブリックプレビュー）：** GitHub Secret Protectionを利用するエンタープライズは、エアギャップ環境を含む自社ネットワーク内で、構造を持たないシークレットを検出できます。ファインチューニングされたモデルがアプライアンスのCPU上で動作し、GPU、ホスト型LLM、外部への接続は不要です。
- **悪意あるパッケージの検出：** npmに加えて、GitHub Advisory Databaseが、OpenSSFのmalicious-packagesリポジトリのマルウェアアドバイザリを使い、PyPI、Maven、RubyGems、NuGet、Go、Rust、Composerの既知の悪意あるパッケージも識別します。
- **Dependabotのクールダウン：** 既定では、バージョンが公開されてから少なくとも3日待って、バージョン更新のプルリクエストを作成します。セキュリティ更新のプルリクエストはすぐに作成されます。
- **Actionsキャッシュの保護：** フォークからのプルリクエストで`pull_request_target`、`issue_comment`、`workflow_run`などの信頼できないイベントによって起動し、デフォルトブランチから実行されるワークフローは、キャッシュへ読み取り専用でアクセスします。信頼できるワークフローは、引き続き読み書きが可能です。
- **OAuthトークンの有効期限（パブリックプレビュー）：** アクセストークンは8時間で失効させることができ、更新にはリフレッシュトークンを使います。既存のOAuthアプリではオプトイン、新規アプリでは既定です。開発者は`scope=offline_access`で有効期限付きトークンを要求できます。有効期限を必須にする前に、すべてのクライアントがリフレッシュトークンに対応している必要があります。
- **Redisの配置：** Redisのプライマリを、共有ノードから専用ノードへ移せます。既存ノードへのディスク追加や、外部のRedisサービスの利用には対応していません。

詳細は3.23のリリースノートとダウンロードページを参照してください。アップグレードで問題が起きた場合は、GitHubサポートに連絡してください。
