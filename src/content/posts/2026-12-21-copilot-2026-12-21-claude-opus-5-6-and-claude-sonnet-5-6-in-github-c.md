---
title: "Claude Opus 5.6 と Claude Sonnet 5.6 が GitHub Copilot で一般提供開始"
description: "Anthropic の最新 Opus・Sonnet モデルが GitHub Copilot で一般提供になりました。Opus 5.6 は既定でデータ保持が必要で、多くの組織では既定でオフです。"
pubDate: 2026-12-21
category: copilot
type: news
tags: [GitHub Copilot, Claude Opus 5.6, Claude Sonnet 5.6, Anthropic, GA]
source: https://blog.github.com/changelog/2026-12-21-claude-opus-5-6-and-claude-sonnet-5-6-in-github-copilot/
draft: false
importance: high
---

Anthropic の最新の Opus・Sonnet モデルである Claude Opus 5.6 と Claude Sonnet 5.6 が、GitHub Copilot で一般提供(GA)になりました。

## 初期テストの結果

- **Opus 5.6** はエージェント型コーディング、長時間タスク、複雑なナレッジワーク向けです。ターミナル作業や複数ステップのコーディングタスクで Opus 5.5 より多く解決し、ステップ数も少なく済んだとのことです。Visual Studio Code では Opus 5.5 と同等の結果を、大幅に少ないトークンで達成したとされています。
- **Sonnet 5.6** は日常的なコーディング、エージェント作業、ナレッジワーク向けです。Sonnet 5.5 より大幅に多くのタスクを解決し、いくつかのタスクでは少ないステップで Opus 5.5 を上回ったとされています。

## 提供状況

- **Opus 5.6:** Copilot Pro+、Max、Business、Enterprise
- **Sonnet 5.6:** Copilot Pro、Pro+、Max、Business、Enterprise
- **選択できる場所:** Visual Studio Code、Visual Studio、Copilot CLI、Copilot cloud agent、GitHub Copilot アプリ、github.com、GitHub Mobile(iOS / Android)、JetBrains IDE、Xcode、Eclipse のモデルピッカー
- **ロールアウト:** 段階的に行われるため、まだ表示されないユーザーもいます。
- **料金:** どちらも従量課金で、プロバイダーの定価で請求されます。料金は Copilot のモデルと料金に関するドキュメントを参照してください。

## データ保持と管理者向け設定

- **Opus 5.6 は既定でデータ保持が必要です。** Anthropic が有害な利用を検知する安全性分類器を動かすため、プロンプトと出力を保持します。GitHub によると、このデータは Anthropic のモデルの学習には使われません。対象となるエンタープライズ顧客にはゼロデータ保持(ZDR)が提供されます。
- **ZDR 契約済みのエンタープライズ:** Opus 5.6 は通常の既定モデル有効化ポリシーに従います。
- **それ以外の組織:** Opus 5.6 は既定でオフです。管理者がデータ保持に関する通知を確認したうえで、Copilot 設定で Opus 5.6 のポリシーを有効にする必要があります。
- **ZDR の申請:** GitHub のアカウントチームに連絡します。GitHub サポートでは対象可否の判断や有効化はできません。承認後も、Business または Enterprise の管理者がポリシーを有効にする必要があります。
- **Sonnet 5.6:** 通常の既定有効化に従います。管理者がグローバル既定をオフにしているか、このモデルを無効にしていない限り、自動で有効になります。

フィードバックは GitHub Community の Copilot ディスカッションで受け付けています。
