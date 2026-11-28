---
title: "PerplexityがComputerにMultiagentを追加、モバイルのチームメイト、Chrome拡張、新API3種も公開"
description: "11月24日の更新履歴では、最大16のエージェントが別々のフロンティアモデルで動くMultiagent、モバイルとCarPlayの音声チームメイト、Chromium拡張、Orchestrator・Context・Monitor APIが発表されました。"
pubDate: 2026-11-24
category: perplexity
type: news
tags: [Perplexity, Computer, Multiagent, Chrome拡張, API]
source: https://www.perplexity.ai/changelog/multiagent-teammates-on-mobile-and-chrome-extension
draft: false
importance: high
---

Perplexityは2026年11月24日付の更新履歴で、Computer、チームメイト、アプリ、モデル、APIにわたる16件の更新を公表しました。主なものを紹介します。

## ComputerとチームメイトのMultiagent

- Ultraより上の新しい作業強度です。リードエージェントが大きなタスクを分割し、最大16のエージェントがそれぞれ別のフロンティアモデルで動きます。知見を共有し、互いの作業を確認して、ひとつにまとめた成果物を返します。
- Perplexity MaxとEnterprise Maxの契約者が、Web、iOS、Android、Macで使えます。Enterpriseの管理者は、ロールごとの最大強度としてMultiagentを設定できます。
- 実行中は、各エージェントが何をしているかをエージェントパネルで確認できます。

## チームメイト、Cloud Desktop、Chrome

- **モバイルと音声:** チームメイトをiOS、Android、CarPlayから呼び出せ、Macアプリでも管理できます。作業の割り当て、進捗確認、途中での優先度変更が可能です。Perplexity Maxで利用でき、一部のEnterpriseメンバー向けにはベータです。
- **Cloud Desktop:** ComputerやチームメイトがPC上で作業する様子をライブで見られ、サインインや2要素コードの入力では「Take control」で操作を引き取れます。承認のうえ、ログイン情報を暗号化された保管庫に保存することもできます。
- **Chrome拡張:** Chrome、Edge、Braveなどのブラウザで、すでにサインイン済みのサイトを使って動作します。サイトごとの権限は設定の「Browser use」で管理します。
- **Brainのスキル:** Brainが過去のComputerセッションから個人用スキルを作成・改良します。対象となる米国のMax契約者ではデフォルトで有効で、編集・削除・無効化もできます。

## モデルとコネクタ

- 新モデルは、OpenAIのGPT-6.2 AstraとGPT-6.2 Sol、GoogleのGemini 4 CarbonとGemini 4 Neon、AnthropicのClaude Fable 5.2です。Computerでは、標準のLight強度をGPT-6.2 Sol、High強度をGPT-6.2 Astraが担います。
- ComputerにTradingViewコネクタが加わり、市場データの取得やPine Scriptの作成・バックテストができます。
- 財務数値の引用をクリックすると、該当行をハイライトした元の開示資料が開きます。

## API

- **Orchestrator API:** 独自モデルとオープンウェイトモデルの計45種以上を、ひとつのAPIと統一請求で利用できます。OpenAIとAnthropicのSDKに互換で、障害時の自動フェイルオーバーも備えます。タスクに応じた自動ルーティング(`perplexity/auto`)はプレビューです。
- **Context API:** 1リクエストで最大10件のURLから内容を抽出します。料金は成功したURL 1,000件あたり1ドルで、ページごとのはい/いいえ判定も付けられます。
- **Monitor API:** トピックまたは最大10件のURLを定期的に監視します。料金は、スケジュール実行または取得したURL 1,000件あたり1ドルからです。
- **Agent APIのコネクタ:** GitHub、Slack、Google Drive、Datadog、Linear、Notion、リモートMCPサーバーに対応します。
- **Decider v1.3:** オープンウェイトの`pplx-decider-v1.3`と`pplx-decider-flash-v1.3`をApacheライセンスで公開し、Hugging FaceとOpenRouterでも提供します。

Multiagent自体の料金や利用上限は、この更新履歴では明らかにされていません。
