---
title: "Windsurfデスクトップ v3.17.16、SSH・WSLホストのgit worktreeでローカルセッションを実行可能に"
description: "Devin Desktopの更新履歴のv3.17.16では、リモートSSHおよびWSLホスト上でのgit worktreeを使ったローカルセッション、新しいSessionTitleフックイベント、デスクトップアプリからのローカルMCPサーバーへのサインインが挙げられている。"
pubDate: 2026-12-09
category: windsurf
type: news
tags: [Windsurf, Devin Desktop, Worktree, フック, MCP]
source: https://docs.devin.ai/desktop/changelog
draft: false
importance: low
---

Windsurfの更新履歴に代わるDevin Desktopの更新履歴の2026年12月9日付エントリ(v3.17.16)には、次の変更が記載されています。

- Devin Localのセッションを、リモートSSHおよびWSLホスト上のgit worktreeで実行できます。
- セッションメニューにプラグインが一覧表示され、必須プラグインのインストール失敗が表示されます。
- 生成されるセッションタイトルをフックで変更できる`SessionTitle`フックイベントを追加。
- クラウドのセットアップでBlueprintのシークレットが表示され、メモリファイル内のローカルパスは伏せ字になります。より大きなプラグインにも対応します。
- ローカルMCPサーバーへのサインインをDevin Desktopから開け、再認証オプションも用意されました。
- ウィンドウタブの切り替えの高速化、コンポーザーに貼り付けた改行の保持などの修正も含まれます。
