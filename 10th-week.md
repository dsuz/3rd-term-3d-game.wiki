## Topics
- Unity 2018.2 と 2018.3 ではシーンの互換性がない
- Unity 2018 でデバッグする時にキャッシュに入っているアセットが足りずにビルドエラーになる場合がある
  - [Visual Studio 2017 を最新バージョンにする](https://docs.microsoft.com/ja-jp/visualstudio/install/update-visual-studio?view=vs-2017)ことで解決する
  - %userprofile%\AppData\Local\Unity\cache\packages\packages.unity.com からプロジェクト内にファイルを移動しても解決するが、余計なファイルが増えるのであまりやるべきでない
  - 詳しくは [Error building project with visual studio in Unity 2018 : Unity Package Source file not found error](https://forum.unity.com/threads/error-building-project-with-visual-studio-in-unity-2018-unity-package-source-file-not-found-error.530766/) で議論されている
- 条件付きブレークポイント (conditional breakpoint) を使ってみる
- Error Pause について
- 例外処理について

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

### New Shape を作る

### 閉鎖空間のマップを作る

### その他の操作方法
- Object Selection（オブジェクト選択モード）
  - New Shape 基本形の3Dオブジェクトを作る
  - New Poly Shape 頂点選択 + 押し出しによって新しい3Dオブジェクトを作る
  - Smoothing
  - Vertex Colors 色を塗る
  - Material Editor マテリアル割り当てのショートカットを設定する
  - UV Editor
  - Select Hidden: Off 隠れている裏面も選択可能かを切り替える（Off = 選択しない）
  - Handle: World
  - Triangulate 選択したオブジェクトの四角い板ポリゴンを三角形に分割する
  - Conform Normals
  - Generate UV2
  - Export 選択したオブジェクトをプレハブや obj ファイルとして出力する
  - ProBuilderize 他のツールで作ったモデルを ProBuilder で使えるようにする
  - Center Pivot 回転軸をオブジェクトの中心に移動する
  - Mirror Objects 選択したオブジェクトを反転反転させたオブジェクトを新たに作る
  - Merge Objects 選択した２つのオブジェクトを１つのオブジェクトに結合する
  - Flip Normals メッシュ（とコライダー）の方向を反転させる
  - Freeze Transform モデルの現在の位置を原点として設定し直す
  - Subdivide Object オブジェクトのポリゴンを分割する（各辺の中心に頂点を追加して分割する）
  - Set Trigger
  - Set Collider
- Vertex Selection （頂点選択モード）
  - Shift: Difference Shift + ドラッグした時に選択した要素の選んだ状態をどう変えるか切り替える（デフォルトは「選択していない⇔選択している」を切り替える）
  - Select by Material
  - Select by Colors
  - Select Holes メッシュの穴が開いている部分を選択する
  - Grow Selection 選択範囲を増やす（隣も洗濯する）
  - Shrink Selection 選択範囲を減らす
  - Invert Selection 選択範囲を反転する（選択⇔非選択を入れ替える）
  - Connect Vertices 選択した複数の頂点を繋いで辺にする
  - Fill Hole メッシュの穴が開いている部分を埋める
  - Split Vertices 選んでいる頂点を分割・複製する（元の頂点と同じ位置に複製される）
  - Collapse Vertices 選択した複数の頂点を統合してまとめる
  - Weld Vertices 選択した複数の頂点を溶接してまとめる
  - Set Pivot 選択した要素を軸の中心にする
- Edge Selection（辺選択モード）
  - Rect: Intersect
  - Select Edge Loop
  - Select Edge Ring
  - Bevel 角を切り取る（面取りする）。辺選択モードでは選んだ辺を面取りする。面選択モードでは選んだ面の辺を面取りする
  - Connect Edges 選択した複数の辺をつなぐ辺を新しく作る
  - Extrude Edges 辺を押し出す
  - Bridge Edges 選んだ複数の辺をつなぐ面を作る
  - Insert Edge Loop
  - Subdivide Edges 選んだ辺を２つに分割する
- Face Selection（面選択モード）
  - Select Face Loop
  - Select Face Ring
  - Subdivide Faces 選択した面を分割する
  - Triangulate Faces 選択した面を三角形に分割する
  - Detach Faces 面をメッシュから切り離す
  - Exclude Faces 面を押し出す
  - Delete Faces 面を削除する
  - Flip Face Normals 面のメッシュ（とコライダー）の方向を逆転させる
  - Merge Faces 選択した複数の面を結合する
  - Flip Face Edge

### 参考資料
- [Unity2018から標準搭載されるProBuilderを使ってみる](https://gametukurikata.com/mesh/probuilder)
インポートのやり方と、一つ一つの命令の意味が載っている。情報がやや古いので要注意。
- [ProBuilderで超適当に超適当なステージを作る](http://tsubakit1.hateblo.jp/entry/2018/02/22/232426)
屋内マップを簡単に作るやり方
- [ProBuilderがなんか重い対処](http://tsubakit1.hateblo.jp/entry/2018/05/15/220000)
Probuilder のライティングが重くなった時の対処方法と解説
- [ProBuilderで作ったパーツを組み替えてステージを作る](http://tsubakit1.hateblo.jp/entry/2018/05/13/193439)
マップのパーツを作って組み合わせるやり方
- [ProBuilderで作ったステージに色を塗る](http://tsubakit1.hateblo.jp/entry/2018/04/10/085717)
Vertex Color Editor の説明

