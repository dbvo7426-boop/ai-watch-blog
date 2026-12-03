---
title: "GitHub、フラグメント付きOAuthリダイレクトURIを2027年2月1日から拒否"
description: "github.comで、リダイレクトURIにURLフラグメントを含むOAuth認可リクエストが、OAuthアプリとGitHub Appsで拒否される。"
pubDate: 2026-11-30
category: copilot
type: news
tags: [GitHub, OAuth, GitHub Apps, セキュリティ, 廃止]
source: https://blog.github.com/changelog/2026-11-30-deprecating-redirect-uri-fragments-for-oauth-and-github-apps/
draft: false
importance: medium
---

GitHubは、2027年2月1日から、リダイレクトURIにURLフラグメント(`#` 以降の部分)を含むOAuth認可リクエストを拒否すると発表しました。開発者は、その日までにコールバックURLからフラグメントを取り除く必要があります。

**理由**

フラグメントはOAuth 2.0仕様(RFC 6749 3.1.2.3節)に含まれず、リダイレクト時に認可コードやトークンを横取りするために使われる可能性があります。

**影響を受ける対象**

GitHub AppまたはOAuthアプリのコールバックURLに `#` フラグメントを含むアプリです。変更はFree、Team、Enterprise Cloudプランのgithub.comに適用され、GitHub Enterprise Serverは対象外です。

**強制適用の前に**

開発者はアプリ設定に警告が表示され、影響を受けるアプリ経由でサインインするユーザーには注意メッセージが表示されます。

登録済みアプリのコールバックURLを今のうちに確認してください。GitHub Docsには、GitHub Appsのユーザー認可コールバックURLと、OAuthアプリのリダイレクトURLの説明があります。
