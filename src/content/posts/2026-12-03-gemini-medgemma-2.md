---
title: "Google、医療向けオープンモデル「MedGemma 2」を公開。オフラインでの動作にも対応"
description: "Gemma 4をもとにした開発者向けモデルで、患者記録の照会、臨床スコアの計算、院内指針の引用などのツールを作れる。26BとE4Bの2種類があり、E4Bはスマートフォンでも動く。"
pubDate: 2026-12-03
category: gemini
type: news
tags: [Google, MedGemma 2, Gemma 4, 医療, オープンモデル]
source: https://blog.google/innovation-and-ai/technology/health/medgemma-2/
draft: false
importance: medium
---

Googleは、医療分野の開発者に向けたオープンモデル「MedGemma 2」を公開しました。医療従事者の監督のもとで使うツールの開発を想定しています。

**できること**

- **患者記録の照会**: 医療データの標準規格FHIRを使い、必要な履歴を探して整理します。
- **計算**: 指針に基づく臨床スコアを計算するコードを生成します。
- **出典の提示**: PubMedなどの文献や病院独自の手順書を検索し、根拠となる箇所を示します。
- 情報が足りないことを判断し、必要なツールを呼び出す機能も備えています。

**モデルの種類**

- **26B(MoE)**: 推論時に動くのは4B分のパラメータだけで、サーバーや院内での運用に向きます。画像にも対応します。
- **E4B**: スマートフォン、タブレット、ノートPC向けで、完全にオフラインで動かせます。

**入手方法**

- Hugging Face、Ollama、llama.cpp、MLXなどで利用できます。Google Cloudからも導入できます。

Googleは、開発者がそれぞれの医療現場に合わせてツールを調整し、検証する必要があると説明しています。
