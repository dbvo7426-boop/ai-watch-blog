---
title: "Visual Studio向けGitHub Copilot、11月アップデート"
description: "Visual Studio 2026の11月アップデートで、コンテキスト・権限・ツールの制御が強化され、AIによるGitの競合解決やプルリクエストのChange Groupsが加わりました。"
pubDate: 2026-12-07
category: copilot
type: news
tags: [GitHub Copilot, Visual Studio, MCP, プルリクエスト]
source: https://blog.github.com/changelog/2026-12-07-github-copilot-in-visual-studio-november-update-2/
draft: false
importance: medium
---

GitHubは、Visual Studio 2026向けGitHub Copilotの11月アップデートを公開しました。コンテキスト、権限、ツールをこれまでより細かく制御できます。

## 主な内容

- **Copilot Chat:** 新しいチャット体験が対象アカウントで既定になりました。会話モードとツール権限を個別に設定でき、複数タブ、エディターのコンテキスト、Copilotの信頼済みパス、ユーザーエージェントの共有ストレージにも対応します。
- **指示ファイル:** AI Customizationでリポジトリや組織のガイダンスを閲覧し、指示の取得元を確認して、ファイルを開いて編集できます。新しいチャットセッションやカスタムエージェントにも組織の指示が渡されます。
- **スキル:** ソリューション、リポジトリ、ユーザー、組み込みの各場所にあるスキルを確認し、個別に有効・無効を切り替えられます。メニューから`SKILL.md`の編集も可能です。
- **MCPサーバー:** サーバーのツールを検索し、1つずつ有効・無効にできます。AI Customizationでは、プロンプト、リソース、読み取り専用の指示を確認し、設定の更新や保存済み認証の取り消しも行えます。
- **クラッシュダンプのデバッグ:** ダンプのサマリーページからCopilotの分析を開始でき、例外や非同期のハングなどを調べられます。
- **Gitの競合解決:** Git Changes、マージエディター、ブランチのマージダイアログからAuto Resolveを開始できます。Copilotが判断と理由を要約し、結果を確認したうえでステージとマージを完了します。
- **Change Groups:** 大きなプルリクエストで、関連する変更をタグ、要約、レビューのガイド、進捗管理とともにまとめます。
- **プルリクエストの改善:** 公式SDKエージェントを使うセッションでは、番号を指定してプルリクエストを開くよう依頼できます。組み込みのReviewsサブエージェントは、それをVisual Studioで開いたり、レビューウィンドウで開いているプルリクエストを特定したりできます。

## 提供状況

Free、Student、Pro、Pro+、Max、Business、Enterpriseの全プランで利用できます。バージョンやビルド番号は公表されていません。最新の更新はInsidersチャンネルで提供されます。
