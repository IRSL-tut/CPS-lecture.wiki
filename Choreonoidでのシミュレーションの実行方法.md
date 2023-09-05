# シミュレーション用の設定ファイルの作り方
## 関節ロボット(車輪がないロボット)の場合
jupyerのTerminalで以下を実行する．
- Robot.bodyは自分のbodyファイル名に置き換えてください．

```
bash
source /choreonoid_ws/install/setup.bash
$(dirname $(which choreonoid))/../lib/irsl_choreonoid_ros/scripts/generate_settings.sh --body Robot.body
```

## 車輪ロボットの場合
jupyerのTerminalで以下を実行する．
- Robot.bodyは自分のbodyファイル名に置き換えてください．
- `WHEELx`は自分のロボットの車輪となるJointのjoint nameに置き換えてください．

```
bash
source /choreonoid_ws/install/setup.bash
$(dirname $(which choreonoid))/../lib/irsl_choreonoid_ros/scripts/generate_settings.sh --body Robot.body --wheel-joint WHEEL0 WHEEL1 WHEEL2 WHEEL3
```

# シミュレーションの実行方法
## 共通
jupyerのTerminalで以下を実行します．
```
roslaunch run_sim_robot.launch
```
## 関節ロボットのRobotInterfaceを用いた動かし方
jupyerのPython3(ipykernel)で以下のコードを実行します．
```
exec(open('/choreonoid_ws/install/share/irsl_choreonoid/sample/irsl_import.py').read())
```
```
ri = RobotInterface('robotinterface.yaml')
```
```
ri.sendAngleVector(npa([0.75, -0.75]), 2.0) # リストにはすべてのJointに対するデータを入れる
```
## 車輪ロボットのRobotInterfaceを用いた動かし方
jupyerのPython3(ipykernel)で以下のコードを実行します．
```
exec(open('/choreonoid_ws/install/share/irsl_choreonoid/sample/irsl_import.py').read())
```
```
ri = RobotInterface('robotinterface.yaml')
```
```
import time
ri.move_velocity(0.05, 0, 0) 
time.sleep(2.0)
ri.move_velocity(-0.05, 0, 0)
time.sleep(2.0)
ri.move_velocity(0, 0.05, 0)
time.sleep(2.0)
ri.move_velocity(0, -0.05, 0)
time.sleep(2.0)
ri.move_velocity(0, 0.0, 0)
```
## センサデータの読み方
jupyerのPython3(ipykernel)で以下の以下のコードを実行します．
- `UltraSonic_Sensor0`robotinterface.yamlに記載のあるセンサ名に読み替えてください．
```
exec(open('/choreonoid_ws/install/share/irsl_choreonoid/sample/irsl_import.py').read())
```
```
ri = RobotInterface('robotinterface.yaml')
```
```
data = ri.waitData('UltraSonic_Sensor0', timeout=1.0, clear=True)
print(data.data)
```
## Tips
### ロボットを環境に固定する方法
以下の2か所を変えてください．
1. .bodyファイルのルートリンク（最初のリンク）の joint_type: を fixed にする
  - https://github.com/IRSL-tut/irsl_choreonoid_ros/blob/main/sample/fullset_robot.body#L50
2. .cnoid ファイルの fix_root: を true にする
  - https://github.com/IRSL-tut/irsl_choreonoid_ros/blob/main/sample/fullset_robot.cnoid#L40

### 箱型の物体をシミュレーション環境に出現させる
1.  `roslaunch`実行後，シミュレーションを開始するまでに，アイテムツリーで`World`を選択し，File->Load->Bodyと選択する．
1. `/choreonoid_ws/install/share/choreonoid-2.0/model/misc`から`box.body`を選択する．
1. 位置を調整する．

### 床にテクスチャを付ける．
1. テクスチャ画像ファイルを用意する．
1. シェルで`cp /choreonoid_ws/install/share/irsl_choreonoid_ros/sample/floor_field.body .`とする．
1. floor_field.bodyを開き，画像のファイル名を自分のファイルに書き換える．
1. cnoidファイルを開き71行目付近にある`file: "${SHARE}/model/misc/floor.body"`を`floor_field.body`に書き換える．
