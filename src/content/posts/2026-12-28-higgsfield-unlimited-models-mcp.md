---
title: "Higgsfieldの「Unlimited」がClaudeとChatGPTからも利用可能に。1月1日には接続方式も変更"
description: "使い放題の対象モデルと無料生成の枠が、MCP経由でもWeb版と同じ条件で使えるようになった。Claude Codeなどは対象外。独自のMCPクライアントは1月1日までに新しい識別方式への移行が必要。"
pubDate: 2026-12-28
category: higgsfield
type: news
tags: [Higgsfield, MCP, Claude, ChatGPT]
source: https://higgsfield.ai/blog/higgsfield-unlimited-models-mcp
draft: false
importance: low
---

Higgsfieldは、契約に含まれる使い放題のモデル(Unlimited)と無料生成の枠を、MCP経由でClaude、Cowork、ChatGPTから使えるようにしました。

**使える範囲**

- 解像度、動画の長さ、同時生成数の制限は、Web版と同じです。
- 対象の設定であれば、クレジットは消費しません。たとえば2Kまでが対象の契約で4Kを生成すると、対象外となりクレジットが必要です。
- 無料生成を使うときは、プロンプトでそのように頼む必要があります。
- Claude Code、Higgsfield CLI、Canvas、Supercomputerでは使えません。

チャットで「費用を確認してから進めて」と頼んでも、アカウントに支出の上限が設定されるわけではないと、同社は注意を促しています。

**開発者向けの変更**

- 2027年1月1日から、MCPクライアントの識別方式がCIMD(Client ID Metadata Documents)だけになります。
- 従来の動的クライアント登録(DCR)で発行されたIDは使えなくなります。
- 独自のMCPクライアントを開発している場合は移行が必要です。他社製のクライアントを使っているだけなら、Higgsfield側での設定は不要です。
