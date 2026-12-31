---
title: "Google DeepMind、薬に対する細胞の反応を予測するオープンモデル「CellGemma」を公開"
description: "Gemma 4 E4Bをもとにした軽量なモデルで、1台のワークステーションで大規模な仮想スクリーニングができる。予測した薬の候補が、がん細胞へのCAR T細胞の効果を高めることを細胞実験で確認した。"
pubDate: 2026-12-01
category: gemini
type: news
tags: [Google DeepMind, CellGemma, 創薬, オープンモデル]
source: https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/
draft: false
importance: medium
---

Google DeepMindは、薬や遺伝子の操作に対してヒトの細胞がどう反応するかを予測するオープンモデル「CellGemma」を公開しました。

**特徴**

- 5億6400万を超える細胞の状態で学習しています。
- 低分子の薬、免疫のシグナルとなるたんぱく質、CRISPRによる遺伝子操作、実際の患者の腫瘍への治療という4種類の介入に対応します。
- Gemma 4 E4Bをもとにしており、ワークステーション用のGPU1基で動きます。
- 大きさは前年の27Bモデルの6分の1です。32の評価すべてで、単純な平均による予測を上回ったとしています。

**細胞実験での検証**

- 約2万の遺伝子と1万5000の薬を対象に、100万回を超える仮想実験を行いました。目的は、免疫療法の一種であるCAR T細胞が標的とする目印(GPNMB)を増やす方法を探すことです。
- 甲状腺がんの細胞を候補の薬で処理したところ、CAR T細胞だけでは除去できなかった細胞を除去できました。

これは細胞を使った概念実証で、患者での効果を示すものではありません。

**入手方法**

- Apache 2.0ライセンスで、Hugging Face、Google Colab、Google AI Studioから利用できます。
