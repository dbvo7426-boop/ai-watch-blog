---
title: "OpenAIとAWSが提携拡大、BedrockでCyberモデル提供と共同エンジニアリング"
description: "Daybreakを通じてGPT-6 CyberなどがAmazon Bedrockで利用可能に。最大2,500万ドルのクレジット、AWS Continuum、共同の導入支援エンジニア、オンプレミス提供も発表された。"
pubDate: 2026-12-01
category: chatgpt
type: news
tags: [OpenAI, AWS, Amazon Bedrock, サイバーセキュリティ, GPT-6 Cyber, Daybreak, Codex]
source: https://openai.com/index/openai-aws-reinvent-2026
importance: high
---

OpenAIはAWS re:Inventで、AWSとの提携拡大を発表しました。Amazon Bedrock上のサイバー防御向けモデル、対象顧客向けクレジット、共同エンジニアリング支援が柱です。OpenAIは、Bedrockでの稼働から6か月足らずで、自社モデルの利用の伸びが他のどのプロバイダーよりも速いとしています。

**BedrockでのCyberモデル**

- 対象のAWS顧客は、Daybreak RedでGPT-6 Cyber、Daybreak BlueでGPT-6 SolとGPT-6 Lunaを使い、アプリケーションの悪用可能な欠陥の発見や防御のテストができます。
- GPT-6.2 CyberもBedrockに近日登場予定で、サイバータスクの性能向上とトークン効率の改善を見込みます。時期は示されていません。
- JPMorgan Chaseは、Bedrock上のOpenAI Cyberモデルをレッドチーミングとペネトレーションテストに活用しています。
- クレジット: 重要サービス産業の対象顧客に、OpenAI負担で最大2,500万ドルのAWSクレジットを提供します。1社あたり5万ドルで、BedrockのDaybreak対象モデルに使え、期限は2027年3月31日です。

**AWS Continuum**

コード脆弱性向けのAWS ContinuumがDaybreakで一般提供になりました。ネットワーク経路やアクセス権限など顧客のAWS環境の証拠を使い、実際に悪用可能な脆弱性かを確認してから優先順位を付けます。利用できる開発者は、Daybreak経由で発見事項とその根拠をCodexに渡し、Continuumが提案するパッチを自分のコードに合わせて調整し、欠陥が塞がり期待する挙動が保たれるかをテストできます。初期の利用者としてRobinhood MarketsとNotionのコメントが紹介されています。

**提携の広がり**

- 先月から、ChatGPT EnterpriseをAWS Marketplaceで購入しやすくなっています。
- 開発者はAstraなどの最先端モデルで構築でき、Amazon BedrockでCodexも使えます。長いタスクで文脈を保つエージェント向けのAmazon Bedrock Managed Agents for OpenAIは、公開プレビューです。
- 共同エンジニアリングプログラム: AWSとOpenAIは、クラウド事業者とAIラボとして初めて、顧客の環境内で導入支援エンジニア(FDE)を共同で配置し提供するとしています。AWS、OpenAI、OpenAI Deployment CompanyのFDEが、顧客のデータ、システム、統制のもとで取り組みます。
- AWS AI Factories経由で、BedrockのOpenAIモデルを顧客自身のデータセンターで動かせます。AWSが専用インフラを導入・運用し、プロンプトと応答を含む推論は顧客のセキュリティ境界内で処理され、AWSリージョンと同じBedrock APIを使えます。厳しいセキュリティ、規制、データ主権の要件を持つ政府や企業が対象です。料金と提供開始時期は明らかにされていません。
