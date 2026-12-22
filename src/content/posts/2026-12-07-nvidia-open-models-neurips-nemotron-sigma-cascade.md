---
title: "NVIDIA、NeurIPSでオープンモデルを紹介。Nemotron-Labs-SigmaやNemotron-Cascadeなど"
description: "NVIDIAのNeurIPS向け投稿は、並列生成する8Bのテキストモデル、最優秀論文賞のNemotron-Cascade、Alpamayo 2 Edge、GR00T 2、気候モデルを紹介。ライセンスは未記載で、GR00T 2は近日公開予定。"
pubDate: 2026-12-07
category: nvidia
type: news
tags: [NVIDIA, Nemotron, NeurIPS, Cosmos, GR00T 2, STRATA]
source: https://blogs.nvidia.com/blog/neurips-open-models-research/
draft: false
importance: medium
---

NVIDIAは、NeurIPS(12月6〜12日にシドニーで開催、アトランタとパリにサテライト会場)に向けて、オープンモデルと研究成果をまとめた投稿を公開しました。

**エージェント向け**

- Nemotron-Labs-Sigma: 1トークンずつではなくテキストのブロックを並列に書き出す8Bモデルです。数学推論とコーディングで1パスあたり16トークン超を生成します。Hugging Faceで公開され、最初の2週間で4万回超ダウンロードされました。
- Nemotron-Cascade: NeurIPSの最優秀論文賞を受賞したオープンな推論モデル群です。14Bモデルは、教師モデルのDeepSeek-R1-0528をコーディングのベンチマークで上回り、2025年の国際情報オリンピック(IOI)で銀メダル相当の成績に達したとされています。モデルと学習データはHugging Faceにあります。
- NeMo User Sim: Nemotron-Personasを土台に、模擬ユーザーでエージェントをテストするオープンソースのフレームワークです。

**フィジカルAI**

- Cosmos世界基盤モデルに加え、物理法則の遵守確認や場面の一貫性維持のための研究ツールPhyProbeとWorldTraceがあります。
- Alpamayo 2 Edge: 2Bの視覚・言語・行動モデルで、INSIGHT-Bench、VSI-Bench、VLNVerseで1位とされています。
- GR00T 2: オープンな世界行動モデルで、RoboDojo、RoboCasa365、G1 Factoryで1位とされています。公開は「近日」です。
- Halos SAFE: 自動運転の安全性分析ツール群です。

**気候**

- STRATA: ローレンス・バークレー国立研究所およびパシフィック・ノースウェスト国立研究所と開発したオープンモデルです。模倣元のシミュレーションより約50分の1のエネルギーで、約5km解像度の24時間グローバル予測を安定して出力します。コード、重み、3つのデータセットが公開されています。

Alpamayo、Halos SAFE、CosmosはHugging Faceで入手できます。ライセンス条件は記載されていません。
