# シミュレーション用の設定ファイルの作り方
jupyerのTerminalで以下を実行する．
- ```<yourbodyfile>.body```は、作成したbodyファイル名に置き換えてください．

```
bash
rosrun irsl_choreonoid_ros generate_settings.sh --body <yourbodyfile>.body
```

# シミュレーションの実行方法
以下のサンプルは，アーム部分が`['LINK_0', 'LINK_1', 'LINK_2', 'LINK_3']`，ハンド部分が`['LINK_4']`のロボットを想定して記述しています．

jupyerのTerminalで以下を実行します．
```
cd <your_bodyfile_dir>
roslaunch run_sim_robot.launch
```

jupyerのRobot Programmingで以下のコードを実行します．
```
exec(open('/choreonoid_ws/install/share/irsl_choreonoid/sample/irsl_import.py').read())
```
```
# RobotInterfaceインスタンスの作成
ri = RobotInterface('robot_interface.yaml')

```
```
# RobotInterfaceに対して各関節角度を指定する
ri.sendAngleVector(fv(0,PI/4,-PI/2,-PI/4,-PI/4), 2.0) # リストにはすべてのJointに対するデータを入れる
```

## センサデータの読み方
jupyerのRobot Programmingで以下の以下のコードを実行します．
- `UltraSonic_Sensor0`robotinterface.yamlに記載のあるセンサ名に読み替えてください．
```
exec(open('/choreonoid_ws/install/share/irsl_choreonoid/sample/irsl_import.py').read())
```
```
ri = RobotInterface('robot_interface.yaml')
```
```
data = ri.waitData('UltraSonic_Sensor0', timeout=1.0, clear=True)
print(data.data)
```

## 作成したロボットを逆運動学(IK)を用いて動かす方法 
- 作成したロボットを逆運動学(IK)を用いて動かす方法
    - 手順
        1. ロボットモデルを読み込み
            ```
            robot = ri.getRobotModel()
            ```
        1. エンドエフェクタを定義する
            ```bash
            robot.registerEndEffector('arm',
                          'XL-430_106_29', ## tip-link
                          tip_link_to_eef=coordinates(fv(0, 0, 0), fv(0,0, np.sin( PI/4), np.cos(PI/4))),
                          # 第1引数は位置(x,y,z), 第2引数はクォータニオン
                          joint_list = ['LINK_0', 'LINK_1', 'LINK_2', 'LINK_3']
                          )
            ```
        1. ロボットの関節角をシミュレータと同じにする．
            ```
            robot.angleVector(fv(0,PI/4,-PI/2,-PI/4,-PI/4))
            ```
        1. 目標位置を決める（以下コードは現在位置から相対移動させて決めている）
            ```
            # DrawInterfaceインスタンスの作成
            di = DrawInterface()
            ```
            ```
            # 現在のエンドエフェクタ座標を取得
            tgt = mkshapes.makeCoords(coords=robot.arm.endEffector, lenght=0.05, linWidth=5)
            # モデル上で表示
            di.addObject(tgt)
            ```
            ```
            # 目標を世界座標系でZ方向に+0.05[m]移動させる
            tgt.translate(fv(0.05,0,0))
            ```
        1. IKで解く(constraintについてはロボットの自由度によっては設定できないので適宜'xyz'などに変更する)
            ```
            robot.arm.inverseKinematics(tgt, addNoise=0.5, constraint='xyzRPY')
            ```
        1. モデルの状態を確認する．
        1. 問題なければRobotInterfaceを使って動作させる．
           ```
           ri.sendAngleVector(robot.angleVector(), tm=5.0)
           ```
    - 参考
        - https://github.com/IRSL-tut/CPS-lecture/blob/main/notebooks/cps_lecture_robot_model.ipynb

## Tips
### ロボットを環境に固定してあるものを外す方法
1. `roslaunch run_sim_robot.launch`が実行中であれば`Ctrl+c`で止める．
1. `world.yaml`を開きrobot->fixをtrueからfalseに書き換えて保存し閉じる．
1. 再度`roslaunch run_sim_robot.launch`を実行する．

### 箱型の物体をシミュレーション環境に出現させる
1. `roslaunch run_sim_robot.launch`が実行中であれば`Ctrl+c`で止める．
1. `world.yaml`を開く．
1. objectsの項目を以下のように書き換える．
    ```
    objects:
    - model: choreonoid://share/model/misc/floor.body
      name: MyFloor
      fix: true
    # 以下を追加
    - model: choreonoid://share/model/misc/box.body
      name: MyFloor
      fix: true
      initial_coords:
        pos:
        - 1.0
        - 1.0
        - 0.0
    ```
