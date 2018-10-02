# 準備
- マウスを持っていることを確認する
- Unity のバージョンを確認する〜今回は Unity 2018 を使って授業を行う
- Standard Assets がセットアップされているか確認する

# プロジェクトを作る
- 新しいプロジェクトを作る
  - Template は 3D を選ぶ
  - Enable Unity Analytics は off にする
- 以下の Standard Asset をインポートする
  - Cameras
  - Characters
  - Environment

# シーンと地面を作る
- 新しいシーンを作り、作業をする前にシーンを保存して名前を付ける。名前は好きなものでよいが、特に無い場合は GameScene という名前にしましょう。
- 原点に Terrain を作る
- 次のようにして Terrain に色や凹凸を付ける（白の平面だと視覚的に変化がわからないため）
  - 隆起させる
  - 雨を降らせてなめらかにする
  - テクスチャを貼る
  - 木を生やす

# 一人称視点にする
- Main Camera を削除するか、無効にする
- Project ウインドウから /Standard Assets/Characters/FirstPersonCharacter/Prefabs/FPSController プレハブをシーン内 Terrain 上の適当な場所に置く
- シーンを再生して動作を確認する
- 次のようなことをやってみて、どのような挙動の変化をするか確認する
  - FPSController の各種設定を変える。特に First Person Controller コンポーネントの設定を変える。設定の変更は実行中でもよい。
  - FPSController を同じフォルダにある RigidBodyFPSController に入れ替えて、各設定を変える

# 三人称視点にする
- FPSController/RigidBodyFPSController を無効にする
- /Standard Assets/Characters/ThirdPersonCharacter/Prefabs/ThirdPersonController プレハブを Terrain 上の適当な場所に置く
- ThirdPersonController オブジェクトの Tag を Player に設定する
- /Standard Assets/Cameras/Prefabs/MultipurposeCameraRig プレハブをシーン内の適当な場所に置く
- シーンを再生して動作を確認する
- 次のようなことをやってみて、どのような挙動の変化をするか確認する
  - ThirdPersonController の各種設定を変える
  - MultipurposeCameraRig の各種設定を変える
  - 実行中に Directional Light の Rotation や Light の設定を変える
- さらに次のことをやってみる
  - キャラクターにスポットライトが当たり続けるようにする
  - モデルを Unity ちゃん（[これ](http://unity-chan.com/download/releaseNote.php?id=UnityChan) or [ここ](http://unity-chan.com/download/)からダウンロードできる 3D モデル）に差し替える

# モバイル対応する
- Standard Asset の CrossPlatformInput をインポートする
# その他のアセットを使う
- Water
- Water (Basic)

- Standard Asset の Vehicles をインポートする
