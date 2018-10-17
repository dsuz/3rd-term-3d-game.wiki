# 準備
前回のクラスの終わりの状態から、3D TPS アクションのためのオブジェクトを除いて不要なオブジェクトをシーンから取り除いておく。

# スクリプトによる簡単な制御
- Cube を使ってゴールとなるオブジェクトを作る
  - 名前を Goal にする
  - Scale を 2, 2, 1 くらいにする（適当）
  - シーン内に適当に配置する。プレーヤーから遠いとテストが面倒なので注意
  - Collider の設定を Trigger にする
  - スクリプト [GoalController](https://github.com/dsuz/3rd-term-3d-game/blob/c75b78985e9e505c949bc6ed67881ee768203110/Assets/GoalController.cs) を追加する
  - 動作確認する。ゴールに入ったらコンソールにログが出ればOK
- Cylinder を使ってコイン（取ると点が入るアイテム）を作る
  - 名前を Coin にする
  - Rotation を 90, 0, 0、Scale を 1, 0.1, 1 くらいにする（適当）
  - Collider の設定を Trigger にする
  - スクリプト [CoinController](https://github.com/dsuz/3rd-term-3d-game/blob/c75b78985e9e505c949bc6ed67881ee768203110/Assets/CoinController.cs) を追加する
  - 動作確認する。コインを取ったらコンソールにログが出て、コインが消えたらOK
- Cube を使って MovingPlatform（動く床）を作る
  - 名前を MovingPlatform にする
  - Scale を 1.5, 0.3, 1.5 くらいにする（適当）
  - スクリプト [MovingPlatformController](https://github.com/dsuz/3rd-term-3d-game/blob/c75b78985e9e505c949bc6ed67881ee768203110/Assets/MovingPlatformController.cs) を追加する
  - 動作確認する。プレイヤーが動く床に乗った後、落ちてしまうことを確認する。確認したら MovingPlatformController からコメントアウトされている部分を戻して、もう一度実行して床に乗ってみる。
- 課題
  - MovingPlatform のパラメーターを変えてみて、どのように動きが変わるのか確認する
  - MovingPlatform と Coin を組み合わせ、高いところにある「止まっている」コインを取るようなステージを作り、実際に取れることを確認する
  - MovingPlatform と Coin を組み合わせて、高いところにある「床と一緒に動く」コインを取るようなステージを作り、実際に取れることを確認する

# エフェクトを追加する (particle systems)
- Standard Assets の ParticleSystems をインポートする
- ExplosionMobile をシーンに置いてみて、どんなエフェクトなのかを確認する
- [CoinController](https://github.com/dsuz/3rd-term-3d-game/blob/7a9ed7fbf92da77dfecd44db332c39b98a0a0a5b/Assets/CoinController.cs) のコードを更新する
- Coin オブジェクトの Inspector の設定に ExplosionMobile をアサインし、動作確認する → コインを取って爆発したらOK

- 課題
  - 上と同じやり方で、「ゴールしたら花火が上がる」ようにしてください

# ゲーム全体を制御する
- 空の GameObject を Manager という名前でシーンに作る **（名前は大文字小文字まで一致させること）**
- スクリプト [GameManager](https://github.com/dsuz/3rd-term-3d-game/blob/0a049183f70c05358e857a1e67c24b3b313cc95b/Assets/GameManager.cs) を追加する
- [CoinController](https://github.com/dsuz/3rd-term-3d-game/blob/0a049183f70c05358e857a1e67c24b3b313cc95b/Assets/CoinController.cs), [GoalController](https://github.com/dsuz/3rd-term-3d-game/blob/0a049183f70c05358e857a1e67c24b3b313cc95b/Assets/GoalController.cs) を更新する
- 実行して、以下の時にログが出ることを確認する
  - ゲーム開始時
  - コイン取得時
  - ゴール時
  - タイムオーバー時