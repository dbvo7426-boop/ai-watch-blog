---
title: "Tencent、220BのオープンウェイトMoE「Hy4 flash」を公開(1Mトークン文脈)"
description: "TencentのHyチームは、総パラメータ約220B、アクティブ約12B、テキストと画像入力、100万トークン文脈のMoEモデル「Hy4 flash」をオープンウェイトで公開しました。ベンチマークはTencent自身の報告です。"
pubDate: 2026-12-21
category: hunyuan
type: news
tags: [Hunyuan, Tencent, Hy4, オープンウェイト, MoE]
source: https://github.com/Tencent-Hunyuan/Hy4-flash
draft: false
importance: medium
---

TencentのHyチームは、これまでのHyモデルで最もコスト効率が高いとする「Hy4 flash」を、Hugging Face、ModelScope、AtomGitでオープンウェイトとして公開しました。リポジトリの更新日は2026年12月21日ですが、各ページに明示的な公開日の記載はありません。

## 詳細

- **規模:** 総パラメータは約220B(うちEngramパラメータ64B)、1トークンあたりのアクティブは約12B(テキスト11.3B、ビジョン0.43B)。
- **入出力と文脈:** テキストと画像を入力でき、出力はテキスト。文脈長は最大1,048,576トークン。
- **アーキテクチャ:** 42層、スパースとスライディングウィンドウの混合アテンション、512ルーティング専門家から16個と共有専門家1個を選ぶLatentMoE、N-gram(Engram)埋め込み、SigLIP2を改造したビジョンエンコーダ、0.85Bの投機的デコーディング用ドラフター「DFly2」を内蔵。
- **バリアント:** Hy4 flash、Hy4 flash-FP8、事前学習のみのHy4 flash-base。GGUF版もあります。
- **推論モード:** `reasoning_effort`で"high"(既定、思考オン)または"no_think"を指定。
- **サービング:** 公式のvLLM・SGLangイメージとOpenAI互換APIを提供。
- **ライセンス:** Tencent Hy License。
- **Tencent報告の結果:** 社内のエージェント系ベンチマークWorkIndexでHy4 previewの39.7に対し42.1。タスクあたりコストはHy4 previewの約1/13。社内ユーザー85人による259タスクのブラインド評価では、満足度が2.79/4で、Claude Haiku 5.5の2.81/4とほぼ同等、タスクあたり約0.26元です。KVキャッシュはHy3の1/24、Hy4の1/6とされ、メガカーネル・4bit量子化・DFly2の併用でデコードは150トークン/秒超とされています。

## 補足

数値はすべてTencent自身のもので、第三者の検証はありません。ライセンスはOSI承認のオープンソースライセンスではないため、商用利用前に条件を確認してください。
