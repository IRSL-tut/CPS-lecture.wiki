# Robot Assembler

## 画面構成と基本操作

### 画面構成
![画面構成](https://github.com/IRSL-tut/CPS-lecture/blob/main/docs/images/assembler/screen_structure.png)

- __ツールバー__
操作を行うボタン等が配置されている

- __アイテムツリー__
配置されているアイテムの一覧を表示

- __アセンブラツリー__
アイテムツリーで選択されたアイテムの構成をツリー表示する
（接続関係、パーツ、リンク、アクチュエータ）

- __パーツパネル__
使用するパーツを選択する

- __情報パネル__
選択されたパーツの情報が表示される

- __3Dビュー__
構成中のロボットの3次元表示を行う

### 3Dビューの基本操作
- __視点の回転__ 左ドラッグ
- __平行移動__ ホイール(中ボタン)ドラッグ もしくは スペースキー + マウス移動
- __拡大と縮小__ ホイールスクロール もしくは コントロール + 中ボタンドラッグ（上下）

## モデルを作成する
任意のパーツを選択して配置し、接続を決めていくことで、ロボットのモデルを作ることができます。

ここでは、サーボモーターにフレームを取り付ける例を用いて説明していきます。

![3つのパーツをアタッチしたモデル](https://github.com/IRSL-tut/CPS-lecture/blob/main/docs/images/assembler/model_example.png "3つのパーツをアタッチしたモデル")

### パーツを配置する

右側のリストにある各パーツのボタンを押すと、3Dビュー上にパーツが現れます。

「Servo Parts」タブにある、「Dynamixel XL-430」を配置してみましょう。

![パーツのセレクト1](https://github.com/IRSL-tut/CPS-lecture/blob/main/docs/images/assembler/select_parts1.png)

同様に「Servo Parts」タブにある、「Hinge Short (Plug)」を配置します。

![パーツのセレクト2](https://github.com/IRSL-tut/CPS-lecture/blob/main/docs/images/assembler/select_parts2.png)

### パーツを移動する

- ALTキーを押しながらマウスカーソルを動かすと、マウスカーソルが指しているパーツが平行移動します。
- ALTキーとシフトキーを押しながらマウスカーソルを動かすと、マウスカーソルが指しているパーツが回転します。
- 情報パネルでinitial_coordsを入力すると、座標系が移動します（平行移動と回転）。

### パーツをアタッチする

パーツ同士を接続することをアタッチ(Attach)と言います。接続すると1つのロボットになって同時に動くようになります。

対して、アライン(Align)は、パーツを接続可能な位置に並べるだけで、接続はされていない状態です。

紫色の突起は、他のパーツとの接続が可能な点を表しています。

![パーツの突起部分](https://github.com/IRSL-tut/CPS-lecture/blob/main/docs/images/assembler/connnecting_point.png)

サーボモータのホーンにある突起を左クリックで選択しましょう。
選択した箇所は赤色になり、それと対応可能な箇所が水色で表示されます。

![パーツのアタッチ1](https://github.com/IRSL-tut/CPS-lecture/blob/main/docs/images/assembler/attach_parts1.png)

水色になった箇所を左クリックすると2つとも緑色に変わり、アタッチ（取り付け）が可能な状態となります。
この時明るい緑が１回目にクリックした接続点，暗い緑が２回目にクリックした接続点になります．

![パーツのアタッチ2](https://github.com/IRSL-tut/CPS-lecture/blob/main/docs/images/assembler/attach_parts2.png)

左上のツールバーにある矢印（Alignボタン）をクリックすると
固定可能な向きを実際に確認することができます。

![パーツのアライン](https://github.com/IRSL-tut/CPS-lecture/blob/main/docs/images/assembler/change_align1.png)

複数回クリックすることで固定する向きが順番に変わります。

*Note*
この状態ではまだパーツはアタッチされていません。（固定されていない状態）

![パーツのアライン](https://github.com/IRSL-tut/CPS-lecture/blob/main/docs/images/assembler/change_align2.png)

取り付ける向きが問題ないことを確認したら、
「Attach」ボタンをクリックして、パーツを固定します。

![アタッチボタン](https://github.com/IRSL-tut/CPS-lecture/blob/main/docs/images/assembler/attach_button.png)

アタッチを行うと、2つのパーツが新しいパーツに置き換わります。

![パーツのアタッチ3](https://github.com/IRSL-tut/CPS-lecture/blob/main/docs/images/assembler/attach_parts3.png)


### アタッチの順番を決める
2つのパーツをアタッチすると、片方が親パーツとなり、もう片方は子パーツとなります。
親はアタッチ後も位置や向きが変わらないのに対し、子は位置や向きが親に合わせて変わります。
親パーツ、子パーツは設定によって変わります。
![Attach Ordered off](https://github.com/IRSL-tut/CPS-lecture/blob/main/docs/images/assembler/attach_orderd1.png)
![Attach Ordered on](https://github.com/IRSL-tut/CPS-lecture/blob/main/docs/images/assembler/attach_orderd2.png)

### アタッチしたパーツを取り外す

パーツを右クリックして「Detach Parts」を選択することで、アタッチ後のパーツを取り外すことができます。

**Note**
Alignの操作を取り消したいときは、一度アタッチしてから、ディタッチで取り外してください。

![Detach parts](https://github.com/IRSL-tut/CPS-lecture/blob/main/docs/images/assembler/detach_parts.png)

### パーツを削除する
パーツを右クリックして「Delete Robot」を選択することで、配置したパーツを削除することができます。

![Delete parts](https://github.com/IRSL-tut/CPS-lecture/blob/main/docs/images/assembler/delete_parts.png)


### パーツのリンク名や色を変更する
Robot assemblerでパーツのリンク名を変更することで、シミュレーションで使用するリンク名をわかりやすくすることができます。また、パーツの色も変更することができます。

アイテムツリーからロボットを選択し、アセンブラツリーで```Link```を選択し、名称や色を変えたいパーツを選択します。
情報パネルで名称や色の値を変えてください。色は```[red, green, blue]```の順番で入力し、0から1の値で指定してください。

![Edit parameters](https://github.com/IRSL-tut/CPS-lecture/blob/main/docs/images/assembler/edit_params1.png)

### アクチュエーターの角度を変更する
アイテムツリーからロボットを選択し、アセンブラツリーで```Actuator```を選択し、角度を変更したい場所を選択します。
情報パネルの```current-angle```に値をラジアンで入力しEnterキーを押すことで角度が変わります。
また、```initial-angle```を変更することでシミュレーションで使用する時の初期角度を変更できます。

![Edit parameters](https://github.com/IRSL-tut/CPS-lecture/blob/main/docs/images/assembler/edit_params2.png)

### 作成したモデルを保存する
本プラグインで作成したモデルは「.roboasm」という拡張子のファイルで管理されます。
ツールバーの「Save History」アイコンをクリックして、モデルを保存しましょう。
ファイルの保存場所は、ルートディレクトリにある「userdir」フォルダの中を指定してください。

![Save model](https://github.com/IRSL-tut/CPS-lecture/blob/main/docs/images/assembler/save_model.png)


### 保存したモデルを読み込む
モデルをファイルに保存しておくことで、後から読み込んで編集することが可能です。
保存したモデルを読み込むには、ツールバーの「Load History」アイコンをクリックします。

![Load model](https://github.com/IRSL-tut/CPS-lecture/blob/main/docs/images/assembler/load_model.png)

### 同じモデルファイルを複数読み込む

同じ.roboasmファイルを同時に複数読み込みたい場合は、
「Files of type」で「roboasm files / parts renamed」を選択してください。


![Multi load model](https://github.com/IRSL-tut/CPS-lecture/blob/main/docs/images/assembler/multi_load.png)


### モデルをBodyファイルに書き出す
Choreonoidではモデルファイルの標準フォーマットとしてBodyファイルが用いられています。

Bodyファイルに書き出すには、まずツールバーの「SaveModel」をクリックします。
「Files of type」で「body files」を選択してください。

![Save model](https://github.com/IRSL-tut/CPS-lecture/blob/main/docs/images/assembler/save_bodyfile.png)