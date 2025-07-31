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
- __視点の回転__ マウスによる左ドラッグ
- __平行移動__ マウスによるホイール(中ボタン)ドラッグ もしくは スペースキー + マウス移動
- __拡大と縮小__ マウスホイールスクロール もしくは コントロール + マウスによる中ボタンドラッグ（上下）

## ロボットの構成を作成する
 __パーツパネル__ からパーツを選択して配置し、
接続を決めていくことで、ロボットの構成を作ることができます。

ここでは、サーボモーターにフレームを取り付ける例を用いて説明していきます。

![3つのパーツをアタッチしたモデル](https://github.com/IRSL-tut/CPS-lecture/blob/main/docs/images/assembler/model_example.png "3つのパーツをアタッチしたモデル")

### パーツを配置する

右側の __パーツパネル__ のリストにある各パーツのボタンを押すと、
 __3Dビュー__ 上にパーツが現れます。

「Servo Parts」タブにある、「Dynamixel XL-430」を配置してみましょう。

![パーツのセレクト1](https://github.com/IRSL-tut/CPS-lecture/blob/main/docs/images/assembler/select_parts1.png)

同様に「Servo Parts」タブにある、「Hinge Short (Plug)」を配置します。

![パーツのセレクト2](https://github.com/IRSL-tut/CPS-lecture/blob/main/docs/images/assembler/select_parts2.png)

### パーツを移動する

- __パーツの平行移動__ ALTキーを押しながらマウスカーソルを動かすと、マウスカーソルが指しているパーツが平行移動します。
- __パーツの回転__ ALTキーとシフトキーを押しながらマウスカーソルを動かすと、マウスカーソルが指しているパーツが回転します。
- __座標系の指定__ 情報パネルでinitial_coordsを入力すると、座標系が移動します（平行移動と回転）。

### パーツをアタッチする

パーツ同士を接続することをアタッチ(Attach)と言います。接続すると1つのロボットになって同時に動くようになります。

対して、アライン(Align)は、パーツを接続可能な位置に並べるだけで、接続はされていない状態です。

紫色の矢印マーカーは、他のパーツとの接続が可能な点（接続点）を表しています。

![パーツの突起部分](https://github.com/IRSL-tut/CPS-lecture/blob/main/docs/images/assembler/connnecting_point.png)

サーボモータのホーンにある接続点を左クリックで選択しましょう。
選択した接続点は赤色になり、それと対応可能な接続点が水色で表示されます。

![パーツのアタッチ1](https://github.com/IRSL-tut/CPS-lecture/blob/main/docs/images/assembler/attach_parts1.png)

水色になった接続点を左クリックすると2つとも緑色に変わり、アタッチ（取り付け）が可能な状態となります。
この時明るい緑が１回目にクリックした接続点，暗い緑が２回目にクリックした接続点になります．

![パーツのアタッチ2](https://github.com/IRSL-tut/CPS-lecture/blob/main/docs/images/assembler/attach_parts2.png)

左上の __ツールバー__ にある矢印（Alignボタン）をクリックすると
固定可能な向きを確認して見ることができます。

![パーツのアライン](https://github.com/IRSL-tut/CPS-lecture/blob/main/docs/images/assembler/change_align1.png)

複数回クリックすることで固定する向きが順番に変わります。

*Note*
この状態ではまだパーツはアタッチされていません。（固定されていない状態）

![パーツのアライン](https://github.com/IRSL-tut/CPS-lecture/blob/main/docs/images/assembler/change_align2.png)

取り付ける向きが問題ないことを確認したら、
「Attach」ボタンをクリックして、パーツを固定します。

![アタッチボタン](https://github.com/IRSL-tut/CPS-lecture/blob/main/docs/images/assembler/attach_button.png)

アタッチを行うと、2つのパーツ(ロボット)が新しいロボットに置き換わります。

![パーツのアタッチ3](https://github.com/IRSL-tut/CPS-lecture/blob/main/docs/images/assembler/attach_parts3.png)


### アタッチの順番を決める

2つのパーツをアタッチすると、片方が親パーツとなり、もう片方は子パーツとなります。
親はアタッチ後も位置や向きが変わらないのに対し、子は位置や向きが親に合わせて変わります。
親パーツ、子パーツは設定によって変わります。
![Attach Ordered off](https://github.com/IRSL-tut/CPS-lecture/blob/main/docs/images/assembler/attach_orderd1.png)
![Attach Ordered on](https://github.com/IRSL-tut/CPS-lecture/blob/main/docs/images/assembler/attach_orderd2.png)

### アタッチしたパーツを取り外す

パーツを右クリックして「Detach Parts」を選択することで、アタッチされているパーツを取り外すことができます。

**Note**
Alignの操作を取り消したいときは、一度アタッチしてから、ディタッチで取り外してください。
もしくは、パーツを移動させてください。

![Detach parts](https://github.com/IRSL-tut/CPS-lecture/blob/main/docs/images/assembler/detach_parts.png)

### パーツを削除する
パーツを右クリックして「Delete Robot」を選択することで、配置したパーツを削除することができます。
もしくは、 __アイテムツリー__ で選択して delete キーを押してください。

![Delete parts](https://github.com/IRSL-tut/CPS-lecture/blob/main/docs/images/assembler/delete_parts.png)


### パーツのリンク名や色を変更する
RobotAssemblerでリンク名を設定することで、シミュレーションで使用するリンク名をわかりやすくすることができます。
また、パーツの色も変更することができます。

アイテムツリーからロボットを選択し、アセンブラツリーで```Link```を選択し、名称や色を変えたいパーツを選択します。
情報パネルで名称や色の値を変えてください。色は```[red, green, blue]```の順番で入力し、0から1の値で指定してください。

![Edit parameters](https://github.com/IRSL-tut/CPS-lecture/blob/main/docs/images/assembler/edit_params1.png)

### アクチュエーターの角度を変更する
アイテムツリーからロボットを選択し、アセンブラツリーで```Actuator```を選択し、角度を変更したい場所を選択します。
情報パネルの```current-angle```に値をラジアンで入力しEnterキーを押すことで角度が変わります。
また、```initial-angle```を変更することでシミュレーションで使用する時の初期角度を変更できます。

![Edit parameters](https://github.com/IRSL-tut/CPS-lecture/blob/main/docs/images/assembler/edit_params2.png)

### 作成したロボットの構成を保存する
本プラグインで作成したロボットの構成は「.roboasm」という拡張子のファイルで管理されます。
ツールバーの「Save History」アイコンをクリックして、ロボットの構成（ヒストリー）を保存しましょう。
ファイルの保存場所は、ルートディレクトリにある「userdir」フォルダの中を指定してください。

![Save model](https://github.com/IRSL-tut/CPS-lecture/blob/main/docs/images/assembler/save_model.png)


### 保存したモデルの構成を読み込む
ロボットの構成（ヒストリー）をファイルに保存しておくことで、後から読み込んで編集することが可能です。
保存したロボットの構成（ヒストリー）を読み込むには、 __ツールバー__ の「Load History」アイコンをクリックします。

![Load model](https://github.com/IRSL-tut/CPS-lecture/blob/main/docs/images/assembler/load_model.png)

### 同じファイルを複数読み込む

同じ.roboasmファイルを同時に複数読み込みたい場合は、
「Files of type」で「roboasm files / parts renamed」を選択してください。

![Multi load model](https://github.com/IRSL-tut/CPS-lecture/blob/main/docs/images/assembler/multi_load.png)


### モデルをロボットモデルファイルとして書き出す
Choreonoidではモデルファイルの標準フォーマットとして Body ファイルが用いられています。

Bodyファイルに書き出すには、まず __ツールバー__ の「SaveModel」をクリックします。
「Files of type」で「body files」を選択してください。

![Save model](https://github.com/IRSL-tut/CPS-lecture/blob/main/docs/images/assembler/save_bodyfile.png)
