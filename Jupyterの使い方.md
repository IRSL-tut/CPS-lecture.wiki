
# 基本的な使い方

## 立ち上げ方法

画面左のファイル選択からノートブックファイル(拡張子が .ipynbのファイル)を開くか、画面右のカーネルを選択します。

![jupyter_start](https://github.com/IRSL-tut/CPS-lecture/blob/main/docs/images/jupyter/jupyter_base.png "jupyter初期画面")

ノートブックファイルが開いた状態になります。

![jupyter_open_file](https://github.com/IRSL-tut/CPS-lecture/blob/main/docs/images/jupyter/jupyter_start.png "jupyterファイルを開く")

カーネル実行中の表示がない場合は、

ツールバー の "Kernel" -> "Restart Kernel" を選択してカーネルを実行します。

プログラムを終了する場合は、

ツールバー の "Kernel" -> "Shutdown Kernel" を選択します。

![jupyter_tool](https://github.com/IRSL-tut/CPS-lecture/blob/main/docs/images/jupyter/jupyter_tools.png "ツールバー")

ファイルアイコンをクリックするとファイル選択部分が隠されます。もう一度押すと現れます。

## プログラム実行方法

セル（表示の行に相当します）を選択して、ツールアイコンから実行する（▶を押す）か、
エディットモード（Enterキーを押します）に入って、[Shift] + [Enter] を入力します。


## カーネル

立ち上がるプログラムの種類になります。

以下のカーネルが用意されています。

- Python　純粋なPythonのプログラム環境です
- Assembler　RobotAssemblerを使う環境です。
- Choreonoid　Choreonoidを使う環境です。
- Robot Programming　ロボットをプログラムする環境です。

Assembler, Choreonoid, Robot Programmingで実際に立ち上がるプログラムはすべて
[choreonoid](https://choreonoid.org/ja/) です。
表示が目的別になっています。

## ファイル

ファイル選択の部分から、ファイルを手元のPCからアップロードしたり、ダウンロードしたりできます。

アップロードは、ファイル選択上部の上矢印をクリックします。

ダウンロードは、ファイルを選択して右クリックして "Download"を選びます。

## 終了するときは

ツールバー の "Kernel" -> "Shutdown All Kernels" を選択します。

すべての立ち上がっているカーネルを終了します。

# 詳しい説明

## モード

エディットモードとコマンドモードがあります。

エディットモードは、セル内のコードや文書を編集するモードです。

コマンドモードは、セル内のコードを実行したり、セルを移動、選択、追加、削除したりするモードです。

エディットモードの時にESCキーを押すと、コマンドモードになります。

コマンドモードで、セル上でEnterキーを押すとエディットモードになります。

- エディットモード

セル内にカーソルが現れる。

![jupyter_edit_mode](https://github.com/IRSL-tut/CPS-lecture/blob/main/docs/images/jupyter/jupyter_edit_mode.png "エディットモード")

- コマンドモード

セルが暗転する。

![jupyter_command_mode](https://github.com/IRSL-tut/CPS-lecture/blob/main/docs/images/jupyter/jupyter_command_mode.png "コマンドモード")


## タイプ

notebookのセルにはタイプがあります。

- code

プログラムが書いてあるタイプです。（実行できます）

- markdown

markdown記法を使って、見出しや強調などが行えます。（実行できません）

- raw

別形式へ変換するときにそのまま出力されます


## 別形式への変換

.ipynb 形式のファイルを別形式に変換することができます。

以下のようにすると、pythonで実行可能な .py ファイルに変換されます
```
jupyter nbconvert -to python .ipynb
```

```
jupyter nbconvert --help

Examples
--------

    The simplest way to use nbconvert is

    > jupyter nbconvert mynotebook.ipynb --to html

    Options include ['asciidoc', 'custom', 'html', 'latex', 'markdown', 'notebook', 'pdf', 'python', 'rst', 'script', 'slides', 'webpdf'].

    > jupyter nbconvert --to latex mynotebook.ipynb

    Both HTML and LaTeX support multiple output templates. LaTeX includes
    'base', 'article' and 'report'.  HTML includes 'basic' and 'full'. You
    can specify the flavor of the format used.

    > jupyter nbconvert --to html --template lab mynotebook.ipynb

    You can also pipe the output to stdout, rather than a file

    > jupyter nbconvert mynotebook.ipynb --stdout

    PDF is generated via latex

    > jupyter nbconvert mynotebook.ipynb --to pdf

    You can get (and serve) a Reveal.js-powered slideshow

    > jupyter nbconvert myslides.ipynb --to slides --post serve

    Multiple notebooks can be given at the command line in a couple of
    different ways:

    > jupyter nbconvert notebook*.ipynb
    > jupyter nbconvert notebook1.ipynb notebook2.ipynb

    or you can specify the notebooks list in a config file, containing::

        c.NbConvertApp.notebooks = ["my_notebook.ipynb"]

    > jupyter nbconvert --config mycfg.py
```

## カーネル

### Python

python学習用のjupyter環境になります。

詳しくは [jupyter](https://jupyter.org/) のページを参照してください。

### Choreonoid (Assembler, Robot Programming)

[jupyter-plugin](https://github.com/IRSL-tut/jupyter_plugin) を使って、
Choreonoidと接続します。
Choreonoidの画面が立ち上がります。

言語はpythonが使えるので、pythonの環境とほぼ同じに見えます。

choreonoidの画面内のプログラムが可能になっています。

## キーバインディング

- モード切り替え

|キー|動作|
|:---:|:---|
|[Enter]|セルをエディットモードに切替|
|[Esc]|セルをコマンドモードに切替|

- コードの実行（エディット、コマンド）

|キー|動作|
|:---:|:---|
|[Ctrl] + [Enter]|セルのコードを実行|
|[Shift] + [Enter]|セルのコードを実行して、次のセルを選択|
|[Alt] + [Enter]|セルのコードを実行して、その下に新しいセルを追加|

- タイプの切替（コマンド）

|キー|動作|
|:---:|:---|
|[Y]|code タイプに切替|
|[M]|markdown タイプに切替|
|[R]|raw タイプに切替|

- セルの操作（コマンド）

|キー|動作|
|:---:|:---|
|[K][Up]|１つ上のセルを選択|
|[J][Down]|１つ下のセルを選択|
|[A]|セルを上に追加|
|[B]|セルを下に追加|
|[X]|選択しているセルの削除a|
|[C]|選択しているセルをコピー|
|[V]|１つ下のセルにコーピを貼りつける|
|[Z]|undo|

- セルの操作（セル選択中、コマンド）

|キー|動作|
|:---:|:---|
|[Ctrl] + [A]|すべてのセルを選択する|
|[Shift] + [ArrowUp]|選択中のセルに1つ上のセルを含める|
|[Shift] + [K]|選択中のセルに1つ上のセルを含める|
|[Shift] + [ArrowDown]|選択中のセルに1つ下のセルを含める|
|[Shift] + [J]|選択中のセルに1つ下のセルを含める|
|[Shift] + [Home]|選択中のセルより上をすべて選択する|
|[Shift] + [End]|選択中のセルより下をすべて選択する|

- セルの結合・分割（コマンド）

|キー|動作|
|:---:|:---|
|[Ctrl] + [Backspace]|選択中のセルを1つ上のセルと結合する|
|[Ctrl] + [Shift] + [M]|選択中のセルを1つ下のセルと結合する|
|[Shift] + [M]|選択中のセルを結合する|
|[Ctrl] + [Shift] + [–]|編集中のセルをカーソルの位置で2つに分割する（エディット）|

- 見出しを設定する（コマンド）

|キー|動作|
|:---:|:---|
|[1]|選択中のセルの最初の行をレベル1の見出しにする|
|[2]|選択中のセルの最初の行をレベル2の見出しにする|
|[3]|選択中のセルの最初の行をレベル3の見出しにする|
|[4]|選択中のセルの最初の行をレベル4の見出しにする|
|[5]|選択中のセルの最初の行をレベル5の見出しにする|
|[6]|選択中のセルの最初の行をレベル6の見出しにする|

- その他のショートカット（コマンド）

|キー|動作|
|:---:|:---|
|[Space]|ノートを下にスクロール|
|[Shift] + [Space]|ノートを上にスクロール|

- エディットモードでのショートカット

|キー|動作|
|:---:|:---|
|[Tab]|コードを補完する|
|[Shift] + [Tab]|Tooltipの表示|
|[Ctrl] + ]|インデントを増やす|
|[Ctrl] + [|インデントを減らす|
|[Ctrl] + [/]|現在の行をコメントにする|
|[Ctrl] + [A]|セル内の文字の全選択|
|[Ctrl] + [U]|再選択|
|[Ctrl] + [Z]|Undo|
|[Ctrl] + [D]|カーソルのある行の削除|
|[Ctrl] + [Backspace]|文字ごとの削除|
|[Ctrl] + [Delete]|文字ごとの削除|
|[Ctrl] + [Home]|セル内の先頭へ|
|[Ctrl] + [End]|セル内の末尾へ|
|[Ctrl] + [Right]|文字ごとの移動|
|[Ctrl] + [Left]|文字ごとの移動|
|[Ctrl] + [M]|コマンドモードに移る(ESCと同じ)|
|[Ctrl] + [Shift] + [–]|編集中のセルをカーソルの位置で2つに分割する|


- その他のショートカット（コマンド、エディット）

|キー|動作|
|:---:|:---|
|[Ctrl] + [S]|ノートを保存|
|[Ctrl] + [Shift] + [S]|ノートを別名を保存する|
|[Ctrl] + [F]|検索窓を表示する|
|[Shift] + [L]|すべてのセルの行番号の表示・非表示を切り替え|
|[Shift] + [R]|プレビュー画面の表示・非表示を切り替え|
|[Ctrl] + [B]|左サイドバーの表示・非表示を切り替え|
|[Ctrl] + [Shift] + [D]|Simple Interface の有効・無効を切り替え|
|[Ctrl] + [Shift] + [C]|コマンドパレットを表示|
|[Ctrl] + [P]|印刷画面を表示|
