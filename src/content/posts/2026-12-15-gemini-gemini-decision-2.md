---
title: "Google、判断特化モデル「Gemini Decision 2」を公開 1回で選択肢をスコア化"
description: "文章を生成しないこのモデルは、共通のマルチモーダル入力に対する多数の質問に確率スコアを返す。256Kのコンテキスト、120〜170msの遅延、入力100万トークンあたり0.10ドルで、出力は課金されない。"
pubDate: 2026-12-15
category: gemini
type: news
tags: [Google, Gemini, Gemini Decision 2, Decisions API, 料金, Google AI Studio]
source: https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/
importance: high
---

Google DeepMindは、文章を生成するのではなく判断を下すモデル「Gemini Decision 2」を公開しました。テキスト、画像、音声、動画、PDFのいずれかの入力と、あらかじめ決めた質問を受け取り、文章を書かずに、各選択肢の確率スコアを1回で返します。1つの共通入力に対して、はい/いいえ、多肢選択、ルーブリック採点の質問を数百件まとめて投げられます。Googleによると、前月のDecisions API公開以降、社内外のチームが300億件を超える判断をスコア化しました。記事の執筆者はFelix YuとSarah McCarthyです。

**機能**

- ネイティブのマルチモーダル入力: テキスト、画像、音声、動画、PDF
- 1回のリクエストで最大256Kトークンのコンテキスト
- 質問の種類: はい/いいえ、多肢選択、ルーブリック採点
- エージェント用途: ツール選択の判断、クエリを高速なモデルへ振り分ける、または深い推論へ引き上げる処理、クリック前の画面状態の確認
- 候補の文書や商品を、1回のリクエストで並べ替える再ランキング

Googleは、Gemini Decision 1からの改善が大きいのは、複数段階の推論、256Kの長いコンテキストでの評価、ルーブリック採点、多言語の理解、ネイティブのマルチモーダルのタスクだとしています。

**性能**

- Artificial AnalysisのDecision Indexで79。首位タイで、13ポイント向上
- APIのエンドツーエンドの遅延は120〜170msで、Decision 1より高速
- AA-Omniscience-DecisionとMMLU-Proで、より高いスコアを出したとしていますが、数値は画像でのみ示されています

**料金**

- 入力100万トークンあたり0.10ドルで、Decision 1と同額
- 出力トークンや可変の思考トークンの課金はなく、共通の入力は質問の数にかかわらず、1リクエストにつき1回だけ課金
- プロトタイプ用に、Google AI Studioで無料枠を提供

**提供範囲**

- Google AI Studio(Gemini Decisions API)で、モデルIDは`gemini-decision-2`
- Google CloudのGemini for businessで、本文ではパブリックプレビューとされています
- OpenRouter、LangChain、Vercel AI SDK、LiteLLM、Pydantic AI、Pipecat、LiveKit、OpenCodeなどのサードパーティ製フレームワークと、google-genai SDK
- 既存の利用者は、モデルのコードを`gemini-decision-2`に更新し、キャリブレーションの移行ガイドに従う必要があります

YouTubeは、レコメンドのためのコンテンツ品質の指標の評価にDecisions APIを使い、Googleショッピングは、信頼でき価格も競争力のあるオファーを優先するために使っています。初期の導入先では、文書の振り分け、音声文字起こしを挟まない通話の採点、画像による重症度の判定などに使われています。
