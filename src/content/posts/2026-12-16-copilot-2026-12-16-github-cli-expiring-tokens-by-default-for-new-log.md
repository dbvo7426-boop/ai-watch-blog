---
title: "GitHub CLI、新規サインインで有効期限付きトークンが既定に"
description: "GitHub CLI 2.108以降、ブラウザーのデバイスフローによるgh auth loginは、自動更新される短命のOAuthトークンを既定で要求します。"
pubDate: 2026-12-16
category: copilot
type: news
tags: [GitHub CLI, OAuth, セキュリティ, トークン]
source: https://blog.github.com/changelog/2026-12-16-github-cli-expiring-tokens-by-default-for-new-logins-ga/
draft: false
importance: medium
---

GitHub CLI 2.108以降、ブラウザーのOAuthデバイスフローで `gh auth login` を実行すると、有効期限付きの短命なOAuthアクセストークンが既定で要求されます。CLIが必要に応じて自動更新するため、サインイン状態を保ちつつ、トークンが漏えいした場合に使える期間を短くできます。有効期限付きトークンは2026年10月からオプトインで提供されていました。具体的なトークンの有効期間は発表では明らかにされていません。

## 必要な対応

- **既存の認証情報**は自動では変わりません。`gh auth logout` のあと `gh auth login` を実行するよう推奨されています。`--expiring` フラグは不要になりました。
- **HTTPS経由のGit:** `gh auth setup-git` を実行し、GitHub CLIを認証情報ヘルパーにすると、Git用のトークンも更新できます。認証情報キャッシュ系ヘルパーが有効期限付きトークンを保存しないよう、Git 2.46以降が推奨されます。
- **スクリプトと拡張機能:** トークンが必要なときは、キャッシュせず `gh auth token` を呼び出してください。CLIは自身が持つトークンは更新できますが、スクリプトが保存したコピーは更新できません。

## 提供範囲

- github.com、ghe.com、GitHub Enterprise Server 3.23以降で利用できます。それ以前のGHESでは有効期限のないトークンになります。
- 対象は新規のOAuthサインインのみで、自分で指定したトークンには影響しません。
- 無効にするには `gh auth login --no-expiring` を使うか、CLI設定で `expiring_credentials` を `disabled` にします。`--expiring` フラグは非推奨です。

フィードバックやトラブルシューティングは、cli/cliリポジトリに固定されている有効期限付きトークンのIssueを参照してください。
