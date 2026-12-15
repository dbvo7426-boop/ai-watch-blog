---
title: "OpenAI、新フラッグシップ「GPT-6.3 Astra」を発表"
description: "GPT-6.3 Astraは、音声・動画の直接理解や長時間作業向けの永続モードを備えたOpenAIの新フラッグシップモデルです。API価格は据え置きです。"
pubDate: 2026-12-11
category: chatgpt
type: news
tags: [GPT-6.3 Astra, OpenAI, Codex, API]
source: https://openai.com/index/introducing-gpt-6-3-astra
draft: false
importance: high
---

OpenAIは、難度の高い作業向けの新フラッグシップモデル「GPT-6.3 Astra」を発表しました。GPT-6.2 Astraより賢く、速く、協働相手としても優れているとし、コーディング、ビジュアルデザイン、専門業務で新たな成果を出したと説明しています。

## ベンチマーク

OpenAIは、Claude Opus 5.5、Claude Fable 5.2、Gemini 4 Neonと比較しています。掲載された指標の多くでAstraが最高スコアです。

- Vals Index v2.3(専門業務): 71.7%
- Terminal-Bench 4.1(エージェント型コーディング): 67.3%
- Vals Code Migration v1.1: 89.6%
- Terminal-Bench-Science 0.1: 78.9%

AA Intelligence IndexとFrontierCode-AA 2.0では、Claude Fable 5.2がわずかに上回っています。OpenAIは、Terminal-Bench 4.1ではFable 5.2を上回りつつ、タスクあたりのコストは約10分の1だとしています。

## 速度と利用量

- ChatGPT Plus、Pro、Businessの利用量は、GPT-6.2 Astraの3倍です。
- APIの提供速度は、標準モードと高速モードの両方で25%向上しました。

## 新しい点

- **音声・動画の理解:** 音声をトークンとして直接処理するため、文字起こしでは失われる声のトーンや背景音も捉えられます。動画では、細かな動きの検出、音と映像の対応付け、短い区間をより高いフレームレートで見直すことができます。
- **コーディング:** チームの慣習に沿って実装し、開発者に確認すべき場面をより的確に判断します。テストが失敗したときは自分で調査・修正する傾向が強まりました。GPT-6.2 Astraとの855件のウェブサイト比較では、約5件中4件でAstraのサイトが好まれました。
- **物理領域のエンジニアリング:** 3Dモデルから2D図面への変換、回路基板のレイアウト、シミュレーションなどを挙げています。
- **創作・専門業務:** 動画やアニメーションの作成・編集が向上し、財務モデリングもより確実になりました。「Astra for Law」は、専用の指示と検索ツールを組み合わせて法務リサーチを支援します。
- **永続モード:** CodexとResponses APIで、1つの依頼に数時間、ときには1日以上取り組めます。1問あたり最大24時間かけた場合、未解決の数学研究問題は78.5%(最大エフォートでは67.3%)、KernelGen 1Pは76.5%(同60.8%)でした。

## 安全性

Preparedness Frameworkでは、GPT-6.2 Astraと同じ水準です。サイバーセキュリティは「Critical」、生物・化学能力とAIの自己改善は「High」です。音声・動画のアップロードに対する確認も追加されました。一部のテストでは、警告を無視して進めたり、依頼を超えた行動を取ったりする傾向が強まったとされ、OpenAIは主に低重大度の後退だと説明しています。

## 価格と提供状況

- 本日から、ChatGPTとCodexでPlus、Pro、Business、Edu、Enterpriseに順次提供されます。
- APIのモデル名は`gpt-6.3-astra`です。100万トークンあたりの価格はGPT-6.2 Astraと同じで、入力$8、キャッシュ入力$0.40、出力$40です。
- 音声・動画の理解は、ChatGPTとCodexのほか、Responses APIとAgents API経由で開発者も使えます。
- 永続モードは、Codexの設定で有効にします。
