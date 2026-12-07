---
date: 2026-12-07T14:00:00+09:00
title: "Centaur EmacsでPuniとVerticoの削除処理が競合した調査等"
draft: false
ai_assisted: true
tags: ["Emacs", "Linux"]
categories: ["技術"]
description: "ミニバッファのパス削除が1文字ずつになった原因と、Puniの有効範囲を絞る対処"
---

Centaur Emacsのミニバッファで、ファイルパスがディレクトリ単位で消せなくなったのでその調査と対応をした。

## TL;DR

- 原因は `C-h` の設定ではなく、**`puni-global-mode` がミニバッファでもPuniを有効にして、Verticoの `DEL` を上書きしていたこと**
- ミニバッファでPuniを無効化するか、`prog-mode` だけで有効にすれば直る

## 環境

`C-h` はBackspaceとして使っている。

```elisp
;; C-h を DEL(Backspace)として扱う
(keyboard-translate ?\C-h ?\C-?)
```

Puniはグローバルで有効化していた。

```elisp
(use-package puni
  :ensure t
  :demand t
  :config
  (puni-global-mode 1)) ; すべてのバッファで有効化
```

## 症状

期待する挙動。

```text
~/dev/projects/sample/
↓ C-h
~/dev/projects/
↓ C-h
~/dev/
```

実際の挙動。

```text
~/dev/projects/sample/
↓ C-h
~/dev/projects/sample
↓ C-h
~/dev/projects/sampl
```

地味だが、頻繁にファイルを開く人間にはかなり不便。

## 原因

Centaur Emacsの `init-completion.el` では、Verticoに次のキーが設定されている。

```elisp
("DEL" . vertico-directory-delete-char)
("M-DEL" . vertico-directory-delete-word)
```

`vertico-directory-delete-char` は、ファイル名の入力中でカーソル直前が `/` なら、ディレクトリ単位で削除する。それ以外は通常の文字削除になる。

一方、Puniの `puni-mode-map` も同じキーを持っている。

| キー | Vertico | Puni |
|---|---|---|
| `DEL` | `vertico-directory-delete-char` | `puni-backward-delete-char` |
| `M-DEL` | `vertico-directory-delete-word` | `puni-backward-kill-word` |

### なぜPuniが勝つのか

**Emacsでは、マイナーモードのキーマップがローカルキーマップより優先される。** Verticoのキーはミニバッファのローカル側、Puniのキーはマイナーモード側なので、両方あるとPuniが使われる。

### 最小構成で確認

`emacs -Q`（Emacs 29.3、Centaurなし）にVerticoとPuniだけを読み込み、ファイル名入力で `/` の直後に `DEL` を押して比較した。

| 構成 | ミニバッファの `puni-mode` | `DEL` の関数 | 結果 |
|---|---|---|---|
| `puni-global-mode` のみ | 有効 | `puni-backward-delete-char` | `/` だけ消える |
| ミニバッファで無効化 | 無効 | `vertico-directory-delete-char` | ディレクトリ単位で消える |
| `prog-mode` のみ有効 | 無効 | `vertico-directory-delete-char` | ディレクトリ単位で消える |

## Puniとは

括弧やクォートの対応を保ったまま、削除や移動ができる構造的編集のパッケージ。Lisp専用ではない。

| キー | 機能 |
|---|---|
| `DEL` | 構造を維持した後方削除 |
| `C-d` | 構造を維持した前方削除 |
| `C-k` | 構造を考慮した行削除 |
| `C-w` | 構造を考慮した範囲削除 |
| `C-M-f` / `C-M-b` | 式単位で前方 / 後方移動 |
| `C-c DEL` | 構造を無視した強制削除 |

## 対処

### 方法1：ミニバッファだけPuniを無効化する

```elisp
(use-package puni
  :ensure t
  :demand t
  :hook (minibuffer-setup . puni-disable-puni-mode) ; ミニバッファは対象外
  :config
  (puni-global-mode 1))
```

### 方法2：プログラミング時だけPuniを有効化する

```elisp
(use-package puni
  :ensure t
  :hook (prog-mode . puni-mode)) ; prog-mode派生のバッファだけ
```

| 方法 | Puniが効く範囲 | 向いている場合 |
|---|---|---|
| 1 | ミニバッファ以外すべて | 今の使い勝手を変えたくない |
| 2 | `prog-mode` 派生のみ | 構造的編集はコードを書くときだけでいい |

個人的には方法2の方がシンプルだと思う。ただしテキスト系など `prog-mode` 派生でないバッファでは効かなくなる。`M-:` の式入力でもPuniを使いたければ、[PuniのREADME](https://github.com/AmaiKinono/puni)の例のように `eval-expression-minibuffer-setup` もフックに足す。

どちらの方法でも、`C-h` の設定は変えなくていい。

## まとめ

**便利でも何でもグローバルに有効化せず、必要な場所に絞る。** キーが意図しない挙動をしたら、グローバルなマイナーモードを疑うとよい。`C-h k` が使えない環境なら、`M-x describe-key`（または `F1 k`）で実際に呼ばれる関数を確認できる。

## 参考

- [init-completion.el - Centaur Emacs（Vincent Zhang / seagle0128）](https://github.com/seagle0128/.emacs.d/blob/master/lisp/init-completion.el)
- [Puni（Hao Wang / AmaiKinono）](https://github.com/AmaiKinono/puni)
- [vertico-directory.el - Vertico（Daniel Mendler / minad）](https://github.com/minad/vertico/blob/main/extensions/vertico-directory.el)
