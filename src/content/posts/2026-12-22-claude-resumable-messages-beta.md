---
title: "Claude APIに「Resumable Messages」ベータ版、途中で止まった長い応答を続きから再開"
description: "max_tokensやサーバーのタイムアウト、pause_turnで止まった応答を、再開トークンで続けられる。12月22日のリリースノートでは、Enterpriseのコストレポートの変更とClaude Tag APIの拡張も案内された。"
pubDate: 2026-12-22
category: claude
type: news
tags: [Anthropic, Claude API, Resumable Messages, Claude Enterprise, Claude Tag]
source: https://platform.claude.com/docs/en/release-notes/overview
draft: false
importance: medium
---

AnthropicはClaude Platformの12月22日付リリースノートで、「Resumable Messages」のベータ提供と、Claude Enterprise向けの変更を発表しました。

**Resumable Messages(ベータ)**

- 応答が`max_tokens`、サーバーのタイムアウト、`pause_turn`で止まったとき、APIが再開トークンを返すことがあります。完了済みのブロックをトークンと一緒に送り返すと、Claudeが止まったところから続けます。
- 1つのターンを、複数回の再開リクエストに分けられます。
- 利用には`resumption-2026-10-08`ベータヘッダーと`"resumption": {"type": "enabled"}`の指定が必要です。
- SDKでは、設定した上限回数まで自動で再開し、結果を1つの応答として返せます。料金はリクエストごとにかかります。
- 長い応答向けの機能で、短い応答ではトークンが返らないことがあります。

ドキュメントによると最新モデルに対応していますが、対応モデルはクラウドプラットフォームによって一部異なります。

**Claude Enterpriseのコスト・利用状況レポート**

- 2026年11月1日(UTC)以降のデータで、`model`、`product`、`context_window`がnullになる場合があります。連携側でnullを受け取れるようにする必要があります。
- 一部のコストが、月の締め後ではなく月の途中から表示されます。新たな請求ではないとしています。
- 2026年11月と12月の合計が、保存済みのレポートより大きくなることがあります。両月分を取得し直し、保存した行を置き換えるよう案内しています。

**Claude Tag API(ベータ、Claude Enterprise向け)**

Claude Tag Bundleのサービス認証情報と、許可・ブロックするドメインをAPIで管理できるようになりました。`experimental-claude-tag-2026-10-21`ベータヘッダーが必要です。`write:claude_tag`スコープを持つ既存のEnterprise Admin APIキーで変更できます。

Resumable Messagesの正式提供の時期は未公開です。
