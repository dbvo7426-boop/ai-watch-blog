---
title: "Claude Platform 12月14〜18日のリリースノート Rust SDKベータ、Sign in with Claude、Plugins API正式化、TLS証明書変更"
description: "AnthropicのAPIリリースノートで、Rust SDKの公開ベータ、Sign in with Claudeのベータ、MCPツールの画像、OpenTelemetryエクスポートの正式化、P-384証明書への移行が発表された。"
pubDate: 2026-12-18
category: claude
type: news
tags: [Anthropic, Claude API, SDK, MCP, OpenTelemetry, TLS]
source: https://platform.claude.com/docs/en/release-notes/overview
draft: false
importance: medium
---

AnthropicのClaude Platformの2026年12月14〜18日のリリースノートには、次の変更が載っています。新モデルの発表やモデルの廃止はありません。

**12月18日**

- MCPツールの画像（ベータ）: `mcp-client-2026-11-21` のベータヘッダーを付けると、MCPツールが返す画像をClaudeが受け取り、`mcp_tool_result` ブロックに表示されます。
- Claude API、Console、claude.aiのTLS証明書が、P-384の鍵に移行します。P-384に対応しないTLS 1.2のクライアントは、TLS 1.3（推奨）かP-384を有効にしてください。Claude APIは将来TLS 1.3が必須になります。証明書をピン留めしている場合は確認が必要です。
- 組織が所有するプラグインのGit同期更新は、内容スキャンが終わるまで待てるようになり、その間メンバーは現在のバージョンを使い続けます。最新バージョンを配信中のバージョンとみなしているPlugins APIのコードは更新が必要です。

**12月17日**

承認された企業は、対象の顧客にEnterprise Frontier Safeguards（ベータ）を提供できるようになりました。

**12月16日**

- Rust SDKが公開ベータになりました（`cargo add anthropic`）。型付きリクエスト、ストリーミング、構造化出力、リトライ、ページネーション、OpenTelemetryに対応します。1.0までは、マイナーリリースに破壊的変更が入る場合があります。
- Sign in with Claude（ベータ）: 自分のコネクタ、アプリ、ウェブサイトから、Claudeアカウントでサインインできるようにします。最大10人のテストユーザーで試してから、審査に公開します。
- OpenTelemetryエクスポートがベータを終え、`telemetry-destinations-2026-08-11` ヘッダーが不要になりました。
- APIのトレースが、advisorツールのモデル呼び出しと、Managed Agentsセッションのコンパクションにも対応しました。コンパクションのスパンからコンパクションの使用量を読むクエリは更新が必要です。
- Usage and Cost Analytics API（ベータ）で、対象のEnterprise組織は、コストコードなどのタグごとに使用量とコストを分けて見られます。

**12月14〜15日**

- Plugins APIがベータを終え、`ce-plugins-2026-09-01` ヘッダーが不要になりました。`content_scan.reason` の値はアンダースコア区切りになり、たとえば `credential_exposure` です。
- APIのトレースがClaude Models on Google Cloudで使え、OpenAI互換の `POST /v1/chat/completions` エンドポイントにも対応しました。APIがMCPサーバーに送るリクエストにもスパンが付きます。
- `limited` ネットワークアクセスのManaged Agentsクラウドサンドボックスからの、他組織のキーやトークンを使う呼び出しなどを、APIがより多く拒否します。段階的に展開されます。
- 最新のTerraformプロバイダーには破壊的変更があります。一部の引数と属性がオブジェクトになり、文字列で設定すると `terraform plan` が止まります。
