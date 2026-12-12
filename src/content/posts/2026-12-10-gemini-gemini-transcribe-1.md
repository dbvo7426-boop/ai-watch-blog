---
title: Google、音声認識モデル「Gemini Transcribe 1」と「Transcribe Live 1」を公開
description: 一括処理とリアルタイムの2つのGemini Audioモデル。最大1,000語のカスタム語彙、言語の自動識別、88〜93言語に対応する。
pubDate: 2026-12-10
category: gemini
type: news
tags: [Google, Gemini, Gemini Transcribe, 音声認識, Gemini API]
source: https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/
importance: high
---

Googleは、新しい命名体系を初めて採用したGemini Audioモデルとして、文字起こしモデルを2つ公開しました。Gemini 3.5 Transcribe LiveとGemini 3.5 Transcribeの後継にあたります。

**モデル**

- Gemini Transcribe Live 1: リアルタイムのストリーミング向けです。カスケード型の音声エージェントや、8kHzの電話通話にも使えます。88言語に対応します。
- Gemini Transcribe 1: 録音済み音声の一括文字起こし向けです。93言語に対応します。

**主な機能**

- ストリーミングと録音済み音声の両方で、精度が向上しました。
- 両モデルとも、最大1,000語のカスタム語彙を登録でき、専門用語の認識を高められます。
- 言語の自動識別に対応し、話されている言語のタグを返すため、後段のシステムで言語を手動選択する必要がなくなります。
- Live 1は、短くて雑音の多い返答や、アカウントコードのような英数字の認識が強化されました。
- Transcribe 1は、最長8時間の録音を扱え、単語単位のタイムスタンプを付けられます。
- Transcribe 1は、15分未満の録音で最大8人の話者を分離できます。
- Transcribe 1は、録音済み音声をGemini 3.5 Transcribeより約30%速く処理します。

**ベンチマーク(Google公表値)**

- Voice Arena(ストリーミング): Live 1は単語誤り率(WER)とエンティティ精度で1位です。録音済み音声では3位で、評価した7種類のアクセントすべてでWERとエンティティ精度が最上位でした。
- Artificial Analysis: Live 1のストリーミングWERは2.6%(全体3位)です。Transcribe 1の非ストリーミングWERは2.2%で、2.6%から下がったとしていますが、比較元は明記されていません。
- Simple Voice Queries(12ロケール): Live 1は競合を上回り、Gemini 3.5 Transcribe Liveも上回りました。実環境のノイズ下でも、クリーンな音声での精度に近い水準を保ちます。
- FLEURS(主要25言語): 両モデルとも一貫して低い誤り率で、25言語中19言語でWER/CERが5%未満です。

**提供状況**

- 開発者: Gemini APIとGoogle AI Studioで、すでに利用できます。
- 企業: Gemini for businessで、APIとコンソールから一般提供されています。コンソールのURLには、モデルIDとしてgemini-transcribe-live-1が示されています。
- 一般ユーザー: GeminiアプリとYouTubeで利用できます。YouTubeの自動字幕は、Shortsを含むすべての動画が対象です。ChromeとGoogle Antigravityへの展開は進行中です。
- パートナー: リアルタイム音声プラットフォームのPipecat、Agora、LiveKit、StreamがLive 1を統合中です。

料金は発表の中で示されていません。
