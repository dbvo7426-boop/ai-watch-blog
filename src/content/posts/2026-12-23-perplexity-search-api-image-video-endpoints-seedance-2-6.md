---
title: "Perplexity、Search APIに画像・動画検索を追加 Orchestrator APIにSeedance 2.6も"
description: "POST /v1/search/images と /v1/search/videos は1クエリあたり最大10件の順位付き結果を返し、料金は通常のSearch 1回分。Seedance 2.6は720pで毎秒0.2528ドル。Geminiには0.5倍料金のflexティアも加わった。"
pubDate: 2026-12-23
category: perplexity
type: news
tags: [Perplexity, Search API, Orchestrator API, Seedance, API]
source: https://docs.perplexity.ai/docs/resources/changelog
draft: false
importance: medium
---

Perplexityは、12月23日付のAPI変更履歴で複数の変更を公開しました。

**画像・動画検索**

- Search APIに新エンドポイント`POST /v1/search/images`と`POST /v1/search/videos`が加わりました。生成した回答ではなく、順位付きの検索結果を返します。
- 1クエリで最大10件を返し、料金は通常のSearchリクエスト1回分、レート制限は毎秒5リクエストです。
- PythonとTypeScriptのSDKにはまだメソッドがなく、通常のHTTPで呼び出す必要があります。

**モデルと制限**

- Orchestrator APIで動画生成用に`bytedance/seedance-2-6`が利用可能になりました。利用ティア1以上が必要で、料金は720pで毎秒0.2528ドル、1080pで毎秒0.622ドルです。`bytedance/seedance-2-5`は変更なしです。
- GoogleのGeminiモデルで`service_tier`を`flex`にすると、表示のトークン料金の0.5倍で課金されます。遅くなる場合があり、モデルが混雑するとHTTP 429が返ります。`priority`ティアはGeminiには適用されません。
- `perplexity/deepseek-v4.1-flash`と`perplexity/glm-5.3-flash`は、毎分100万トークン・毎時500万トークンの上限が外れ、ティアごとの上限（Tier 0で毎分500万、毎時3億トークンから）になりました。Agent APIでは`perplexity/glm-5.3-flash`が対象です。
- Orchestrator APIの`perplexity/deepseek-v4.1-flash-1214`のコンテキストは262,144から1,048,576トークンに拡大しました。
- `POST /orchestrator/v1/messages`の`thinking.display`は、`summarized`、`omitted`に加えて`updates`を受け付けます。それ以外の値はHTTP 400です。
