---
title: "シークレットスキャン、カスタムパターンのドライランをREST APIで操作可能に。Lightfield検出も追加"
description: "カスタムパターンのドライランをREST APIで開始・監視・キャンセルできます。あわせてLightfieldのAPIキーを検出し、Google Cloud SDKの非機密キーを除外します。"
pubDate: 2026-12-08
category: copilot
type: news
tags: [GitHub, シークレットスキャン, REST API, セキュリティ]
source: https://blog.github.com/changelog/2026-12-08-manage-custom-pattern-dry-runs-via-rest-api/
draft: false
importance: low
---

GitHubは2026年12月8日、シークレットスキャンについて2つの更新を発表しました。カスタムパターンのドライランをREST APIで操作できるようになったことと、検出対象の拡充です。

## REST APIでのドライラン

- **バッチ数:** 1回のリクエストで、未公開のカスタムパターンを最大100件までドライランできます。1件でも検証に失敗すると、バッチ全体が開始されません。
- **リポジトリの範囲:** Organizationのドライランは、対象となる全リポジトリ、または選択した最大10件をスキャンします。Enterpriseのドライランは、対象リポジトリを1〜10件選ぶ必要があります。選択したリポジトリはすべてシークレットスキャンが有効である必要があります。
- **エンドポイント(一般提供):** `POST .../secret-scanning/custom-patterns/dry-runs`で開始、`GET .../dry-runs/{dry_run_id}`で状態とパターンごとの一致数の取得、`DELETE .../dry-runs/{dry_run_id}`で実行中のドライランのキャンセル要求ができます。
- **結果:** パターンごとの結果には、状態、一致数、結果の上限に達したかどうかが含まれます。パターン一覧のエンドポイントにも最新のドライラン情報が加わり、`dry_run_status`でのフィルターに対応しました。
- **通知:** 実行したユーザーには完了メールが届きます。Webhookを使う場合は、`secret_scanning_custom_pattern`イベントを購読し、`bulk_dry_run_completed`アクションを処理します。
- **権限:** リポジトリ管理者、Organizationオーナー、Organizationのセキュリティマネージャーが、それぞれの範囲でドライランを管理できます。Enterprise向けのエンドポイントは、Enterpriseオーナーまたはセキュリティマネージャーで、対象Organizationのシークレットスキャンを管理する権限も持つ人が対象です。`admin:enterprise`スコープのクラシックなパーソナルアクセストークンが必要で、きめ細かいトークンとGitHub Appsは非対応です。
- **前提条件:** カスタムパターンは、GitHub TeamまたはGitHub Enterpriseで、GitHub Secret Protectionを有効にしたOrganization所有のリポジトリが対象です。カスタムパターンの公開は、引き続きUIで行います。

## 検出の変更

- **新しい検出:** LightfieldのAPIキー(`lightfield_api_key`)を検出するようになりました。
- **誤検知の削減:** Google APIキーの検出(`google_api_key`)で、Google Cloud SDKのツールに含まれて公開されている非機密のAPIキーを除外します。
- **提供条件:** パブリックリポジトリでは無料です。Organization所有のプライベート・内部リポジトリではGitHub Secret Protectionが必要です。
