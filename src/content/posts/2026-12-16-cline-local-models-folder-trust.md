---
title: "Cline v4.1.29、Local Modelsタブと信頼フォルダの確認を追加。CLIにはcline localコマンド"
description: "12月16日のCline拡張機能、CLI v3.0.77、Desktop v0.0.52、SDK v0.2.3で、OllamaとLM Studioのローカルモデル管理と、信頼されていないフォルダを読み込む前の確認が加わった。コンパクション(要約)とプロンプトキャッシュの修正も含まれる。"
pubDate: 2026-12-16
category: cline
type: news
tags: [Cline, ローカルモデル, Ollama, LM Studio, CLI]
source: https://github.com/cline/cline/releases
draft: false
importance: medium
---

Clineは2026年12月16日、GitHubのリリースページで複数のリリースを公開しました。

**ローカルモデル**

- 拡張機能 v4.1.29: Local Modelsタブと、オンボーディングでのローカルモデル選択肢を追加。
- Desktop v0.0.52: モデルごとのコンテキストスライダー、カスタムダウンロード、ランタイム設定を備えたLocal Modelsページと、オンボーディングのローカルモデル選択肢を追加。
- CLI v3.0.77: `cline local`コマンドを追加。
- SDK v0.2.3: ローカルモデル管理(OllamaとLM Studio)をSDKへ移行。

**フォルダの信頼**

- 信頼されていないフォルダは、読み込む前に確認を求められます。CLIでは、非対話実行の場合`CLINE_TRUST_WORKSPACE=1`を設定しない限り終了します。
- SDK v0.2.3には信頼フォルダの許可リストが加わりました。

**その他の変更**

- スキルの説明と相対パスが公開され、コンパクション時にツール出力が保持されます。
- AnthropicとBedrockのプロンプトキャッシュが、ツールループをまたいで引き継がれるようになりました。
- モデルカタログを更新。Desktopでは、推論非対応のモデルへ切り替えた際にthinkingレベルがクリアされます。
- 最新のv4.1.30では、Clineクレジットと ClinePass の終了のお知らせ表示が整理されました。
