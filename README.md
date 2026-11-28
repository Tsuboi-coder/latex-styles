# latex-styles

LuaLaTeX 向けの再利用可能な個人用スタイル集です。スタイル・サンプル・スタイル固有テストを管理し、コンパイル環境そのものは含みません。

本リポジトリは [`latex-env`](https://github.com/Tsuboi-coder/latex-env) が提供する Docker 環境に対して開発・テストしています。依存関係は次の一方向です。

```text
latex-styles ── tested against / requires ──> latex-env のビルド環境
```

`latex-env` は本リポジトリなしでも利用できます。また、下記の要件を満たす同等の環境であれば `latex-env` 以外でもスタイルを利用できます。

## 必要な環境

- LuaLaTeX
- TeX Live 2026
- `latexmk`
- LuaTeX-ja
- Python 3 と Pygments（`minted` を使う文書）
- `-shell-escape`（`minted` を使う文書だけ）
- macOS システムフォントのマウント（一部スタイルだけ）

## 構成

```text
latex-styles/
├── texmf/tex/latex/latex-styles/  # パッケージ本体
├── examples/
│   └── document/
│       ├── book1/           # 書籍スタイルの使用例
│       └── article1/        # 通常文書スタイルの使用例
├── tests/
│   ├── document/            # 書籍・通常文書の動作確認
│   └── beamer/              # Beamer の動作確認
└── docs/                    # フォント設定などの補足
```

主なパッケージとプラットフォーム依存は次のとおりです。

| パッケージ | 用途 | macOS フォント |
| --- | --- | --- |
| `book1` | 日本語・英語書籍の言語、余白、フォントを組み合わせるプリセット | ヒラギノ、または Times New Roman + Helvetica Neue（`font=none` では不要） |
| `article1` | 日本語・英語articleの言語、余白、フォントを組み合わせるプリセット | ヒラギノ、または Times New Roman + Helvetica Neue（`font=none` では不要） |
| `hiragino-base` | 通常文書のヒラギノプリセット | 必要 |
| `hiragino-slides` | Beamer のヒラギノプリセット | 必要 |
| `beamer-design-ff-aug` | Frankfurt ベースの Beamer デザイン | 必要 |
| `beamer-design-topline` | 左上見出し・右上ページ番号・アクセント線を持つ16:9 Beamer デザイン | 不要 |
| `dresden-cleaned` | Dresden のナビゲーションを上部1本帯と右下ページ番号だけに整理したデザイン | 必要 |
| `madrid-cleaned` | Madrid をベースに、ヒラギノ書体とページ番号だけのフッターを適用 | 必要 |
| `marp-beamer-design-flow` | Marp と寸法を揃えた Beamer デザイン | 任意（フォールバックあり） |

`teststyle.sty` は数式・化学式の共有 TEXMF 読み込みを確認するテスト用パッケージです。

## `latex-env` から使う

`LATEX_STYLES_ROOT` には、このリポジトリ直下の `texmf` を指定します。

```shell
export LATEX_STYLES_ROOT="$HOME/Documents/Repository/latex-styles/texmf"
```

その後、文書のあるディレクトリから `latex-env` のラッパーを呼び出します。

```shell
/absolute/path/to/latex-env/scripts/latexmk-docker -lualatex document.tex
```

文書からは通常のパッケージと同様に読み込めます。

```tex
\usepackage[language=japanese,layout=standard]{book1}
```

16:9のBeamerで、左上の見出し、右上のページ番号、その下のアクセント線を使用する場合は次のように読み込みます。既定色は青です。

```tex
\documentclass[aspectratio=169]{beamer}
\usepackage{hiragino-slides} % 必要な場合のみ
\usepackage{beamer-design-topline}
```

緑、赤、黄へ変更するには `color` オプションを指定します。`color=purple!80!black` のようなxcolorの色指定も利用できます。

```tex
\usepackage[color=green]{beamer-design-topline}
% color=red, color=yellow も利用可能
```

文書内で色を切り替える場合は `\settoplinecolor{red}` を使います。

`Dresden`を簡素化し、現在のsectionだけを上部の1本帯へ表示する場合は `dresden-cleaned` を読み込みます。フッター帯はなく、右下に現在ページ数と総ページ数だけを表示します。日本語・欧文フォントには `hiragino-slides` の設定が自動的に適用されます。

```tex
\documentclass[aspectratio=169]{beamer}
\usepackage{dresden-cleaned}
```

`Madrid`をベースに、フッターを右下の分数形式ページ番号だけにする場合は `madrid-cleaned` を使います。本文の左右余白は6 mm、見出し背景は透明、見出し文字はMadridの基調色です。本文はヒラギノ丸ゴW4、`\textsf{...}` は角ゴシックW6、見出しはHiragino Sans W7、タイトルはHiragino Sans W8です。欧文はHelvetica Neueへ統一されます。プリアンブルで標準メタデータを指定し、フレーム外で `\maketitle` を実行すると、タイトルページはページ番号と総ページ数から除外されます。

タイトル背景は既定でカレントディレクトリの `background.png` を使用します。別の場所に置く場合は `\MadridCleanedTitleBackground{画像パス}` で指定できます。Madridの基調色を全面に使う中央ステートメントページは `\MadridCleanedStatement{主張}` で挿入できます。

表紙タイトルはヒラギノ明朝W6です。タイトル中の一部を相対的に大きくする場合は、`\title{\MadridCleanedTitleEmphasis{LLM}という\MadridCleanedTitleEmphasis{謎}に挑め}` のように指定します。

```tex
\documentclass[aspectratio=169]{beamer}
\usepackage{madrid-cleaned}
```

タイトルページではBeamer標準のメタデータと `\maketitle` を使います。背景はセクション扉と同じ淡いアクセント色で、サブタイトルは指定した場合だけページ上部に表示されます。著者・所属・日付は線の下へ右揃えで配置され、タイトルページにはページ番号を表示しません。

```tex
\title{発表タイトル}
\subtitle{任意のサブタイトル}
\author{著者名}
\institute{所属}
\date{\today}

\begin{document}
\maketitle
```

罫線の下にグレーのまとめ欄を置くページでは、フレームを上寄せにして `\framesummary` を先頭に記述します。まとめ欄を使わない通常フレームへの影響はありません。

```tex
\begin{frame}[t]{結果のまとめ}
  \framesummary{このページで最も伝えたい内容を簡潔に記述します。}

  \begin{itemize}
    \item 詳細な説明
    \item 補足情報
  \end{itemize}
\end{frame}
```

ページ中央に主張を大きく表示する場合は `\claimframe` を使います。背景は現在のアクセント色を薄くした色になり、ページ番号は通常フレームと同じ右上位置に表示されます。`hiragino-slides` と併用した場合、日本語の太字にはヒラギノ角ゴシックW6が使われます。

```tex
\claimframe{このページで伝えたい主張を\\中央に大きく表示します}
```

セクションの扉ページには `\sectionframe` を使います。タイトルはアクセント色の太字、説明は小さめの黒字で表示され、両者の間の線はページ中央より少し下に置かれます。

```tex
\sectionframe
  {セクションタイトル}
  {このセクションで扱う内容を簡潔に説明します。}
```

通常のarticleでは次のように読み込みます。タイトル、著者名、日付は本文1ページ目の冒頭に表示され、独立した表紙ページにはなりません。タイトルはサンセリフになり、英語ではHelvetica Neue、日本語ではヒラギノ角ゴシックを使用します。さらに英語設定では、partからsubparagraphまでの全見出しと、目次内のpart・section項目もHelvetica Neueになります。

```tex
\documentclass[11pt,a4paper]{article}
\usepackage[language=english,layout=standard]{article1}

\title{A Sample Article}
\author{Author Name}
\date{\today}

\begin{document}
\maketitle
\tableofcontents
\end{document}
```

`book1` と `article1` の `font=auto`（既定値）は、`language=japanese` ではヒラギノ、
`language=english` では本文に Times New Roman、サンセリフに Helvetica Neue を設定します。
数式フォントには本文フォントを適用せず、既定の Latin Modern 数式フォントを維持します。
文書側でフォントを設定する場合は `font=none` を指定します。
英語版`book1`ではchapterからsubparagraphまでの見出しをHelvetica Neueとし、
番号はsubsectionまで表示します。

### Visual Studio Code / LaTeX Workshop

GUI から起動した Visual Studio Code は、シェルで `export` した環境変数を引き継がない場合があります。LaTeX Workshop の `latex-workshop.latex.tools` で、`latex-env` のラッパーと本リポジトリの TEXMF ルートを明示してください。

```json
{
  "name": "docker-lualatex",
  "command": "/absolute/path/to/latex-env/scripts/latexmk-docker",
  "env": {
    "LATEX_IMAGE": "latex-env:2026",
    "LATEX_STYLES_ROOT": "/absolute/path/to/latex-styles/texmf"
  },
  "args": [
    "-lualatex",
    "-shell-escape",
    "-synctex=1",
    "-interaction=nonstopmode",
    "-file-line-error",
    "%DOCFILE_EXT%"
  ]
}
```

設定後は **Developer: Reload Window** を実行し、LaTeX Workshop の Docker 用レシピで再ビルドします。完全な `settings.json` と強制再ビルドの方法は、[`latex-env` のセットアップ手順](https://github.com/Tsuboi-coder/latex-env/blob/main/docs/setup.md#visual-studio-code)を参照してください。

## 動作確認

以下は両リポジトリが現在の配置にある場合の例です。

```shell
export LATEX_STYLES_ROOT="$HOME/Documents/Repository/latex-styles/texmf"

cd "$HOME/Documents/Repository/latex-styles/tests/document"
"$HOME/latex-env/scripts/latexmk-docker" -lualatex shared_style_math.tex
"$HOME/latex-env/scripts/latexmk-docker" -lualatex book1_japanese_wide.tex
"$HOME/latex-env/scripts/latexmk-docker" -lualatex book1_english_wide.tex
"$HOME/latex-env/scripts/latexmk-docker" -lualatex article1_japanese_wide.tex
"$HOME/latex-env/scripts/latexmk-docker" -lualatex article1_english_wide.tex

cd ../beamer
"$HOME/latex-env/scripts/latexmk-docker" -lualatex hiragino_beamer.tex
"$HOME/latex-env/scripts/latexmk-docker" -lualatex topline_beamer.tex

cd ../../examples/document/book1/11pt
"$HOME/latex-env/scripts/latexmk-docker" -lualatex japanese_book.tex
"$HOME/latex-env/scripts/latexmk-docker" -lualatex english_book.tex

cd ../../article1/11pt
"$HOME/latex-env/scripts/latexmk-docker" -lualatex japanese_article.tex
"$HOME/latex-env/scripts/latexmk-docker" -lualatex english_article.tex
```

書籍・articleサンプルはmacOSフォントを参照します。必要なファイルとDocker Desktopの設定は [docs/hiragino-fonts.md](docs/hiragino-fonts.md) を参照してください。

## 互換性

| latex-styles | latex-env | TeX Live |
| --- | --- | --- |
| `main`（リポジトリ分離後） | `main`（リポジトリ分離後） | 2026 |

TeX Live の更新でクラスやパッケージの挙動が変わる場合があります。リリース時には、動作確認した `latex-env` と `latex-styles` の組み合わせをタグで記録します。

## ライセンス

このプロジェクトは [MIT License](LICENSE) のもとで公開しています。
