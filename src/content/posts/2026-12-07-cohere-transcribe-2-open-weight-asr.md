---
title: "Cohere、オープンウェイトの音声認識モデルTranscribe 2とTranscribe 2 NanoをApache 2.0で公開"
description: "Transcribe 2(20億パラメータ)とTranscribe 2 Nano(4.5億)は14言語に対応し、単語単位のタイムスタンプと言語自動検出を備える。CohereによるとOpen ASR Leaderboard(英語)の平均WERは4.39%で、オープンモデルでは最低。"
pubDate: 2026-12-07
category: cohere
type: news
tags: [Cohere, Transcribe, 音声認識, オープンウェイト]
source: https://cohere.com/blog/transcribe-2
draft: false
importance: medium
---

Cohereは2026年12月7日、オープンウェイトの音声認識(ASR)モデルを2つ公開しました。

**モデル**

- Transcribe 2: 20億パラメータ。
- Transcribe 2 Nano: 4.5億パラメータで、エッジやオンデバイス向け。
- どちらもConformerベースのエンコーダー・デコーダーで、ゼロから学習されています。
- 機能: 単語単位のタイムスタンプ、言語の自動検出、逐語(verbatim)とクリーンの書き起こしモードの切り替え。
- 対応14言語: 英語、フランス語、ドイツ語、イタリア語、スペイン語、ポルトガル語、ギリシャ語、オランダ語、ポーランド語、中国語(北京語)、日本語、韓国語、ベトナム語、アラビア語。

**ベンチマーク(Cohere報告)**

- Open ASR Leaderboard(英語、7データセット平均): Transcribe 2は単語誤り率(WER)4.39%でオープンモデル最低、Nanoは5.22%。
- FLEURS(14言語): Transcribe 2は平均WER 2.99%で、Whisper large-v3とNVIDIA Nemotron 3.5 Transcribeより40%以上低い値。
- CHiME-6: WER 13.26%。

**スループット**

- バッチのオフライン処理では、Transcribe 2が実時間の8,700倍超、Nanoが20,000倍超。
- H100 1枚でのvLLM配信では、Transcribe 2が4,310倍、Nanoが8,120倍。

**ライセンスと提供形態**

- Apache 2.0で、重みはHugging Faceで公開されています。
- Cohere API、Model Vault、OpenRouter、North、Compassでも利用できます。OpenRouterの料金は音声1秒あたり、Transcribe 2が0.000025ドル、Nanoが0.00000833ドルです。
