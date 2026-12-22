---
title: "OpenAIがGPT-6.2 Cyberを発表 Daybreak Redの一部顧客向けに提供"
description: "脆弱性の悪用コードの発見とバグの修正で最も強力とするモデルを、Amazon Bedrock経由を含めDaybreak Redの一部顧客に提供する。GPT-6.3 Astraは拒否を減らしてDaybreak Red全顧客に開放された。"
pubDate: 2026-12-21
category: chatgpt
type: news
tags: [OpenAI, GPT-6.2 Cyber, Daybreak, サイバーセキュリティ]
source: https://openai.com/index/introducing-gpt-6-2-cyber/
importance: medium
---

OpenAIは、セキュリティチーム向けのプログラムDaybreakで、GPT-6.2 Cyberとサイバー分野で重要なモデルを発表しました。ページ本文に日付の明記はなく、OpenAIのニュース一覧では2026年12月21日付です。

**利用条件**
- GPT-6.2 Cyberは、エクスプロイトの発見、バグの修正、自ら作った修正のレッドチーミングで最も強力なモデルとされ、Amazon Bedrock経由を含め、Daybreak Redの一部の顧客が利用できます。
- GPT-6.3 Astraは、拒否を減らした形でDaybreak Redの全顧客が使えます。ただし一部の攻撃的なセキュリティ作業では引き続き制限されます。
- Daybreak Blueの招待者は、GPT-6 AstraとGPT-6.1 Solを拒否を減らした形で試せます。OpenAIは最新モデルをさらにDaybreak Blueへ広げる予定です。
- バイナリスキャンは設計パートナー向けの限定プレビューです。Daybreak for Cryptographyは、申込フォームのあるパイロットです。

**OpenAIが示した結果**
- ExploitBench Plus: GPT-6.2 Cyberは82.7%で任意コード実行に至り、Gemini Titaniumは63.5%、Mythos 5.2は36.5%でした。出力トークンはGemini側の5分の1以下です。
- GPT-6.2 CyberとGPT-6.3 Astraはどちらも、ExploitGymの試行の75%超、Binary ExploitBenchの90%超で動作するエクスプロイトを作りました。
- RemoteExploitBench(最大の推論努力): GPT-6.2 Cyberは全タスクを完了、GPT-6.3 Astraは0%でした。
- 最大の推論努力でのExploitGymでは、GPT-6.2 Cyberは通常設定で78.3%、ASLRやスタックカナリアなどの防御を加えても75.4%で、低下は2.9ポイントでした。GPT-6 Cyberは13.7ポイント低下しています。
- OpenAIは、6件の脆弱性を連鎖させてネットワークセキュリティ機器のリモートroot権限を得た例を挙げ、ベンダーには協調的開示で報告したとしています。

**安全対策**: アカウントセキュリティの強化、悪用の監視の改善、承認済みユーザーでも高リスクな行為を止める制御、不正な申請の検出強化を挙げています。暗号や暗号解読の作業には追加の安全対策があり、正当な研究も止める可能性があります。

**明らかにされていない点**: 価格、承認の基準、各プログラムの顧客数、伏せられた脆弱性の詳細は示されていません。評価手法の詳細はシステムカードに委ねられています。
