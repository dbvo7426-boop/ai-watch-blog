---
title: "Mistral、音声モデル群「Voxtral 3.1」をパブリックプレビューで公開"
description: "Voxtral 3.1は文字起こしモデル3種とテキスト読み上げモデル1種で、Mistral APIとAI Studioから使える。文字起こしは最大54言語、読み上げは39言語・プリセット音声43種に対応する。ベンチマークの数値とライセンスは記載がない。"
pubDate: 2026-12-21
category: mistral
type: news
tags: [Mistral, Voxtral, 音声認識, TTS]
source: https://docs.mistral.ai/resources/release-notes/2026-12-21-voxtral-3-1-audio-family
draft: false
importance: high
---

Mistralはリリースノートで、音声モデル群「Voxtral 3.1」をパブリックプレビューとして掲載しました。Mistral APIとAI Studioから利用できます。前世代のVoxtral 3は2026年10月20日に公開されています。

**モデルと料金**

- Voxtral Mini Transcribe 3.1(`voxtral-mini-transcribe-3-1`):オフラインの文字起こしと話者分離に対応し、54言語。1分あたり0.0035ドル。
- Voxtral Mini Transcribe Realtime 3.1(`voxtral-mini-transcribe-realtime-3-1`):発話終了の検出とオンデマンドのフラッシュを備えたストリーミング文字起こしで、46の言語・方言。1分あたり0.008ドル。ページでは遅延500ミリ秒未満とされています。
- Voxtral Small Transcribe 3.1(`voxtral-small-transcribe-3-1`):オフライン文字起こしと話者分離の最上位モデルで、54言語。1分あたり0.004ドル。
- Voxtral Mini TTS 3.1(`voxtral-mini-tts-3-1`):39言語・50以上の方言のテキスト読み上げ。プリセット音声43種、音声クローン、リアルタイムストリーミングに対応し、100万文字あたり13ドル。

**音声認識の機能**

- 2〜5言語の候補から言語を指定でき、広東語(yue)にも対応します。
- MiniとSmallのオフライン文字起こしで、話者の参照音声を使えます。
- APIで最大2GB(AI Studioでは1GB)の音声ファイルを扱えます。
- リアルタイムのフラッシュ制御(`input_audio.flush_now` / `transcription.flush_done`)があります。

**音声合成の機能**

- 39言語に拡大し、言語の明示指定に対応。プロ向け音声クローンのローカライズ用に`voice_locale`が加わりました。
- プリセット音声が7種増えて計43種になり、ポーズタグ(`[pause]`、`[pause=long]`)が使えます。
- 表現力を1.0〜4.0で調整でき、リアルタイムセッションでは`phoneme_hints`が使えます。
- 音声クローン用の参照クリップは30秒までです。

Voxtral Small Transcribe 3.1については「SOTA accuracy(最先端の精度)」という記述のみで、ベンチマークの数値やライセンスは記載がありません(非公開)。
