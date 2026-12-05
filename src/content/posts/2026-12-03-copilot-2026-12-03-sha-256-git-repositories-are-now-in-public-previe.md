---
title: "GitHubでSHA-256のGitリポジトリがパブリックプレビューに"
description: "github.comとデータレジデンシー対応のGitHub Enterprise Cloudで、SHA-1の代わりにSHA-256を使うリポジトリを作成できる。"
pubDate: 2026-12-03
category: copilot
type: news
tags: [GitHub, Git, SHA-256, リポジトリ, パブリックプレビュー]
source: https://blog.github.com/changelog/2026-12-03-sha-256-git-repositories-are-now-in-public-preview/
draft: false
importance: medium
---

SHA-256を使うGitリポジトリのサポートが、github.comとデータレジデンシー対応のGitHub Enterprise Cloudでパブリックプレビューになりました。

**背景**

Gitは従来SHA-1を使ってきましたが、SHA-1には既知の弱点があります。SHA-256リポジトリはGit 2.30(2020年12月)から利用でき、Git 3.0では新規リポジトリのデフォルトになる予定です。

**仕組み**

- リポジトリ作成時に、Webインターフェースまたは GitHub API で SHA-1 か SHA-256 を選べます。
- 選択は後から変更できず、既存のリポジトリはSHA-1のままです。
- クローン時には、Gitがそのリポジトリのハッシュアルゴリズムを自動的に使います。
- SHA-256のオブジェクトIDは16進64文字で、SHA-1の40文字より長くなります。

**切り替える前に**

- Git 2.30以降を使うこと
- libgit2など他のGit実装がSHA-256に対応しているか確認すること
- 両方のID長を扱えるようツールを更新すること
- REST APIでリポジトリのハッシュアルゴリズムを確認できます。

フィードバックは、SHA-256リポジトリのコミュニティディスカッションで受け付けています。
