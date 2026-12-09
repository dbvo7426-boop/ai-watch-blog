---
title: Google、画像モデル「Nano Banana 3」を発表 オブジェクト単位の編集とレイヤー分割に対応
description: 新しい画像モデルは、オブジェクトの切り分け、レイヤー分割、16進カラーコード指定、透過背景、SVG出力に対応し、Googleの各製品やパートナーツールに世界で順次展開される。
pubDate: 2026-12-08
category: gemini
type: news
tags: [Google, Nano Banana 3, Gemini, 画像生成, SynthID, Google Flow]
source: https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/
importance: high
---

Google DeepMindは、生成・編集する画像を細かく制御できる画像モデル「Nano Banana 3」を発表しました。

**新しい機能**

- オブジェクトの切り分け: タップ、なぞり書き、テキストの指示から物体の境界を見つけ、ほかの部分を変えずに1つのオブジェクトだけを編集できます。
- レイヤー分割: 1枚の画像を背景、オブジェクト、テキストなどのレイヤーに分け、各部品の後ろに隠れていた部分も補完します。
- 色とフォントの制御: 16進カラーコードを指定してオブジェクトの色を変えたり、フォント名を指定して文字のスタイルを変えたりできます。
- 透過背景: ステッカー、アイコン、素材の作成や、既存画像からの被写体の抽出に使えます。
- 編集可能なSVG出力(APIとGoogle Flow): 編集できる文字と、シーンに合わせた効果を出力します。影は動的に調整され、ラベルは曲面に沿い、反射は水などの背景要素に反応します。

**改善点**

- 複数ターンの一貫性: 指示が段階的に変わっても構図を保ちます。
- 被写体の一貫性: キャラクターや製品がシーンをまたいでも見分けられます。
- 文字: 読みやすい文字を描画し、既存のビジュアル内の文章を翻訳できます。
- 解像度: ネイティブで1Kと2Kを出力し、4Kと8Kへのアップスケールに対応します。
- ブランドとスタイル: 複数の参照画像でデザインシステムを統一できます。
- 現実世界の知識: Geminiの知識とウェブ検索を使い、特定の題材を正確に扱います。
- アスペクト比: 画像をさまざまな比率に合わせられます。

**パートナー**

Adobe、Figma Weave、Comfy、Unreal Engineでの統合が順次始まります。Zaha Hadid ArchitectsやTemi Cokerとも協力しており、今後数か月でさらに事例を紹介するとしています。

**コンテンツの検証**

Nano Banana 3で作成・編集したすべての画像に、知覚できないSynthID透かしとC2PAコンテンツ認証情報が付きます。由来はGeminiアプリ、Google検索、ChromeのGeminiで確認できるほか、SynthID Detectorへのアップロードでも確認できます。

**提供範囲(公開日から世界で順次展開)**

- 一般向け: Geminiアプリ、Google検索、Gemini Notebook。Google AI Pro、Ultra、教育機関向けAI Proの契約者は、Google PicsやGoogleドキュメント、スライド、ドライブでも使えます。製品によっては18歳以上が対象です。
- クリエイター向け: Google Flow(AI ProとUltraの契約者には追加ツールあり)、Adobe、Comfy、Figma Weaveなど。
- 開発者向け: Google Antigravity、Gemini APIの有料枠、Google AI Studio(有料のAPIキー、またはAI ProかUltraの契約者)。
- 企業向け: API経由のGemini for businessがエージェントに順次提供されます。Google PicsとWorkspaceアプリは一部のBusinessとEnterpriseの契約で使え、Google広告にも搭載されます。

料金、APIの単価、利用上限、ベンチマークのスコアは公表されていません。
