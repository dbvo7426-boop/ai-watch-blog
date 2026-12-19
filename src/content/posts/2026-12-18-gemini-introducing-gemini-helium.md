---
title: "Google、高速モデル「Gemini Helium」を公開 コーディング、サブエージェント、大量処理向け"
description: "Gemini Heliumは、Gemini Hydrogenと同じ最高の知能スコアを、出力トークン40%超減で達成。料金は入力100万トークンあたり1.50ドル、出力7.50ドルで、コンテキストは100万トークン。"
pubDate: 2026-12-18
category: gemini
type: news
tags: [Google, Gemini, Gemini Helium, コーディング, エージェント, 料金]
source: https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/
importance: high
---

Googleは「Gemini Helium」を発表しました。大量処理、並列のサブエージェント、複雑な日常のタスクに向けて、最高水準の知能と速度・効率を両立するモデルだと説明しています。

**位置づけ**

- コーディング: 範囲を絞った編集、バグ修正、バックエンドのプルリクエスト、UIの反復改善、コードベースの調査。周辺のコードを書き直さず、既存コードへ的を絞った変更を加えます
- エージェント作業: デバッグ、SQLやAPIの作業、ツール呼び出しの並列バッチ化
- サブエージェント: Gemini Neonのような大きなモデルが難しい作業を計画する間に、調査、ファイルの検索、実装を担います
- Geminiアプリの新しいGeminiエージェントの既定のモデルです
- APIの開発者向けに、遅延に敏感なルーティングや大量処理を想定した最小の思考レベルが復活しました

**報告された性能(Googleの数値)**

- 既定の思考設定で、Gemini Hydrogenと同じ最高の知能スコアを、出力トークン40%超減で達成しました。
- 社内の実際のコーディングのテストでは、推定コストが中程度の思考で20〜30%低く、xhighでは1ターンが最大2倍速く終わります。
- Arena Code Arena(WebDev): Hydrogenの1,699に対し1,755
- SWE-sweep: 9.1%(Hydrogenは5.3%、mini-SWEのハーネス、xhigh)。18.9%(同13.5%、Antigravity CLIのハーネス、並列サブエージェント)
- Artificial Analysis Intelligence Index v5.1: xhighで55(Hydrogenは50)
- HLE-Diamond: 64.7%(同58.8%)、Agents' Last Exam: 74.3%(同67.3%)
- GraphWalks(256k〜1Mトークン): 86.8%(同58.5%)
- Arena Agent Arena Index(xhigh): 1,284(同1,265)で、タスクあたりの所要時間の中央値は43%減、コストの中央値は17%減(1.25ドル、Hydrogenは2.42ドル)
- TrustyWebBench v1.8(安全なコード生成): 7.5%(同1.5%)、Zapier AutomationBench v1.5: 52.0%
- 社内の開発者の行動: 頼んでいない操作が半分以下、同じファイルの再読込が54%減、開発者によるキャンセルや差し戻しが40%減

**安全性(Googleの数値)**

Gray Swanの生物分野のレッドチーミング評価では、攻撃の成功がHydrogenの約3分の1になりました。Indirect Prompt Injection Benchmark 2.0では、攻撃の成功率が1.3%(Hydrogenは3.7%)でした。害のない大学院レベルの科学の質問への拒否は3.9%(同6.3%)でした。

**料金とコンテキスト**

入力100万トークンあたり1.50ドル、出力100万トークンあたり7.50ドルで、コンテキストウィンドウは100万トークンです。

**提供範囲**

- 開発者向け: Gemini API、Google AI Studio、Google Antigravity
- 企業向け: Gemini for business(APIとエージェント)と、対象のビジネス契約の一部のGoogle Workspace機能
- 一般向け: Geminiアプリ(無料ユーザーは、プロンプトに合う場合に自動のモデル選択で利用)、Google AI ProとUltraの契約者向けのGoogle検索のAIモード、ProとUltra向けの一部のWorkspace機能

