---
title: "Google、医療AI向けのオープンな埋め込みモデル「EmbeddingGemma for Biomedicine」を公開"
description: "Gemma 4アーキテクチャ基盤で、医療画像、臨床テキスト、単一細胞の遺伝子発現を同じ埋め込み空間に写像する。270Mと440Mのパラメータ版があり、コンテキストは8,192トークン。"
pubDate: 2026-12-17
category: gemini
type: news
tags: [Google, Gemma, EmbeddingGemma, 医療, 埋め込み, オープンモデル]
source: https://blog.google/innovation-and-ai/technology/health/embeddinggemma-biomed/
draft: false
importance: medium
---

Googleは、ヘルスAI開発者向けのオープンで軽量なマルチモーダル埋め込みモデル「EmbeddingGemma for Biomedicine」を公開しました。医療画像、臨床テキスト、単一細胞の遺伝子発現プロファイルを、共通の埋め込み空間に写像します。

**仕様**

- Gemma 4アーキテクチャを基盤にしています。テキスト専用のエンコーダーは2億7,000万パラメータ、テキストと画像の構成は4億4,000万パラメータで、どちらも768次元に射影します。7億4,000万パラメータの統合チェックポイントには、3億パラメータの音声エンコーダーも含まれます。
- コンテキストは8,192トークンです。重みのメモリは、テキスト専用で約550MB、テキストと画像で約880MBです。圧縮したオンデバイス版はLiteRT-LMで200MB未満から使えます。
- Matryoshka Representation Learningにより、埋め込みを512次元や256次元に切り詰められ、ベクトルインデックスの容量を最大3分の1に減らせます。

**Googleが示した結果**

- 主要な生物医学ベンチマーク33件のうち32件でベースラインを上回りました。
- 画像と臨床テキストの27タスクのうち26タスクで、MedSigLIPを上回りました。MedSigLIPは、実際に動く画像とテキスト部分の規模がほぼ2倍あります。
- 単一細胞の線形プローブ6件すべてで、scFoundationとGeneformerを上回りました。
- MedGemma 2 26B A4Bに組み合わせると、試した臨床・マルチモーダルRAGの10件すべてで改善しました。合成の縦断的な健康記録QAでは、上位5件の検索結果でMedGemma 2が95.0%に達し、理論上の上限は97.4%でした。

**入手方法**

重みはHugging Face、Model Garden、Kaggleで公開され、オンデバイス版はLiteRT Communityにあります。Transformers、Sentence Transformers、LiteRT-LM、vLLM、SGLang、MLX、llama.cpp、Ollamaで使えます。提供はHAI-DEF利用規約のもとで、一般的なオープンソースライセンスの名称は記事に書かれていません。Hugging Faceで、胸部X線の分類、類似症例検索、ガイドライン検索、デジタル病理のデモが試せますが、Googleは説明用にすぎないとしています。
