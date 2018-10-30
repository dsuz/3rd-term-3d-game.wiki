# 準備

- 「タイムオーバー後にゴールしてもゴール扱いになる」というバグがありました。これを修正するために [GameManager](https://github.com/dsuz/3rd-term-3d-game/blob/9c08f1fba5f18bb716caf86231fbaabba4ab2d2c/Assets/GameManager.cs) を更新してください。更新した後は実行し、一通り正しく実行できることを確認してください。UnassignedReferenceException が記録される場合は、GameManager にアサインしたオブジェクトが消えているので、もう一度アサインし直してください。

# 敵キャラクターを作る
## アセットをダウンロードする

- 以下の２つのアセットをプロジェクトにインポートする
  - 3D モデルの [Mr. Mo Character](https://assetstore.unity.com/
packages/3d/characters/mr-mo-character-57859)
  - 3D モデルの [Fighter Pack Bundle FREE](https://assetstore.unity.com/packages/3d/animations/fighter-pack-bundle-free-36286)
- アニメーションのプレビューを確認する
  - Project ウインドウから /Assets/Fighter Pack Bundle FREE/Berserker Fighter Mecanim Animation Pack FREE/Animations/Berserker@Punch を展開して Punch を選択する
  - Inspector からアニメーションのプレビューを確認する
  - Punch を選んだ状態で、メニューから Edit > Duplicate を選んで Punch を複製し、名前を PunchAnim に変える。PunchAnim を /Assets/ に移動しておく
- モデルをシーンに配置する。プレハブ /Assets/Mr. Mo Base Character/Prefab/MrMo_A をシーンに配置し、名前を Monkey に変える

## アニメーション遷移を作る
- Project ウインドウで /Assets/ フォルダを選んだ状態で、メニューから Assets > Create > Animator Controller を選んで新しいアセットを作り、名前を MonkeyAnimController に変える
- Project ウインドウで MonkeyAnimController を選んだ状態で、Animator ウインドウを表示する
- 右クリック > Create State > Empty を２回繰り返してステートを３つ作る。色のついているものの名前を Idle に変える。他の２つはそれぞれ Walk、Attack という名前に変える ![image](images/4th_week/3states.png)
- 各ステートを以下のように設定する
  - Idle
    - Motion: HumanoidCrouchIdle
  - Walk
    - Motion: HumanoidCrouchWalk
    - Speed: 5
  - Attack
    - Motion: PunchAnim
- Parameters として、Speed (Float) と Attack (Trigger) を追加する ![image](images/4th_week/parameters.png)
- 各ステートを右クリック > Make Transition を選び、次のように矢印（Transition、遷移）を繋げる  ![image](images/4th_week/transitions.png)
- 各 Transition を以下のように設定する
  - Idle → Walk
    - Has Exit Time: false
    - Conditions: Speed Greater 0.5
  - Walk → Idle
    - Conditions: Speed Less 0.5
  - Walk → Attack
    - Has Exit Time: false
    - Conditions: Attack
- Hierarchy から Monkey を選び、Animator コンポーネントの Controller に MonkeyAnimController をアサインする。Animator の Apply Root Motion にチェックが入っていたら外しておくこと
- この状態で実行し、動作確認をする。シーンウインドウと Animator ウインドウを見て、Parameter を手動で変更してアニメーションがそれに応じて変わることを確認する

### 課題

3D モデルの [Goblin robber](https://assetstore.unity.com/packages/3d/characters/humanoids/goblin-robber-66959) アセットをダウンロード・インポートし、このアセットの 3D モデルを使って Monkey と同様に「歩いて、殴る」ところまで作り、動作確認してください。

以下は、課題の条件と注意点です。

- Animator Controller は Monkey とは別に、Goblin 用に作ってください
- Monkey は、Idle で「しゃがみ」、Walk で「しゃがんで歩く」ように作りましたが、Goblin は普通に立って歩くように作ってください
- Goblin のモデルはデフォルトで Rig の Animation Type が Generic になっているので、これを Humanoid に変更しましょう

## アニメーションを制御するスクリプトを作る
- スクリプト [EnemyController](https://github.com/dsuz/3rd-term-3d-game/blob/555227e31d50f5946e2441f4290a84726ad37a7b/Assets/EnemyController.cs) を新規に作り、Monkey オブジェクトに追加する。
- Monkey に Sphere Collider と、まだ追加されていなかったら Character Controller を追加し、それぞれ次のように設定する
  - Character Controller
    - Center - Y: 1 （足元を合わせる）
  - Sphere Collider（攻撃範囲として設定する）
    - Is Trigger: true
    - Center: - Y: 1
    - Radius: 2
- 実行して動作を確認する。Monkey がプレイヤーを追いかけ、プレイヤーが近くにいると攻撃してくることを確認してください。現時点では攻撃されても何も起きなくてよいです

### 課題

Goblin も Monkey と同じようにプレイヤーを追いかけ、近づいたら攻撃するようにしてください。

## 攻撃の仕組みを追加する
- スクリプト [AttackController](https://github.com/dsuz/3rd-term-3d-game/blob/e00f556d4465c5fc30a7b78d0cf51e9e52c84629/Assets/AttackController.cs) を新規に作る
- Monkey の子オブジェクトとして 3D Object - Sphere を追加し、名前を AttackArea に変える
- AttackArea の位置を次のように調整する
  - Transform - Position - X: 0
  - Transform - Position - Y: 1
  - Transform - Position - Z: 1.5
  - Transform - Scale - X: 1.5
  - Transform - Scale - Y: 1.5
  - Transform - Scale - Z: 1.5
  - Sphere Collider - Is Trigger: true
- AttackArea に AttackController コンポーネントを追加する
- スクリプト [EnemyController](https://github.com/dsuz/3rd-term-3d-game/blob/e00f556d4465c5fc30a7b78d0cf51e9e52c84629/Assets/EnemyController.cs) を更新する
- Assets から PunchAnim を選択した状態で Animation ウインドウを開く
  - Time が 0:08 と 0:20 の場所にアニメーションイベントを追加する ![image](images/4th_week/animEvent.png)
  - 0:08 のアニメーションイベントには ActivateAttack() を、0:20 のアニメーションイベントには DeactivateAttack() をそれぞれ割り当てる
- Monkey オブジェクトの Enemy Controller コンポーネントの Attack Area に AttackArea オブジェクトをアサインする
- 実行して動作確認する。Monkey が攻撃する時に白い球が現れ、それに当たるとプレイヤーが跳ね飛ばされれば OK です。
- 白い球は見えて欲しくないので、AttackArea オブジェクトの Mesh Renderer を無効にして見えなくする
- 再度実行して動作確認し、Monkey が攻撃してきた時にパンチに当たるとプレイヤーが飛ばされることを確認する。白い球が出てきてはダメです。

### 課題 1

Goblin も Monkey と同じようにプレイヤーを攻撃して跳ね飛ばすようにしてください。

### 課題 2

プレイヤーが攻撃をくらった時に以下のような演出を加えてください。

- Particle Systems を使ったエフェクトを出現させる
- 効果音 (Sound Effect, SE, SFX) を鳴らす
