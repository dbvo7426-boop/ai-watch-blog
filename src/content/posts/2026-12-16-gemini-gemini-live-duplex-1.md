---
title: "Google、Gemini Live 1とGemini Live Duplex 1を発表 初の全二重音声モデル"
description: "Gemini 4 Liveを土台にした2つのリアルタイム音声・映像モデル。Duplex 1はArtificial AnalysisのSpeech-to-Speech Indexで首位、Live 1はTau-Bench 3.0 Voiceを79.2%から88.0%に引き上げた。"
pubDate: 2026-12-16
category: gemini
type: news
tags: [Google, Gemini, Gemini Live, 音声AI, 全二重, Gemini API]
source: https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/
importance: high
---

Googleは、Gemini 4 Liveから派生した共通の土台を持つ、2つのリアルタイム音声・映像の対話モデルを発表しました。どちらも声の表現力と、リアルタイムの映像・画面の理解が向上していますが、担う役割は異なります。

**2つのモデル**

- Gemini Live Duplex 1は、Google初の全二重モデルで、見て、聞いて、話すことを同時にこなします。積極的に聞き、相づちを挟み、利用者が見せたものに反応し、話している間も映像を見続けます。主に英語向けに最適化されており、2,000以上の声に対応します。
- Gemini Live 1は、世界規模の音声エージェント向けの、本番運用レベルの対話モデルです。70以上の言語と2,000以上の声に対応し、多言語でのタスク完了と、複数段階のツール呼び出し中のナレーションが改善されました。

**機能**

- Duplex 1では、利用者が考えながら話したり、文の途中で止まったり、割り込んだりしてもモデルが止まらず、必要なときにはモデルの側から利用者を遮ることもできます。音声、ライブ映像、自分の発話を、1本の連続したストリームとして処理します。
- Duplex 1は非同期のツール呼び出しとGoogle検索でのグラウンディングに対応します。Live 1は、関数呼び出しの実行中に状況を話して伝えます。
- Googleは、どちらの声の品質もテキスト読み上げモデルに迫るとしています。
- Live 1は、Geminiアプリで非同期にタスクをこなせるGemini Liveの更新を支えています。

**ベンチマーク(Google報告)**

- Artificial AnalysisのSpeech-to-Speech Index: Duplex 1が総合1位、Live 1が3位
- Full-Duplex-Bench v1.5: Duplex 1が平均88.4%で首位
- Tau-Bench 3.0 Voice: Live 1は88.0%で、従来モデルの79.2%から向上
- Hume Real World VoiceEQ: 両モデルがリーダーボードの首位ですが、スコアは示されていません
- Googleは、ターン交代、割り込みへの対応、視覚的な質問応答、視覚的なハルシネーションを測る、リアルタイム音声・映像モデル向けのLiveAV-Benchも新たに公開しました。結果はグラフのみで示されています。

**提供範囲と料金**

- Duplex 1: Google AI StudioとLive Interactions APIで、モデルIDは`gemini-live-duplex-1`。WebRTCまたはWebSocketで接続します
- Live 1: Google AI StudioとGemini APIで、モデルIDは`gemini-live-1`。モバイルのGemini Liveにも順次展開されます
- Agora、Fishjam、LiveKit、Pipecat、Stream Agents、Vercelが、Gemini Live APIに対応しています
- 両モデルとも暗黙的なコンテキストキャッシュが使え、キャッシュされた入力トークンは95%割引になります。1トークンあたりの料金は記事に載っていません。

すべての音声ストリームには、知覚できないSynthID透かしが入ります。安全性の評価は連続的な音声・映像のやり取り向けに調整されており、詳細は各モデルのモデルカードにあります。
