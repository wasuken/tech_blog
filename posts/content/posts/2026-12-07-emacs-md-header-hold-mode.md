---
title: "Markdownの先頭YAMLヘッダを1行に畳むEmacsマイナーモードを作る"
date: 2026-12-07T21:00:00+09:00
draft: true
ai_assisted: true
tags: ["Emacs", "Markdown"]
categories: ["技術"]
description: "markdown-ts-modeで、カーソルが外にある間はヘッダを畳むmd-header-fold-mode"
---

雑メモなので、調べたことと決めた仕様だけ残す。

## TL;DR

- Markdown先頭のYAMLヘッダを、カーソルが外にある間は1行に畳むマイナーモード `md-header-fold-mode` を作る
- **バッファの中身は変えず、見た目だけを畳む**
- 表形式の整形は後回し

## 動機

MarkdownでYAMLヘッダをよく書く。Centaur Emacsはカーソルが離れた所を整形表示してくれるので、ヘッダもそれらしく見せたい。

手元の構成(`C-h m` で確認)は次のとおり。

- `markdown-ts-mode`
- `markdown-ts-appear-mode`
- `md-comment-fold-mode`([自作](https://github.com/wasuken/md-comment-fold.el)。HTMLコメントを畳む)

## 調べたこと

[Centaurの設定](https://github.com/seagle0128/.emacs.d/blob/master/lisp/init-markdown.el)を見ると、Emacs 31以降でtree-sitterが使える場合に、`markdown-ts-mode` と `markdown-ts-appear` を組み合わせている。

[markdown-ts-appear](https://github.com/unship/markdown-ts-appear)は、カーソル位置の要素だけ原文を見せるマイナーモード。READMEにfront matterの説明はない。

なお、ヘッダの色分けはyamlのtree-sitter文法を入れれば効くとのこと([解説記事](https://rahuljuliato.com/posts/markdown-ts-mode-emacs-31)。手元では未確認)。

似たものも探した。

| もの | 見せ方 | front matterの扱い |
|---|---|---|
| [etaf-md](https://github.com/emacs-taf/etaf-md) | 別の閲覧ビュー・プレビュー | 本文から外し、titleなど一部の項目を上部に表示 |
| [markdown-modern](https://github.com/rjprins/markdown-modern) | バッファ内で整形し、カーソル位置は原文 | READMEに記載なし(対応は未確認) |

**ぴったりのものは検索で見つからなかった**(無いとは言い切れない)。

## 決めたこと

### 表示形式

| 案 | 内容 | 判断 |
|---|---|---|
| A | 1行に畳む | 採用 |
| B | 表形式で整形する | 後回し |

畳んだ状態の見た目はこうする。

```
▸ ヘッダ: タイトル (日付)
```

### なぜ別モードにするのか・名前

- `md-comment-fold` には混ぜず、別モードにする
- 名前は `md-header-fold-mode`
- 最初の案は `markdown-ts-appear-` で始まる名前だったが、**他パッケージの接頭辞に見える**のでやめた
- ディレクトリ名は `.el` 付きの `md-header-fold.el/`

実装は学習対象ではなく道具扱いにして、Codex向けの指示文を作った。

### 読み込み

`use-package` の `:load-path` で読み込む。

```elisp
(use-package md-header-fold
  :ensure nil                             ; パッケージアーカイブからは取得しない
  :load-path "~/src/md-header-fold.el"    ; 置き場所は自分の環境に合わせる
  :hook (markdown-ts-mode . md-header-fold-mode))
```

## 受け入れ条件

| # | 条件 |
|---|---|
| 1 | 先頭のヘッダだけを畳む(本文中の `---` は対象外) |
| 2 | 「ヘッダ」とtitleが表示される |
| 3 | カーソルを入れると展開し、出すと畳む |
| 4 | バッファの内容と変更フラグが変わらない |
| 5 | ヘッダが無い・閉じていない・2行目以降にある・キー行が無い場合は何もしない |
| 6 | title無し、date無し、引用符付き、日本語titleで正しく表示される |
| 7 | モードを無効化すると完全に元に戻る |

## スクショ

[畳んだとき](./mdfold1.png)

普段は畳んでる。

[開いたとき](./mdfold2.png)

カーソルが上にいくと、開く。

## ハマり・注意

- フックに `md-header-fold-mode` ではなく `md-header-mode`(`fold` 抜け)を登録していた
- ファイルを開いた直後はカーソルが先頭にあるので、ヘッダは展開状態になる(仕様)

## 今後の案

- 専用のface
- `draft: true` の目印
- タグ表示
- ホバーで全項目を表示
- 表形式の表示

## 参考

- [unship/markdown-ts-appear](https://github.com/unship/markdown-ts-appear)
- [seagle0128/.emacs.d の init-markdown.el](https://github.com/seagle0128/.emacs.d/blob/master/lisp/init-markdown.el)
- [Rahul M. Juliato「An unofficial guide to markdown-ts-mode on Emacs 31」](https://rahuljuliato.com/posts/markdown-ts-mode-emacs-31)
- [emacs-taf/etaf-md](https://github.com/emacs-taf/etaf-md)
- [wasuken/md-header-fold.el](---
title: "Markdownの先頭YAMLヘッダを1行に畳むEmacsマイナーモードを作る"
date: 2026-12-07T21:00:00+09:00
draft: true
ai_assisted: true
tags: ["Emacs", "Markdown"]
categories: ["技術"]
description: "markdown-ts-modeで、カーソルが外にある間はヘッダを畳むmd-header-fold-mode"
---

雑メモなので、調べたことと決めた仕様だけ残す。

## TL;DR

- Markdown先頭のYAMLヘッダを、カーソルが外にある間は1行に畳むマイナーモード `md-header-fold-mode` を作る
- **バッファの中身は変えず、見た目だけを畳む**
- 表形式の整形は後回し

## 動機

MarkdownでYAMLヘッダをよく書く。Centaur Emacsはカーソルが離れた所を整形表示してくれるので、ヘッダもそれらしく見せたい。

手元の構成(`C-h m` で確認)は次のとおり。

- `markdown-ts-mode`
- `markdown-ts-appear-mode`
- `md-comment-fold-mode`([自作](https://github.com/wasuken/md-comment-fold.el)。HTMLコメントを畳む)

## 調べたこと

[Centaurの設定](https://github.com/seagle0128/.emacs.d/blob/master/lisp/init-markdown.el)を見ると、Emacs 31以降でtree-sitterが使える場合に、`markdown-ts-mode` と `markdown-ts-appear` を組み合わせている。

[markdown-ts-appear](https://github.com/unship/markdown-ts-appear)は、カーソル位置の要素だけ原文を見せるマイナーモード。READMEにfront matterの説明はない。

なお、ヘッダの色分けはyamlのtree-sitter文法を入れれば効くとのこと([解説記事](https://rahuljuliato.com/posts/markdown-ts-mode-emacs-31)。手元では未確認)。

似たものも探した。

| もの | 見せ方 | front matterの扱い |
|---|---|---|
| [etaf-md](https://github.com/emacs-taf/etaf-md) | 別の閲覧ビュー・プレビュー | 本文から外し、titleなど一部の項目を上部に表示 |
| [markdown-modern](https://github.com/rjprins/markdown-modern) | バッファ内で整形し、カーソル位置は原文 | READMEに記載なし(対応は未確認) |

**ぴったりのものは検索で見つからなかった**(無いとは言い切れない)。

## 決めたこと

### 表示形式

| 案 | 内容 | 判断 |
|---|---|---|
| A | 1行に畳む | 採用 |
| B | 表形式で整形する | 後回し |

畳んだ状態の見た目はこうする。

```
▸ ヘッダ: タイトル (日付)
```

### なぜ別モードにするのか・名前

- `md-comment-fold` には混ぜず、別モードにする
- 名前は `md-header-fold-mode`
- 最初の案は `markdown-ts-appear-` で始まる名前だったが、**他パッケージの接頭辞に見える**のでやめた
- ディレクトリ名は `.el` 付きの `md-header-fold.el/`

実装は学習対象ではなく道具扱いにして、Codex向けの指示文を作った。

### 読み込み

`use-package` の `:load-path` で読み込む。

```elisp
(use-package md-header-fold
  :ensure nil                             ; パッケージアーカイブからは取得しない
  :load-path "~/src/md-header-fold.el"    ; 置き場所は自分の環境に合わせる
  :hook (markdown-ts-mode . md-header-fold-mode))
```

## 受け入れ条件

| # | 条件 |
|---|---|
| 1 | 先頭のヘッダだけを畳む(本文中の `---` は対象外) |
| 2 | 「ヘッダ」とtitleが表示される |
| 3 | カーソルを入れると展開し、出すと畳む |
| 4 | バッファの内容と変更フラグが変わらない |
| 5 | ヘッダが無い・閉じていない・2行目以降にある・キー行が無い場合は何もしない |
| 6 | title無し、date無し、引用符付き、日本語titleで正しく表示される |
| 7 | モードを無効化すると完全に元に戻る |

## スクショ

[畳んだとき](./mdfold1.png)

普段は畳んでる。

[開いたとき](./mdfold2.png)

カーソルが上にいくと、開く。

## ハマり・注意

- フックに `md-header-fold-mode` ではなく `md-header-mode`(`fold` 抜け)を登録していた
- ファイルを開いた直後はカーソルが先頭にあるので、ヘッダは展開状態になる(仕様)

## 今後の案

- 専用のface
- `draft: true` の目印
- タグ表示
- ホバーで全項目を表示
- 表形式の表示

## 参考

- [unship/markdown-ts-appear](https://github.com/unship/markdown-ts-appear)
- [seagle0128/.emacs.d の init-markdown.el](https://github.com/seagle0128/.emacs.d/blob/master/lisp/init-markdown.el)
- [Rahul M. Juliato「An unofficial guide to markdown-ts-mode on Emacs 31」](https://rahuljuliato.com/posts/markdown-ts-mode-emacs-31)
- [emacs-taf/etaf-md](https://github.com/emacs-taf/etaf-md)
- [el](https://github.com/emacs-taf/etaf-m))
  ---
title: "Markdownの先頭YAMLヘッダを1行に畳むEmacsマイナーモードを作る"
date: 2026-12-07T21:00:00+09:00
draft: true
ai_assisted: true
tags: ["Emacs", "Markdown"]
categories: ["技術"]
description: "markdown-ts-modeで、カーソルが外にある間はヘッダを畳むmd-header-fold-mode"
---

雑メモなので、調べたことと決めた仕様だけ残す。

## TL;DR

- Markdown先頭のYAMLヘッダを、カーソルが外にある間は1行に畳むマイナーモード `md-header-fold-mode` を作る
- **バッファの中身は変えず、見た目だけを畳む**
- 表形式の整形は後回し

## 動機

MarkdownでYAMLヘッダをよく書く。Centaur Emacsはカーソルが離れた所を整形表示してくれるので、ヘッダもそれらしく見せたい。

手元の構成(`C-h m` で確認)は次のとおり。

- `markdown-ts-mode`
- `markdown-ts-appear-mode`
- `md-comment-fold-mode`([自作](https://github.com/wasuken/md-comment-fold.el)。HTMLコメントを畳む)

## 調べたこと

[Centaurの設定](https://github.com/seagle0128/.emacs.d/blob/master/lisp/init-markdown.el)を見ると、Emacs 31以降でtree-sitterが使える場合に、`markdown-ts-mode` と `markdown-ts-appear` を組み合わせている。

[markdown-ts-appear](https://github.com/unship/markdown-ts-appear)は、カーソル位置の要素だけ原文を見せるマイナーモード。READMEにfront matterの説明はない。

なお、ヘッダの色分けはyamlのtree-sitter文法を入れれば効くとのこと([解説記事](https://rahuljuliato.com/posts/markdown-ts-mode-emacs-31)。手元では未確認)。

似たものも探した。

| もの | 見せ方 | front matterの扱い |
|---|---|---|
| [etaf-md](https://github.com/emacs-taf/etaf-md) | 別の閲覧ビュー・プレビュー | 本文から外し、titleなど一部の項目を上部に表示 |
| [markdown-modern](https://github.com/rjprins/markdown-modern) | バッファ内で整形し、カーソル位置は原文 | READMEに記載なし(対応は未確認) |

**ぴったりのものは検索で見つからなかった**(無いとは言い切れない)。

## 決めたこと

### 表示形式

| 案 | 内容 | 判断 |
|---|---|---|
| A | 1行に畳む | 採用 |
| B | 表形式で整形する | 後回し |

畳んだ状態の見た目はこうする。

```
▸ ヘッダ: タイトル (日付)
```

### なぜ別モードにするのか・名前

- `md-comment-fold` には混ぜず、別モードにする
- 名前は `md-header-fold-mode`
- 最初の案は `markdown-ts-appear-` で始まる名前だったが、**他パッケージの接頭辞に見える**のでやめた
- ディレクトリ名は `.el` 付きの `md-header-fold.el/`

実装は学習対象ではなく道具扱いにして、Codex向けの指示文を作った。

### 読み込み

`use-package` の `:load-path` で読み込む。

```elisp
(use-package md-header-fold
  :ensure nil                             ; パッケージアーカイブからは取得しない
  :load-path "~/src/md-header-fold.el"    ; 置き場所は自分の環境に合わせる
  :hook (markdown-ts-mode . md-header-fold-mode))
```

## 受け入れ条件

| # | 条件 |
|---|---|
| 1 | 先頭のヘッダだけを畳む(本文中の `---` は対象外) |
| 2 | 「ヘッダ」とtitleが表示される |
| 3 | カーソルを入れると展開し、出すと畳む |
| 4 | バッファの内容と変更フラグが変わらない |
| 5 | ヘッダが無い・閉じていない・2行目以降にある・キー行が無い場合は何もしない |
| 6 | title無し、date無し、引用符付き、日本語titleで正しく表示される |
| 7 | モードを無効化すると完全に元に戻る |

## スクショ

[畳んだとき](./mdfold1.png)

普段は畳んでる。

[開いたとき](./mdfold2.png)

カーソルが上にいくと、開く。

## ハマり・注意

- フックに `md-header-fold-mode` ではなく `md-header-mode`(`fold` 抜け)を登録していた
- ファイルを開いた直後はカーソルが先頭にあるので、ヘッダは展開状態になる(仕様)

## 今後の案

- 専用のface
- `draft: true` の目印
- タグ表示
- ホバーで全項目を表示
- 表形式の表示

## 参考

- [unship/markdown-ts-appear](https://github.com/unship/markdown-ts-appear)
- [seagle0128/.emacs.d の init-markdown.el](https://github.com/seagle0128/.emacs.d/blob/master/lisp/init-markdown.el)
- [Rahul M. Juliato「An unofficial guide to markdown-ts-mode on Emacs 31」](https://rahuljuliato.com/posts/markdown-ts-mode-emacs-31)
- [emacs-taf/etaf-md](https://github.com/emacs-taf/etaf-md)
- [wasuken/md-header-fold.el](https://github.com/emacs-taf/etaf-md)

---
title: "Markdownの先頭YAMLヘッダを1行に畳むEmacsマイナーモードを作る"
date: 2026-12-07T21:00:00+09:00
draft: true
ai_assisted: true
tags: ["Emacs", "Markdown"]
categories: ["技術"]
description: "markdown-ts-modeで、カーソルが外にある間はヘッダを畳むmd-header-fold-mode"
---

雑メモなので、調べたことと決めた仕様だけ残す。

## TL;DR

- Markdown先頭のYAMLヘッダを、カーソルが外にある間は1行に畳むマイナーモード `md-header-fold-mode` を作る
- **バッファの中身は変えず、見た目だけを畳む**
- 表形式の整形は後回し

## 動機

MarkdownでYAMLヘッダをよく書く。Centaur Emacsはカーソルが離れた所を整形表示してくれるので、ヘッダもそれらしく見せたい。

手元の構成(`C-h m` で確認)は次のとおり。

- `markdown-ts-mode`
- `markdown-ts-appear-mode`
- `md-comment-fold-mode`([自作](https://github.com/wasuken/md-comment-fold.el)。HTMLコメントを畳む)

## 調べたこと

[Centaurの設定](https://github.com/seagle0128/.emacs.d/blob/master/lisp/init-markdown.el)を見ると、Emacs 31以降でtree-sitterが使える場合に、`markdown-ts-mode` と `markdown-ts-appear` を組み合わせている。

[markdown-ts-appear](https://github.com/unship/markdown-ts-appear)は、カーソル位置の要素だけ原文を見せるマイナーモード。READMEにfront matterの説明はない。

なお、ヘッダの色分けはyamlのtree-sitter文法を入れれば効くとのこと([解説記事](https://rahuljuliato.com/posts/markdown-ts-mode-emacs-31)。手元では未確認)。

似たものも探した。

| もの | 見せ方 | front matterの扱い |
|---|---|---|
| [etaf-md](https://github.com/emacs-taf/etaf-md) | 別の閲覧ビュー・プレビュー | 本文から外し、titleなど一部の項目を上部に表示 |
| [markdown-modern](https://github.com/rjprins/markdown-modern) | バッファ内で整形し、カーソル位置は原文 | READMEに記載なし(対応は未確認) |

**ぴったりのものは検索で見つからなかった**(無いとは言い切れない)。

## 決めたこと

### 表示形式

| 案 | 内容 | 判断 |
|---|---|---|
| A | 1行に畳む | 採用 |
| B | 表形式で整形する | 後回し |

畳んだ状態の見た目はこうする。

```
▸ ヘッダ: タイトル (日付)
```

### なぜ別モードにするのか・名前

- `md-comment-fold` には混ぜず、別モードにする
- 名前は `md-header-fold-mode`
- 最初の案は `markdown-ts-appear-` で始まる名前だったが、**他パッケージの接頭辞に見える**のでやめた
- ディレクトリ名は `.el` 付きの `md-header-fold.el/`

実装は学習対象ではなく道具扱いにして、Codex向けの指示文を作った。

### 読み込み

`use-package` の `:load-path` で読み込む。

```elisp
(use-package md-header-fold
  :ensure nil                             ; パッケージアーカイブからは取得しない
  :load-path "~/src/md-header-fold.el"    ; 置き場所は自分の環境に合わせる
  :hook (markdown-ts-mode . md-header-fold-mode))
```

## 受け入れ条件

| # | 条件 |
|---|---|
| 1 | 先頭のヘッダだけを畳む(本文中の `---` は対象外) |
| 2 | 「ヘッダ」とtitleが表示される |
| 3 | カーソルを入れると展開し、出すと畳む |
| 4 | バッファの内容と変更フラグが変わらない |
| 5 | ヘッダが無い・閉じていない・2行目以降にある・キー行が無い場合は何もしない |
| 6 | title無し、date無し、引用符付き、日本語titleで正しく表示される |
| 7 | モードを無効化すると完全に元に戻る |

## スクショ

![畳んだとき](./mdfold1.png)

普段は畳んでる。

![開いたとき](./mdfold2.png)

カーソルが上にいくと、開く。

## ハマり・注意

- フックに `md-header-fold-mode` ではなく `md-header-mode`(`fold` 抜け)を登録していた
- ファイルを開いた直後はカーソルが先頭にあるので、ヘッダは展開状態になる(仕様)

## 今後の案

- 専用のface
- `draft: true` の目印
- タグ表示
- ホバーで全項目を表示
- 表形式の表示

## 参考

- [unship/markdown-ts-appear](https://github.com/unship/markdown-ts-appear)
- [seagle0128/.emacs.d の init-markdown.el](https://github.com/seagle0128/.emacs.d/blob/master/lisp/init-markdown.el)
- [Rahul M. Juliato「An unofficial guide to markdown-ts-mode on Emacs 31」](https://rahuljuliato.com/posts/markdown-ts-mode-emacs-31)
- [emacs-taf/etaf-md](https://github.com/emacs-taf/etaf-md)
- [wasuken/md-header-fold.el](https://github.com/wasuken/md-header-fold.el)
