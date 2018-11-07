# Character Controller を使ってオブジェクトを動かす

まずは Character Controller を使って、プレイヤーからの入力によって動くオブジェクトを作ります。

- 新しいシーンを作って、Test という名前で保存する
- Plane の上に Cube が乗った状態にする
  - Plane を以下のように設定する
    - Name: Ground
    - Transform - Position: 0, 0, 0
    - Transform - Scale: 3, 3, 3
  - Cube を以下のように設定する
    - Name: PlayerTest
    - Transform - Position: 0, 0.5, 1
    - Box Collider コンポーネントを削除する
- Main Camera を「Ground 全体が映っている状態」にする
  - 設定は次のような感じになる
    - Transform - Position: 0, 10, -15
    - Transform - Rotation: 30, 0, 0
- 新しい C# スクリプト [PlayerController](https://github.com/dsuz/3rd-term-3d-game/blob/74ec4e8e6bddc65e579554828cca17863ed26c22/Assets/PlayerController.cs) を作り、PlayerTest オブジェクトに追加する
- PlayerTest オブジェクトに Character Controller コンポーネントが追加されていない場合は、追加する
- 実行して以下の動作を確認する
  -  WASD + スペースで移動/ジャンプできること
  - 実行中に Main Camra を移動/回転させて、カメラの向きが変わった場合でも、W で画面奥側に移動すること

# Character Controller の機能を確認する

Character Controller の機能 (Slope, Step) を確認します。

- Cube, Plane を使って、階段と坂道を作る（階段は段差が 0.1、坂は角度が 45 度程度のもの）
  - 階段は Cube を 5 個作り、Position/Scale を次のように設定するとよいでしょう
    - Position: 0, 0.0.5, 3
    - Scale: 1, 0.1, 1
    - Position: -1, 0.1, 3
    - Scale: 1, 0.2, 1
    - Position: -2, 0.15, 3
    - Scale: 1, 0.3, 1
    - Position: -3, 0.2, 3
    - Scale: 1, 0.4, 1
    - Position: -4, 0.25, 3
    - Scale: 1, 0.5, 1
  - 坂道は Plane を 2 つ作り、Position/Rotation/Scale を次のように設定するとよいでしょう
    - Position: 5, 1, -3
    - Rotation: 0, 0, 30
    - Scale: 0.5, 0.5, 0.5
    - Position: 5, 1, 2
    - Rotation: 0, 0, 45
    - Scale: 0.5, 0.5, 0.5
- Red, Green, Blue, Black のマテリアルを作る
- 見やすいように、階段や坂道に各マテリアルを割り当てる
- 大体このような感じに完成させる ![image](images/5th_week/Scene1.png)
- 実行して以下の動作を確認する
  - Character Controller の Slope Limit, Step Offset を変更する
  - 坂道の角度や階段の高さを変える

## 課題

Character Controller の機能を確認するためのマップを作りましょう

# 自分で動かせるカメラを作る

右クリックを押しながらマウス操作でカメラを操作できるようにします。

- 新しい C# スクリプト [ThirdPersonViewController](https://github.com/dsuz/3rd-term-3d-game/blob/1a2d1d2ee9ac437cdcb28596dc90da033e0d46a2/Assets/ThirdPersonViewController.cs) を作り、Main Camera オブジェクトに追加する
- Main Camera オブジェクトの ThirdPersonViewController コンポーネントの Target に、PlayerTest をアサインする
- 実行して動作を確認する。以下の２つを確認しましょう
  - 右クリックを押しながらマウスを左右に動かすと視点が動く
  - マウスホイールを回転させるとズームイン/アウトする

# PlayerController を 3D モデルに対して設定し、アニメーションも制御する

先ほどは PlayerController で Cube を操作しましたが、これで 3D モデルを操作します。今回は「SDユニティちゃん」の 3D モデルを使いますが、モデルは Mecanim Ready なものであればなんでも構いません。

## キャラクターを設定する

- [SDユニティちゃん 3Dモデルデータ](http://unity-chan.com/download/releaseNote.php?id=SDUnityChan)をプロジェクトにダウンロード/インポートする
- Animator に Avator が設定されたプレハブをシーンに置く
  - SDユニティちゃんの場合は `\Assets\UnityChan\SD_unitychan\Prefabs\SD_unitychan_humanoid` がそれです
- オブジェクト SD_unitychan_humanoid を以下のように編集する
  - 名前を Player に変更する
  - Animator コンポーネントの Apply Root Motion のチェックを外す
  - Animator 以外のコンポーネントをすべて削除する
  - PlayerController コンポーネントを追加する
  - Character Controller の Center, Radius, Height を調整し、足元をモデルに合わせる
    - Center: 0, 0.5, 0
    - Radius: 0.2
    - Height: 1
- PlayerTest オブジェクトは必要ないのでシーンから削除するか、無効にする
- 実行して、キャラクターが動くことを確認する。この時点ではアニメーションはされません

## アニメーションを制御する

- 新しい Animator Controller アセットを作り、Animation4PlayerController に名前を変更する
- Player オブジェクトの Animator コンポーネント - Controller に Animation4PlayerController をアサインする
- Animation4PlayerController を以下のように編集する
  - ステートを 3 つ作り、名前は Idle, Run, Jump とする。最初に作られた Entry と接続されたステートを Idle にすること
  - 各ステートに対して以下のように設定する
    - Idle
      - Motion: HumanoidIdle
    - Run
      - Motion: HumanoidRun
      - Speed: 1.5
    - Jump
      - Motion: HumanoidMidAir
      - Speed: 0.3
   - 以下の Parameter を追加する
     - Bool: IsGrounded
     - Float: Speed
   - 以下の Transition を作り、各々を以下のように設定する
     - Idle -> Run
       - Has Exit Time: false
       - Conditions: Speed Greater 0
     - Run -> Idle
       - Has Exit Time: false
       - Conditions: Speed Less 0.1
     - Run -> Jump
       - Has Exit Time: false
       - Conditions: IsGrounded false
     - Idle -> Jump
       - Has Exit Time: false
       - Conditions: IsGrounded false
     - Jump -> Idle
       - Has Exit Time: false
       - Conditions: IsGrounded true
![image](images/5th_week/AnimatorController1.png)
- [PlayerController](https://github.com/dsuz/3rd-term-3d-game/blob/c20f15e3fbc946c346523e79cefe31d31333dee7/Assets/PlayerController.cs) を更新し、Animator へのパラメータ変更の処理を追加する
- Main Camera オブジェクトの ThirdPersonViewController コンポーネント - Target に Player をアサインする
- 実行して動作を確認しましょう
  - キャラクターの操作に対してアニメーションが再生されることを確認しましょう
- 動作が確認出来たら以下を行います
  - アニメーションのブレンドを調整する
  - Main Camera と Player をそれぞれ CameraPrefab, PlayerPrefab という名前でプレハブ化する

## 課題 1

先週まで作業していた GameScene 上のプレイヤーとカメラの代わりに、今回プレハブにしたカメラ (CameraPrefab) とプレイヤー (PlayerPrefab) を設置して動かしてください。

つまづきそうなポイントを以下に挙げておきます。

- ThirdPersonController はシーンから削除するか、無効にする
- MultipurposeCameraRig はシーンから削除するか、無効にする
- PlayerPrefab をシーンに置いたら、タグを Player に変更する
- CameraPrefab をシーンに置いたら、Target を適切に設定する
- 動く床に乗った時に一緒に動いてくれませんが、これは仕様です

## 課題 2

ThirdPersonViewController を修正して、右クリックを押しながらマウスを上下に動かした時に視点を上下に動かす機能を追加してみましょう。細かい仕様はお任せするので、できる範囲で自由に作ってみてください。

# おまけ

- [iTween](https://assetstore.unity.com/packages/tools/animation/itween-84) をインポートする
- [SwitchCameras.unitypackage
](https://www.dropbox.com/s/nv0n7imqwmg7etn/SwitchCameras.unitypackage?dl=0) をインポートする