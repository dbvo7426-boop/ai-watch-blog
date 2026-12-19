---
title: "Dependabotのバージョン更新をREST APIからトリガー可能に(GA)"
description: "dependabot.ymlの1エントリまたはマルチエコシステムグループのバージョン更新をREST APIで起動し、ジョブ状況も確認できます。github.comで一般提供。"
pubDate: 2026-12-15
category: copilot
type: news
tags: [Dependabot, REST API, GA, サプライチェーンセキュリティ]
source: https://blog.github.com/changelog/2026-12-15-trigger-version-updates-from-the-dependabot-api-ga/
importance: low
---

DependabotのバージョンアップデートをREST API経由で起動できるようになりました。

## できること

- **単一エントリの起動:** `dependabot.yml` のエントリを、パッケージエコシステム、ディレクトリ、必要に応じて対象ブランチで指定して実行します。
- **マルチエコシステムグループの起動:** グループ内のすべてのエントリがまとめて実行され、グループ共通のプルリクエストが更新されます。
- **進捗の確認:** ジョブが完了するまで、各ジョブの状況と作成されたプルリクエストを確認できます。

## 制限と提供状況

リクエストにはアカウント単位・リポジトリ単位のレート制限があります。リクエストとレスポンスの詳細はDependabot更新のREST APIドキュメントを参照してください。github.comではすべてのプランで一般提供され、GitHub Enterprise Server 3.25でも利用可能になる予定です。
