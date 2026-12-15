---
title: "Copilot SDKとCLIで「decision models」がパブリックプレビューに"
description: "decision modelsは、はい/いいえ、選択式、スコアリングの構造化された質問に、各回答の確率つきで答えます。Copilot SDKとすべてのクライアントからプログラムで使えます。"
pubDate: 2026-12-12
category: copilot
type: news
tags: [GitHub Copilot, Copilot SDK, Copilot CLI, パブリックプレビュー]
source: https://blog.github.com/changelog/2026-12-12-decision-models-in-github-copilot-cli-and-sdk/
draft: false
importance: medium
---

GitHub Copilotに「decision models(判断モデル)」が加わり、パブリックプレビューとして、Copilot SDKとすべてのクライアントからプログラムで利用できるようになりました。

## 何ができるか

チャットの1ターンを使わずに、分類やルーティングを行うためのモデルです。たとえば、イシューにエスカレーションが必要か確認する、ツールやワークフローを選ぶ、出力をスコアリングする、といった用途に向いています。はい/いいえ、選択式、スコアリングの構造化された質問に答え、各回答の確率を1回の処理で返します。

## 使い方

- **Copilot SDK:** `decisions.ask` RPCで、共通の文脈に対する最大32件の構造化された質問を1回のリクエストで送れます。`models.list`で、`gpt-6-luna-decisions`や`microsoft-decision-1-1`など利用可能なdecision modelを一覧できます。
- **ヘッドレスCLI:** `copilot -p`に`--decision`オプションを付けると、真偽値または選択式の判断を実行します。パイプで渡した標準入力が共通の文脈になり、出力は簡潔なテキストまたはJSONLで、スクリプト、スキル、ワークフローでの利用に向いています。

## 提供状況

すべてのGitHub Copilotプランでパブリックプレビューです。プログラムおよびヘッドレスでの利用に限られ、対話式のモデルピッカーには表示されません。詳細はGitHubのCopilot SDKドキュメントを参照してください。
