---
title: "GoogleがA2UI Agent SDKに判断モデル対応を追加 実験的Python拡張を公開"
description: "a2ui-agent-experimentalにより、UIを出すか、どの部品・レイアウトにするかを判断モデルが決め、LLMは中身だけを書く。Googleは合格率93.8%、入力トークン12分の1と報告している。"
pubDate: 2026-12-21
category: gemini
type: news
tags: [Google, A2UI, Gemini Decision 2, エージェント, 開発者]
source: https://developers.googleblog.com/using-decision-models-with-a2ui/
draft: false
importance: low
---

Google Developers Blogは、Python版A2UI Agent SDKの新しい実験的拡張を紹介しました。A2UIは、AIエージェントがテキストだけでなくネイティブUIを表示できるようにするオープンなプロトコルです。新しい`a2ui-agent-experimental`では、UIを出すか、どの部品やレイアウトにするか、任意パーツやスロットの値といった画面の判断を判断モデルが担当し、LLMは中身のコンテンツだけを書きます。

- **名前の挙がったモデル:** 12月15日公開の`gemini-decision-2`(1リクエスト最大26.2万トークン、画像・音声・動画・PDF対応、ベンチマークでのバッチ遅延中央値317ms)と、TypeSafeのJev(最大6.4万トークン、テキストのみ、中央値113ms)。コンテンツとフォールバックには別のLLMを使います。
- **戦略:** `DecisionCascadeRouter`は画面が必要か、どのテンプレートが合うかを判断(既定のしきい値0.7)。`DecisionFormat`は登録済みテンプレートを埋めてデータを結びつけます。`ProseSurfaceUpgrader`は文章の返答の横にカードを追加。判断述語はサーバー側でフォーム項目を検証します(しきい値0.5)。
- **報告された結果:** 構造化された16画面で、`DecisionFormat`は93.8%の実行で合格し、A2UI Expressと同等で、入力トークンは12分の1でした。
- **提供状況:** パッケージはPyPIにあり、実験的扱いです。サンプル(Typeahead、Card Dealer)はA2UI LabsのGitHubリポジトリ、ガイドとクイックスタートはa2ui.orgにあります。
