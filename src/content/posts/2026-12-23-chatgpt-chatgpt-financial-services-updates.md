---
title: "ChatGPT for Financial Servicesが更新、企業スクリーナーと新しい金融検索インデックスを追加"
description: "OpenAIはChatGPT for Financial Servicesを更新。Company Screeners、新しい金融検索インデックス、LSEGのコンセンサス予想、Grataの非上場企業データ、Excel・Word・PowerPointアドインの強化を発表しました。"
pubDate: 2026-12-22
category: chatgpt
type: news
tags: [OpenAI, ChatGPT, 金融, GPT-6.3 Astra, Excel]
source: https://openai.com/index/chatgpt-financial-services-updates
draft: false
importance: medium
---

OpenAIは、12月初めに公開したGPT-6.3 Astraを土台に、ChatGPT for Financial Servicesを更新しました。同社によると、モデルは金融検索ツールをより上手く使えるよう訓練されており、複雑な金融文書をまたいで情報を見つけ、突き合わせられるといいます。料金は非公開です。

**新機能**
- **金融検索インデックス:** ChatGPTのウェブ検索と同じ基盤で作った新しいインデックス。ユーザーが検索する前にモデルが金融文書を処理・要約しておくため、長い開示資料や脚注に埋もれた情報を見つけやすくなります。OpenAIは、外部ベンチマークのFrontierFinanceとVals AIのFinance Agent v2.1で、試した5段階すべての推論強度で、新インデックスのほうが旧インデックスよりGPT-6.3 Astraのスコアが高かったとしています。
- **Company Screeners:** 条件に合う企業の候補リストを作成できます。たとえば「売上成長率10%超かつ営業利益率が黒字の上場ソフトウェア企業」を絞り込み、その成長要因をChatGPTに尋ねると、根拠となる開示資料の引用つきで答えます。
- **Email with ChatGPT:** 融資元の当初・修正後のタームシートを転送すると、金利、手数料、借入上限などの違いを並べた比較がメールで届きます。
- **Officeアドイン:** Excel、Word、PowerPointのアドインに、共有されるChatGPT履歴、スキル、プラグイン、アカウントメモリ、おすすめプロンプトが加わりました。
- **Earnings Calls & Live Events:** 決算説明会の書き起こしの一文から、録音の該当箇所へ移動できます。
- **新データセット:** LSEG I/B/E/S(コンセンサス予想)とGrata Intelligence(非上場企業のプロフィール、株主情報、売上推定)。Daloopa、PitchBook、LSEG News、Quartr、Crunchbase、Nasdaq、FMP、Fiscal.aiのデータも利用できます。
- **連携:** S&P Global、MSCI、Moody'sなどと協力し、既存契約のデータにChatGPTのサインインでアクセスできるようにするとしています。拡張されたDatasite連携では、権限のある案件チームがMCP接続経由でデューデリジェンス資料をChatGPT内で開いて分析できます。

**モデル評価。** 必要な情報をすべて与えた社内の投資銀行業務タスク56件で、GPT-6.3 Astraの平均スコアは50.9%、Claude Fable 5.2は46.8%でした。1タスクあたりのコストは約70%低いとのことです。いずれもOpenAI自身の評価です。

**管理機能。** 管理者は利用できるアプリやデータソース、役割ごとの操作を制御でき、承認済みのExcel・PowerPointテンプレートを配布できます。部門間の情報遮断のために別々のワークスペースも使えます。対象企業はコンテンツの保存場所と、対応地域では推論の実行場所も選べます。デスクトップ版ChatGPT Workから対応モデルへのリクエストをAmazon Bedrockに送る設定も可能で、モデルはMicrosoft Foundry on AzureとGoogle Cloudでも利用できます。業務データは転送時・保存時に暗号化され、既定では学習に使われません。

**提供状況。** 銀行、資産運用会社、投資会社などの金融機関向けに本日から提供。既存のChatGPT Enterprise顧客は担当チームを通じて、新規顧客は営業窓口から申し込めます。
