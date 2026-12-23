---
title: AIナレッジベース用のオブシディアンプラグイン
title_en: Obsidian Plugins for AI knowledge base
pubDate: 2026-12-22T10:35
description: Introduce my favorite Obsidian plugins after six months of using an AI knowledge base.
tags:
  - Blog
url: obsidian_plugin
---

# <!--en-->
# What is knowledge base
I create AI knowledge base with Obsidian(However personally, I think "knowledge base" or "second brain" are sound a bit too fancy to me. So I called my AI knowledge base, "Takuma Mr.2". I like this name so I use that name in this article).

Basically LLMs include ChatGPT can't reference past chat information. So if I ask to AI about what we did yesterday, they can't answer(Recently some AI can hold your information and when AI answer, it can use your background. But these information that can hold is limited).

The basic idea of knowledge base is store informations that get in our life to one place and we asked AI to help us.

A lot of community plugins are available in Obsidian, these makes Obsidian more useful and easer to use. Today I will introduce Community plugin that uses in Takuma Mk.2.

# 3 plugins I use
### 1. Git
I use Takuma Mk.2 both Windows and Mac. So I wanted way that sync at regular intervals. Obsidian sync is official plugin as published from Obsidian, but I didn't want use money, that's why I looked for free service. Then I founded that way that sync with GitHub.

I sync once interval 10 minutes. This plugin commit, push and pull from repository automatically. It sync in 10 minutes, so I can't edit both sides in same time. For now, though, I think this is good enough.
### 2. Claudian
Takuma Mk.2 is a AI knowledge base, so we need built in AI. Of cause use terminal is good way, but if I ask AI in Obsidian, its more confutable.
Claudian can use much providers like Codex, Claude Code, Antigravity, DeepSeek.
If you're using multiple AI, it works very well.

### 3. Full Calendar Remastered
Personally the most important thins of AI knowledge base is it knows our schedules. Because if AI make perfect plans for us, in the end it's human who actually do that work. So we need to let AI know humans schedule. It's fine for AI if you create a table, but it's hard to read to us. Full Calendar Remastered has GUI that ordinary calendar app's look, but also AI can directly read and edit.
# <!--ja-->

# ナレッジベースとは
僕はObsidianを使ってAIナレッジベースというものを作っている。(ただ「ナレッジベース」だとか「セカンドブレイン」といったワードは少々カッコつけ過ぎといった印象がある。そのため僕は自分のAIナレッジベースのことを「拓真2号」と呼んでいる。個人的に気に入っている名前のためこの記事ではこの名前を使うことにする)

ChatGPTを含むLLMは基本的に過去の情報を参照することができない。そのため昨日話していた内容を新しいチャットで聞いたとしても覚えていない（最近は徐々に改善しつつあるが、すべての情報が残っているわけではなく、一部の重要な情報だけに限られている）。
僕たちが生活する中で得る色んな情報を一つの場所に保存しておき、AIに拾ってもらおうというのがナレッジベースの概要だ。

Obsidianには色々なプラグイン（拡張機能）が存在し、入れるとObsidianを使いやすくすることができる。
今回はあなたの2号の作り方というわけではなく、僕が拓真2号を運用するうえで必要不可欠なプラグインを紹介する。
# 僕が使っている3つの代表的なプラグイン
### 1. Git(GitHubに自動でバックアップ)
僕は拓真2号をWindowsとMacの両方で使っている。そのため適切な間隔で自動同期してくれるシステムが必要だった。Obsidianが公式に提供しているObsidian Syncというサブスクリプションの自動同期システムもあるが、僕はなるべくお金を使いたくなかったため、無料で使えるものを探した。そこで見つけたのがGitHubを使って同期するという方法だ。

僕は設定で10分に一回リポジトリへのコミット・プッシュとプルをまとめて行うようにしている。同時編集などはできないが、今のところその予定はないため十分に僕の目的を満たしている。
### 2. Claudian(AIをVaultの中で使う)
拓真2号はAIナレッジベースなのだからAIは不可欠だ。ターミナルから起動しても良いけど、Obsidianの中から直接話しかけられたほうが便利だ。
ClaudianはAntigravity, Codex, Claude Code, DeepSeekといったプロバイダを使用することができる。
もしあなたが複数のAIを使い分けているのならこのプラグインは最適な選択肢になるだろう。
### 3. Full Calendar Remastered(カレンダー)
僕が考える個人用AIの最も大事な機能は予定を把握してくれていることだ。いくらAIが適切なプランを立てられるとしても、それを実行するのは人間だ。だから適切な計画を立てさせるためにはきちんと人間の予定を知らせておく必要がある。単に表を作ってそこに順番に書き込んでいてもAIにとってはなんの不自由もないが、人間にとってそれは少し読みにくい。Full Calendar Remasteredは通常のカレンダーアプリに近いGUIを持ちながらAIが読み書きをすることができる。