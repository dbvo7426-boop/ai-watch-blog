---
title: "Google、低遅延の音声モデル「Gemini 4 Live」と「Gemini 4 Live Translate」を発表"
description: "最初の音声までの時間が3倍超短縮、翻訳の開始時間は約半分に。2,000以上のプリセット音声とプロアクティブビデオを加え、Googleの各製品に順次展開される。"
pubDate: 2026-12-02
category: gemini
type: news
tags: [Google, Gemini 4, Gemini Live, Live Translate, 音声AI, Gemini Live API]
source: https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/
importance: high
---

Googleは、リアルタイム音声モデル「Gemini 4 Live」と「Gemini 4 Live Translate」を発表しました。Gemini 3.8 LiveとGemini 3.5 Live Translateを土台に、遅延をさらに減らし、より自然なやり取りを実現するとしています。

**Gemini 4 Live**

- 初期遅延は、従来の1秒超から0.39秒に短縮されました。Googleは、Gemini 3.8 Liveの3倍超の速さと説明しています。
- 開発者は思考レベルを調整できます。高い思考レベルでは、Tau Voice v2のスコアが79.6%で、Gemini 3.8 Liveの65.1%から向上しました。複数ステップのツール呼び出し中は、すぐにユーザーへ応答し、裏で作業を並行して進めながら会話を続けます。
- プロアクティブビデオは、カメラや画面のライブ映像を見て、場面が変わると自分から話しかける機能です。Google AI Studioではトグルで、Gemini Live APIではプレビューで使えます。視覚障害のある人向けのAiraが、信頼できるテスターとプロトタイプを試験中です。GoogleはOmniInteractとProactiveVideoQAの両ベンチマークで、報告されたストリーミング対応システムの中でGemini 4 Liveが首位だとしています。
- 独自のカスタム音声の複製は、Gemini APIのTier 3プロジェクトで利用でき、口頭での同意確認と安全対策が付きます。

**Gemini 4 Live Translate**

- 70以上の言語で、翻訳が始まるまでの待ち時間が3秒超から2秒未満に短縮され、全体の精度も向上しました。Googleのベンチマークは、12言語ペア、1,500の音声区間で行われました。
- エコー処理が改善され、自分のスピーカー音声を再翻訳してしまう問題を防ぎ、スマートフォンやアイウェアでのハンズフリー利用が快適になります。

**音声**

AI StudioとGemini Live APIで、両モデルに2,000以上のプリセット音声が使えます。Geminiアプリには、米国、英国、インド、インドネシア、韓国、ブラジルのなまりを持つ新しい音声が加わります。

**提供先**

- GeminiアプリのGemini Liveではすでに利用可能です。検索のSearch Liveでは、音声に加えてひと目で分かる視覚的な回答を出すマルチモーダル出力が、数週間かけて世界で順次展開されます。
- Antigravityのデスクトップアプリとコマンドラインでは、ネイティブの音声モードが使えます。影響の大きい操作にはクリックでの承認が必要です。
- Gemini内蔵の新しいインテリジェントアイウェアは12月10日に発売で、Live Translateは米国と韓国から始まります。
- Android・iOSのGoogle翻訳アプリでは、世界中で任意のヘッドホンでライブ翻訳を聞けます。Google Meetでは、対象のGoogle AI契約者に提供中で、対象のWorkspace顧客には近日提供されます。
- 開発者向けには、Antigravity、AI Studio、Gemini Live APIでプレビュー提供です。APIによるGemini for businessでは近日対応です。LiveKit、Agora、Streamが音声・電話基盤のパートナーとして挙げられています。

すべての音声ストリームには、知覚できないSynthIDの透かしが入ります。APIの料金は明らかにされていません。
