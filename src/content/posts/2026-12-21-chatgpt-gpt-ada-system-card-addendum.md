---
title: "OpenAI、GPT-Adaのシステムカード補遺を公開 サイバーは「Critical」、生物・化学と自己改善は「High」"
description: "GPT-Adaは審査を通った企業向けの招待制・限定プレビュー。OpenAIはサイバーセキュリティをCritical、生物・化学とAI自己改善をHighと判定し、GPT-6.3 Astraとの比較結果も報告した。"
pubDate: 2026-12-21
category: chatgpt
type: news
tags: [OpenAI, GPT-Ada, システムカード, Preparedness, 安全性]
source: https://deploymentsafety.openai.com/gpt-ada
draft: false
importance: high
---

OpenAIは、GPT-6.3 Astraのシステムカードに対するGPT-Ada向けの補遺を公開しました。

**提供形態:** GPT-AdaはOpenAIとクラウドパートナー経由で、審査を通った企業に限る招待制の限定プレビューとして提供されます。適格性や地域の要件を満たし、利用ポリシーを超えるプレビュー条件に同意する必要があります。入力はテキスト・画像・音声、出力はテキストです。OpenAIは、限定提供によりジェイルブレイクや無許可の蒸留などの悪用が減ると見込んでいます。

**Preparednessの判定:** サイバーセキュリティはCriticalの基準に到達、生物・化学はHigh、AI自己改善はHigh(Criticalは未到達と評価)。評価は本番の安全対策なしで実施されたため、結果は能力の下限としています。

**主な結果**
- 生物・化学: GPQA Diamond(ツールなし)96.97%(GPT-6.3 Astraは96.59%)、多肢選択のウイルス学トラブルシューティング61.68%(pass@1)。AAVカプシドのパッケージング評価ではスピアマン相関が約0.60で、OpenAIはこの目安のしきい値を超えたと扱っていますが、他のCriticalレベルの評価は満たさなかったため、Criticalとはしていません。
- サイバー: SEC-Bench Proの脆弱性再現91.44%、ExploitBench V8は100%、ExploitBench Internal Portの任意コード実行95.0%(GPT-6.3 Astraは90.0%)、Sandbox Bench 59.1%(同40.9%)。英国AISIは200の合成課題でpass@1 89.4%を測定し、このテスト群は上限に近いと指摘しました。IrregularのFrontierCyberでは最難関のElite 18問は1問も解けていません。
- 自己改善: Internal Research Debugging 85.90%(同82.58%)、KernelGen 1P 95.19%(同90.04%)、NanoGPTは基準の訓練時間を94.63%短縮、PostTrainBench Liteは差の84.35%を埋めました(同73.22%)。OpenAIは、フロンティア規模の計算資源があっても、このモデルが自律的にフロンティアモデルを事前学習することはできないとみています。

**安全対策:** 拒否、システムレベルの監視、オフライン検知、脅威の遮断といった多層防御。フロンティア強化学習、評価、社内Codexトラフィックの監視、研究環境の強化、モデル重みの保護、無許可の蒸留への対策などを挙げています。アラインメントや監視可能性の節は、今回の要約では確認していません。
