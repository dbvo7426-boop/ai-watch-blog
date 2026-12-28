---
title: "Lovable、他プロジェクトのメモリ参照に対応 アプリ向けにClaude Fable 5.2、Opus 5.6、Sonnet 5.6、Blender連携と11のコネクターも"
description: "12月22日と23日の更新で、同じワークスペースの他プロジェクトのメモリを読めるようになった。アプリのAI機能にClaudeの3モデルを追加し、デスクトップアプリはBlenderと連携。設定の名称も一部変わった。"
pubDate: 2026-12-23
category: lovable
type: news
tags: [Lovable, メモリ, Claude, Blender, コネクター]
source: https://docs.lovable.dev/changelog
draft: false
importance: medium
---

Lovableの12月22日と23日の変更履歴には、次の更新が掲載されています。

## Lovableでの開発

- **他プロジェクトのメモリ(12月23日):** 同じワークスペースにある自分の他プロジェクトのメモリを読み、以前の決定を再利用できます。メモリを書き換えることはなく、プロジェクト間の共有設定に従います。
- **Blender(12月22日):** デスクトップアプリから、開いているBlenderのシーンの確認、物体や素材の編集、レンダリングができます。Blender 5.1以降とBlender MCPアドオンが必要です。
- **MCP経由の個人スキル管理(12月23日):** Lovable MCPサーバーに接続したAIクライアントから、個人スキルの一覧表示、読み取り、作成、更新、削除ができます。

## アプリで使えるAIモデル

- **Claude Opus 5.6とSonnet 5.6(12月23日):** 比較的新しいTanStack Startアプリで利用でき、料金はそれぞれの5.5版と同じです。どちらも高速モードはありません。
- **Claude Fable 5.2(12月22日):** Fable 5.1より安く、割増料金で高速モードも使えます。
- **Seedance 2.5(12月22日):** アプリで1080pと4Kの動画を生成できるようになりました。高解像度ほど多くのクレジットを使います。ワークスペースのAIプロバイダーでByteDanceを有効にする必要があります。

## アプリとチャットの新しいコネクター

- **12月23日:** GetResponse、Bitly、PagerDuty、Clerk、Brandfetch。
- **12月22日:** Postmark、OneSignal、Trello、Moneybird、Fatture in Cloud、tiun。

## ワークスペース管理者向けの変更

- 「Privacy & security」は「**Access**」に、「App permissions」は「**Apps**」に変わりました。
- 「Inactive projects」と「Data protection」は、Adminの新しい「**Data**」ページに入りました。
- Enterpriseでは、「Audit logs」と「Data exports」が「**Audit**」ページに統合されました。
- 以前のリンクは引き続き使えます。

独自のSNS共有画像がないアプリのリンクプレビューには、公開版のスクリーンショットが表示されるようになりました。モデルの具体的な料金と消費クレジット数は、変更履歴に記載されていません。
