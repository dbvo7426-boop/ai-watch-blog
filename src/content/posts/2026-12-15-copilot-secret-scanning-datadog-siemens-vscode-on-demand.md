---
title: "シークレットスキャンの更新：DatadogとSiemensの検出器、VS Code Chatでのオンデマンドスキャン"
description: "シークレットスキャンにDatadog v2アプリケーションキーとSiemensコードトークンの検出器が加わり、オンデマンドのシークレットスキャンがVS Code Chatにパブリックプレビューで拡大しました。"
pubDate: 2026-12-15
category: copilot
type: news
tags: [Secret Scanning, GitHub Copilot, VS Code, Security]
source: https://blog.github.com/changelog/2026-12-15-on-demand-secret-scanning-expands-to-vs-code-chat/
draft: false
importance: medium
---

GitHubは2026年12月15日、シークレットスキャンに関する2つの更新を発表しました。

## 新しい検出器：DatadogとSiemens

シークレットスキャンは、次の種類のシークレットを見つけるとアラートを出します。

- Datadog v2アプリケーションキー（`datadog_app_key`）
- Siemensコードトークン（`siemens_code_token`）

パートナーアラートは、パブリックリポジトリでシークレットが見つかった際に、その発行元へ通知します。ユーザーアラートは、リポジトリのユーザーへ通知します。これらの検出器は、パブリックリポジトリでは無料です。組織が所有するプライベートおよびインターナルリポジトリでは、GitHub Secret Protectionが必要です。（出典：[DatadogとSiemensの発表](https://blog.github.com/changelog/2026-12-15-new-secret-scanning-alerts-for-datadog-and-siemens-ga/)）

## VS Code Chatでのオンデマンドシークレットスキャン

オンデマンドのシークレットスキャンが、VS Code ChatのCopilotハーネスセッションでも使えるようになりました。すでに対応しているCopilot CLI、Copilotアプリ、対応するCopilot SDK連携に加わります。VS Code 1.149ではパブリックプレビューです。`/security-review`を実行すると、GitHubのシークレット検出モデルを使い、パスワードなど決まった形式を持たない認証情報を見つけます。

- **有効化：** `chat.copilot.securityReview.secretDetection.enabled`設定をオンにします。新規セッションと再開したセッションに適用され、組織がプレビュー機能を許可している必要があります。
- **スケジュール：** 2027年1月29日まではオプトインです。その日に一般提供となり、記載の各環境で`security-review`のリクエスト時に既定で実行されます。SDK連携は、以前のオンデマンド発表にある認証要件を満たす必要があります。
- **対象範囲：** レビュー対象の変更をスキャンし、リポジトリの履歴は対象外です。関係のないチャットリクエストでは実行されません。

## コスト

スキャンにはSecret Protection AI Creditsを使います。1〜5ファイル（各1 MiBまで）でのスキャン1回あたりの目安は次のとおりです。

- オンデマンドの`security-review`（VS Code Chat、Copilot CLI、Copilotアプリ、Copilot SDK）：2〜10クレジット（約0.02〜0.10米ドル）。
- BalancedまたはMaxのCopilotコードレビュー：2〜10クレジット（約0.02〜0.10米ドル）。
- LiteのCopilotコードレビュー：シークレットスキャンを行わないため、クレジットは不要です。コードレビューのその他の料金は引き続きかかります。

消費量は、見つかったシークレットの数ではなく、内容の量とファイル数で決まります。実際の使用量がこの範囲を外れる場合もあります。
