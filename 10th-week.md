## Topics
- Unity 2018.2 と 2018.3 ではシーンの互換性がない
- Unity 2018 でデバッグする時はアセットフォルダのコピーが必要
  - %userprofile%\AppData\Local\Unity\cache\packages\packages.unity.com からプロジェクト内にファイルを移動する必要がある
  - [Visual Studio 2017 を最新バージョンにする](https://docs.microsoft.com/ja-jp/visualstudio/install/update-visual-studio?view=vs-2017)のが推奨される解決方法
  - 詳しくは [Error building project with visual studio in Unity 2018 : Unity Package Source file not found error](https://forum.unity.com/threads/error-building-project-with-visual-studio-in-unity-2018-unity-package-source-file-not-found-error.530766/) で議論されている
- 条件付きブレークポイント (conditional breakpoint) を使ってみる

## ProBuilder をインポート（インストール）する
メニューの Window > Packaga Manager を選び、All を選んでリストの中から ProBuilder を選んでて Install ボタンを押す

※上記は Unity 2018 の手順です。2017 の場合は Asset Store からインポートします
※インストールには結構時間がかかります

## ProBuilder を使う
メニューの Tools > ProBuilder > ProBuilder Window を選ぶ

※ProBuilder Window 上で右クリックするとウインドウを設定できる

### Cube を作る
- New Shape Tool を使って Cube を作る、Dimensions を設定してグリッドを設定し、Build Cube を押して Cube を作る
- ツールボックスを確認する。左から「オブジェクト全体/頂点/辺/面」を意味する。
  - 面を選択して Cube を大きさを変えてみる
  - 辺を選択して形を変えてみる
  - 頂点を選択して形を変えてみる

### Stair を作る
- New Shape Tool を使って Stair を作る - 各パラメーターをいじってどのような階段ができるか確認する。Build Stair を押して Stair を作る
- ツールボックスを使って形を変えてみる
- Material を設定して色を変えてみる

### 他の Shape を作る
- Prism
- Cylinder
- Plane
- Door
- Pipe
- Cone
- Sprite
- Arch
- Icosahedron
- Torus


## 早めに終わったら
先週分の joint をやってみる
