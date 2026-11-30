---
title: "既存のEmacsの設定を全部捨ててCentaur移行した && 邪魔で自作パッケージを書いた"
date: 2026-11-30T21:00:00+09:00
draft: false
ai_assisted: true
tags: ["Emacs", "Markdown", "個人開発", "Linux"]
categories: ["技術"]
description: "自前のEmacs設定を捨ててCentaur Emacsに移行し、足りない所を補った話と残った不満(Markdownの HTMLコメント)を md-comment-fold.el で潰した雑メモ。古い .elc で困ったりした。"
---

雑メモ

構成は荒め。次に自分が見返したとき用。

## TL;DR

- 積もりに積もったEmacs設定を全部捨てて、Centaur Emacsに移行した(2026-11-26)
- 足りない所は少なかった。差分は `custom-post.el` に寄せた
- 最後に残った不満は、Markdown内の `<!-- -->` が読むときに邪魔なこと。**消さずに見えなくする**ために `md-comment-fold.el` を書いた
- 山場は「コードは正しいのに動かない → 古い `.elc` が勝っていた」。ここだけ覚えておけば十分

## 1. 棚卸し

設定が積もって、何が何のために入っているのか自分で説明できなくなっていた。

特に地味に効いたのが、自作の `mypackages` ロード機構。`use-package` で括れないので、個別設定があちこちに散る。結局この機構ごと消した。

dotfilesの構成はこんな感じだった。

```text
dotfiles/emacs/
├── init.el
├── packages/*.el      # パッケージごとの設定
└── mypackages/*       # 自作。gitignore対象
```

## 2. 全部捨ててCentaur Emacsへ

自分で組むのをやめて、土台を借りる判断をした。差分は `custom-post.el` に寄せている。

- [Centaur Emacs](https://seagle0128.github.io/.emacs.d/)

## 3. Centaurに足りない所を補う

補ったものを箇条書きで流す。

## 3. Centaurに足りない所を補う

補ったものを箇条書きで流す。差分は全部 `custom-post.el` に置いている。

- **日本語入力(mozc)**: `use-package` で入れて、`default-input-method` を `japanese-mozc` にした。メニューやキーから `mozc-mode` を直接呼ぶので、`:commands` で autoload を作っておく必要がある(`:config` は遅延されるので、`default-input-method` は `:init` に置いた)
- **ターミナル内のIME**: `ghostel-mode` のフックに `ghostel-ime-mode` を掛けた
  - かなり不具合起こしてたのでほぼ死んでる設定。いつか直すかも。無理なら消す
- **markdown-ts-mode から eglot を外した**: `eglot-server-programs` から `markdown-ts-mode` 向けの定義を `cl-remove-if` で消している
- **マシン固有の設定を分離**: `custom-local.el` があれば読む(`(load ... t)` で、無くてもエラーにしない)

自作の `md-comment-fold` もここに入っているが、これは5節で書く。

## 4. Markdownへの不満(自分の都合なので仕方ない)

仕事でメモが溜まる。AIが吐く文書や `ARCHITECTURE.md` に `<!-- arch:... -->` が大量に混ざる。

読むときは邪魔。でも消すと生成元との整合が崩れる。だから欲しいのは「削除」ではなく**消さずに見えなくする**ことだった。

これはEmacsやMarkdownの欠陥ではなく、完全に自分の使い方の都合。仕方ない。

## 5. 自作: md-comment-fold.el

`<!-- -->` を overlay の `display` プロパティで `§` に畳む。point が中に入ると展開する。バッファ自体は一切いじらないので、生成元との整合は崩れない。

設定はこう。

```elisp
(use-package md-comment-fold
  :ensure nil                                ; パッケージ管理には任せない
  :load-path "~/src/md-comment-fold.el"      ; ローカルcloneを直接読む
  :hook (markdown-ts-mode . md-comment-fold-mode))
```

- リポジトリ: [wasuken/md-comment-fold.el](https://github.com/wasuken/md-comment-fold.el)

### 5-1. ハマったところとか

雑にまとめると全部で8件。

| # | 症状 | 原因 | 直し方 |
|---|---|---|---|
| 1 | 結合が効かない。`§` が行ごとに分かれて出る | 古い `.elc` が `.el` より優先して読まれていた。`symbol-file` が `.elc` を指していた | `rm *.elc` と `(setq load-prefer-newer t)` |
| 2 | READMEに書いた `<!-- -->` まで畳まれる | コードブロック・インラインコードを除外していなかった | fenced / inline code の範囲を除外。tree-sitterの `code_span` などでも判定 |
| 3 | 行頭の3連バッククォートでフェンス判定がずれる | フェンスの偶奇で数える雑な実装が、行頭の3連バッククォートを数え違えた | 開始と終了のペアで判定する方式に変更 |
| 4 | 本物のコメントが畳まれず素通りする | マッチ終端から走査を再開して、本物を飲み込んでいた | 走査の再開位置を修正 |
| 5 | `:vc` で入れると動かない | straight / always-ensure の既定と衝突 | `:straight` レシピ、`:ensure nil` + `:vc`、または `:load-path` でローカルclone |
| 6 | `markdown-ts-mode` のフックが発火しなかった | モードがそもそも起動していなかった | モード起動を確認してからフックを疑う |
| 7 | 連続コメントが `§ § §` と並ぶ | 1件ずつoverlayを作っていた | 隣接(間が空白・改行のみ)なら1グループにして1つのoverlayにする |
| 8 | (別件)straightのcloneが `could not read Username` で失敗 | リポジトリ名のタイポ(`lifesycle`)。privateリポジトリを疑ったのは誤診 | 綴りを直す |

#### 「コードは正しいのに動かない」

結合ロジックを直したのに、`§` が行ごとに分かれて出続けた。コードを何度読み返しても合っている。

疑いを変えて `symbol-file` で関数の出どころを見たら、`.el` ではなく `.elc` を指していた。**古いバイトコードが、書き換えた `.el` に勝っていた**わけ。

Emacsの `load` は、既定では `.elc` を先に探す。サフィックスの探索順は `.elc` → `.el` → …で、`.elc` があればそれを読む。`load-prefer-newer` を non-nil にすると、新しい方のファイルを選ぶようになる。([Emacs Lisp Manual: How Programs Do Loading](https://www.gnu.org/software/emacs/manual/html_node/elisp/How-Programs-Do-Loading.html))

直し方は二段構え。

```elisp
;; 古い .elc を消した上で、.el の方が新しければ .el を読ませる
(setq load-prefer-newer t)
```

```bash
# 作業ディレクトリに残った古いバイトコードを消す
rm *.elc
```

**`.el` を直したのに挙動が変わらないときは、コードより先に「何が実際に読まれているか」を疑う。**

### その他メモ

- #2・#3 は、README自身に書いた `<!-- -->` が畳まれて気づいた。自分で自分のツールに食われるやつ
- #6 は、フックが悪いんじゃなくてモードが起動していなかっただけ。順番に確認するのが大事

## 7. まとめ

| 項目 | どうなったか |
|---|---|
| 全部捨てる | 身軽になった |
| 足りない所 | 少なかった |
| 残った不満 | 自作で潰せた |


## 参考

- [md-comment-fold.el](https://github.com/wasuken/md-comment-fold.el)
- [Centaur Emacs](https://seagle0128.github.io/.emacs.d/)
- [Emacs Lisp Manual: How Programs Do Loading](https://www.gnu.org/software/emacs/manual/html_node/elisp/How-Programs-Do-Loading.html)
