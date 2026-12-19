---
title: "Stability AI、自分の音で学習できる「Signature Models」を発表 Stable Audio 3向け"
description: "自分の音源でStable Audio 3を数分から数時間で学習でき、最大14モデルを1回の生成でブレンドできる。StableAudio.comと新しいSignature Models APIで使える。"
pubDate: 2026-12-17
category: stablediffusion
type: news
tags: [Stability AI, Stable Audio 3, Signature Models, 音声生成, API]
source: https://stability.ai/news-updates/introducing-stable-audio-signature-models
importance: medium
---

Stability AIは、利用者自身の音源で学習させて、Stable Audio 3を特定のスタイルに合わせる「Signature Models」を発表しました。調整したモデルは、そのスタイルで新しい音楽や効果音を生成でき、モデル学習の知識は必要ないとしています。

**使い方**

1. 音声ファイルをアップロード: 狙うスタイルに合う、統一感のある音源を用意します。
2. チェックポイントを選ぶ: 学習中には複数のスナップショットが保存されます。最後のチェックポイントが最良とは限らないため、聴き比べて残すものを選びます。
3. 生成する: 生成時にSignature Modelを選び、必要に応じて複数をブレンドします。

**機能**

- モデルのブレンド: 1回の生成で最大14個のSignature Modelを組み合わせられ、各モデルの影響度は強さのバーで調整します。ブレンドの設定は「Blends」として保存できます。
- 学習時間は、音源の量により、数分から数時間かかります。

**条件**

- アップロードするすべての音声について、自分で所有しているか、ライセンスを受けているなどの権利があること
- コレクションごとに、1つの統一した音にすること。別のスタイルは別のモデルにします
- 目安は最低5〜10ファイルで、それより大きなライブラリにも対応します

**提供範囲**

- StableAudio.com: ウェブアプリのGenerateページで、Modelのドロップダウンから学習と利用ができます
- Signature Models API: 開発者が自社の製品にカスタム学習と生成を組み込め、その製品の利用者が自分のカタログで学習できます。商用のAPI顧客は数千曲で学習でき、企業向けの質問はStability AIのチームが受け付けます。

Stability AIは、利用者が明示的に許可しない限り、アップロードされた音声を自社モデルの学習には使わないとしています。料金は公表されていません。記事には、学習のベストプラクティスとAPIの実装ガイドへのリンクがあります。
