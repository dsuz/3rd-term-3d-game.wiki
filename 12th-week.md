# Post-Processing

Post-Processing は映像効果を与える仕組みです。これは Unity 2017 までは Image Effect と呼ばれていました。現在でも Image Effect はアセットストアから [Legacy Image Effects](https://assetstore.unity.com/packages/essentials/legacy-image-effects-83913) としてインポートできますが、組み込みの新しい機能である Post-Processing を使っていきましょう。

## 準備

- [Sci-Fi Styled Modular Pack](https://assetstore.unity.com/packages/3d/environments/sci-fi/sci-fi-styled-modular-pack-82913) をインポートする
- outpost with snow シーンを開く
- FPSController を配置する
- glass_panel_1_door オブジェクトの Box Collider を無効にする（ドアを通り抜けるため）

## Post Processing をインポートする

- メニューの Window > Package Manager を起動して、All から Post Processing をインストールする

## Post Processing を使う準備をする

- メニューの Assets > Create > Post-Processing Profile を選び、New Post-processing Profile を作る
- Main Camera のオブジェクトに Post-process Layer コンポーネントを追加する
- Post-process Layer コンポーネントの Layer を PostProcessing に変える
- シーンに Empty Object を追加し、以下の設定をする
  - 名前を PostProcessingManager に変える
  - Post Process Volume コンポーネントを追加し、次のように設定する
    - Is Global をチェックする
    - Profile に先ほど作った New Post-processing Profile をアサインする
  - Layer を PostProcessing に変える

## Post Processing を試す

よく使う Ambient Occlusion, Depth of Field をまず試してみる。

### Ambient Occlusion

互いに接近している面のつなぎ目を暗くする効果がある。

- PostProcessingManager オブジェクトの Post Process Volume コンポーネントにある Add effect... ボタンを押す
- Unity > Ambient Occulusion を選ぶ
- 追加された Ambient Occlusion を展開し、Intensity にチェックを入れてスライダーを右に動かすと、見た目が変わる
- 設定値の意味は以下の通り
  - Mode の Multi Scale は重い
  - Intensity を上げるとより暗くなる
  - Thickness Modifier/Radius は Mode を有効にすると使えるようになる

#### Bake した Ambient Occlusion と比較する

- PostProcessing の Ambient Occlution を切る
- Map オブジェクトを static にする
- メニューの Window > Rendering > Lighting Settings を選び、以下の設定をする
  - Environment の Ambient Mode を Baked にする
  - Lightmpping Setting の Ambient Occlusion を有効にする
- Light を Generate する

### Depth of Field

フォーカスがあたっているところはくっきり、そうでないところはぼやかして描画する

- PostProcessingManager オブジェクトの Post Process Volume コンポーネントにある Add effect... ボタンを押す
- Unity > Depth of Field を選ぶ
- Focus Distance をチェックして値を小さくしていくと、見た目が変わる
- 設定値の意味は以下の通り
  - Aperture: カメラの口径
  - Focul Length: レンズとフィルムの距離

#### その他

FramerateCounter を使って処理がどれくらい重くなるか調べてみる。

## その他の Post Processing

### Screen-Space Reflection

- SD_unitychan_Humanoid シーンを開いて Reflection Probe オブジェクトを無効にし、Post Processing の設定をする
- Post Process Volume コンポーネントに Screen Space Reflection を追加し、Preset に Overkill を選ぶ
- Screen Space Reflection の警告に従い、カメラの Rendering Path を deferred に変える
- Plane の Material を変更し、Smoothness と Metallic を大きくして、反射の様子を確認する

### Motion Blur

V2 ではなぜか非常に弱い Blur しかかけられなかった。Asset Store からダウンロードしたものを使ったほうがよいだろう。

## Motion Blur は Legacy Image Effects を使った方がよい

- [Legacy Image Effects](https://assetstore.unity.com/packages/essentials/legacy-image-effects-83913) をインポートする
- SD_unitychan_Humanoid シーンを開き、Main Camera に Motion Blur コンポーネントを追加する
- 実行しモーションを動かしてブラーが出ることを確認する

# Timeline

Timeline とは、プログラミングするのではなくシーケンスでアニメーション等を制御する仕組みです。Unity 2018 から追加されました。

## Animation Track を使う：Cube を回転させる

- シーン内に Cube を置く
- Cube に Playable Director コンポーネントを追加する
- Window > Sequencing > Timeline を選んで Timeline ウインドウを表示して、Hierarchy で Cube を選んだ状態にして、Timeline ウインドウ内の Create ボタンをクリックする。これで Timeline アセットが作られて自動的に Playable Director の Playable にアサインされる。
- Timeline ウインドウに Animation Track が追加されていことを確認する。（いったん Track を削除して追加方法を確認するとよい）
- 再生ヘッドが 0 フレームにあることを確認して Rec ボタンを押す
- Inspector の Transform - Rotation 上で右クリックして Add Key する
- 録音を停止する
- 再生ヘッドを適当な位置（300 フレームあたり）に移動して、もう一度再生ボタンを押す
- Cube の Transform - Rotation - Y に 360 を入力して、録音を停止する
- Timeline ウインドウで再生ヘッドをフレーム 0 に戻して、プレビュー再生ボタンをクリックする

流れとしては以下のようになる。

1. アニメーションを設定したいオブジェクトを Animation Track として追加する
2. キーを設定したい再生位置にヘッドを移動し、Rec を開始する
3. その位置で操作したい項目に対して Add Key して値を設定する
4. Rec を停止する
5. ヘッドを移動 > Rec 開始（> 必要ならば Add Key）> 値を設定 > Rec 停止、を繰り返す

## Activation Track を使う

- Timeline ウインドウから Add > Activation Track を選ぶ
- トラック上の None （Game Object) に対して適当な GameObject をアサインする
- シーケンス上の "Active" の範囲を変更し、プレビューを確認する

## キャラクターモデルに対して Animation Track を使う

- SD_unitychan_humanoid プレハブをシーンに置き、余計なスクリプトを無効にする
- Timeline ウインドウから Add > Animation Track を選ぶ
- トラック上の None (Animator) に SD_unitychan_humanoid オブジェクトをアサインする
- Animation（SD_unitychan_motion_humanoid に含まれる Standing@loop, Salute, Running@loop など）を Project ウインドウからシーケンスにドラッグ＆ドロップする
- シーケンス上のアニメーションの再生位置や長さを調整し、プレビューを再生する

## Audio Track を使う

- 引き続き同じ Timeline を使う
- Timeline ウインドウから Add > Audio Track を選ぶ
- SD_unitychan_humanoid オブジェクトに Audio Source を追加する
- SD_unitychan_humanoid オブジェクトをトラック上の None (Audio Source) にドラッグ＆ドロップする
- CasualGameSounds に含まれる AudioClip (DM-CGS-??) をシーケンス上にドラッグ＆ドロップする
- シーケンス上の AudioClip の再生位置や長さを調整し、プレビューを再生する