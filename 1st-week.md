# 準備
- マウスを持っていることを確認する
- Unity のバージョンを確認する〜今回は Unity 2018 を使って授業を行う
- Standard Assets がセットアップされているか確認する
  - セットアップされていなかったら[ダウンロード アーカイブ](https://unity3d.com/jp/get-unity/download/archive)から「標準アセット」をダウンロード・インストールする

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
- メニューの File > Build Settings... から Platform を Android に変更する（Switch Platform ボタンを押すと Platform が変更される）
- Standard Asset の CrossPlatformInput をインポートする
- /Standard Assets/CrossPlatformInput/Prefabs/MobileSingleStickControl プレハブを Hierarchy にドラッグ＆ドロップする
- 画面にバーチャルスティックとボタンが出てこない場合はメニューの Mobile Input > Enable を選んで UI を有効にする（Mobile Input > Disable を選ぶと UI は無効になる）
- 実行してバーチャルスティックとボタンをマウスで操作し、キャラクターが動くことを確認する
- さらに次のことをやってみる
  - [「Unity Remote 5」の使い方](https://vracademy.jp/blog/?p=750)を参照して、スマホでキャラクターを操作する
  - スマホにビルドしてキャラクターを操作する

# その他のアセットを使う
## 水のアセット
- /Standard Assets/Environment/Water/Water/Prefabs/WaterProDaytime, WaterProNighttime プレハブをシーンに置く
- /Standard Assets/Environment/Water/Water4/Prefabs/Water4Simple, Water4Advanced プレハブをシーンに置く
- さらに次のことをやってみる
  - 水のプレハブの設定をそれぞれ変えて、どのように変化するか確認する
  - /Standard Assets/Environment/Water (Basic)/Prefabs/ にあるプレハブを試す

## 車のアセット
- Standard Asset の Vehicles をインポートする
- ThirdPersonController を無効にする
- /Standard Assets/Vehicles/Car/Prefabs/Car プレハブをシーン内 Terrain 上に配置する
- Car オブジェクトの Tag が Player になっていることを確認する
- 実行して車を操作する
- 次のことをやってみる
  - Car オブジェクトの各種設定を変えて、挙動の変化を確認する
  - Asset Store から車の 3D モデルをインポートしてモデルを差し替える
  - デフォルトでは WASD がアクセル/左折/ブレーキ/右折であるが、これを（コーディングなしで） Z=アクセル, X=ブレーキに変更する
  - /Standard Assets/Vehicles/Car/Prefabs/CarWaypointBased, /Standard Assets/Utility/WaypointCircuit を使って、自動運転する車を作る（参考：[unity waypointcircuit の検索結果](https://www.google.co.jp/search?q=unity+waypointcircuit)）

## フレームレート カウンタ
- /Standard Assets/Utility/Prefabs/FramerateCounter プレハブを Hierarchy にドラッグ＆ドロップする
- 実行して、画面中央上部にフレームレートカウンターが表示されることを確認する
- フレームレートが低い場合は負荷が高そうなオブジェクト（特に水）を無効にして数値が上がるか確認する

# 最後に
- Standard Assets Example プロジェクトが既にインストールされている場合は、開いて実行し、どのようなプロジェクトなのか確認する
  - インストールされていない場合は[ダウンロード アーカイブ](https://unity3d.com/jp/get-unity/download/archive)から「サンプルプロジェクト」をダウンロード・インストールする
- インポートした Standard Asset には他にどのようなものがあるか確認する。また、今回インポートしなかったパッケージにどのようなものがあるか確認する