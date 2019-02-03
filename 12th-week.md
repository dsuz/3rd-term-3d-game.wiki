今回のテーマは Post-Processing です。これは Unity 2017 までは Image Effect と呼ばれていました。現在でも Image Effect はアセットストアから [Legacy Image Effects](https://assetstore.unity.com/packages/essentials/legacy-image-effects-83913) としてインポートできますが、組み込みの新しい機能である Post-Processing を使っていきましょう。

# 準備

- [Sci-Fi Styled Modular Pack](https://assetstore.unity.com/packages/3d/environments/sci-fi/sci-fi-styled-modular-pack-82913) をインポートする
- outpost with snow シーンを開く
- FPSController を配置する

# Post Processing をインポートする

- メニューの Window > Package Manager を起動して、All から Post Processing をインストールする

# Post Processing を使う準備をする

- メニューの Assets > Create > Post-Processing Profile を選び、New Post-processing Profile を作る
- Main Camera のオブジェクトに Post-process Layer コンポーネントを追加する
- Post-process Layer コンポーネントの Layer を PostProcessing に変える
- シーンに Empty Object を追加し、以下の設定をする
  - 名前を PostProcessingManager に変える
  - Post Process Volume コンポーネントを追加し、次のように設定する
    - Is Global をチェックする
    - Profile に先ほど作った New Post-processing Profile をアサインする
  - Layer を PostProcessing に変える

# Post Processing を試す

## Ambient Occlusion

互いに接近している面のつなぎ目を暗くする効果がある。

- PostProcessingManager オブジェクトの Post Process Volume コンポーネントにある Add effect... ボタンを押す
- Unity > Ambient Occulusion を選ぶ
- 追加された Ambient Occlusion を展開し、Intensity にチェックを入れてスライダーを右に動かすと、見た目が変わる
- 設定値の意味は以下の通り
  - Mode の Multi Scale は重い
  - Intensity を上げるとより暗くなる
  - Thickness Modifier/Radius は Mode を有効にすると使えるようになる

### Bake した Ambient Occlusion と比較する

- PostProcessing の Ambient Occlution を切る
- Map オブジェクトを static にする
- メニューの Window > Rendering > Lighting Settings を選び、以下の設定をする
  - Environment の Ambient Mode を Baked にする
  - Lightmpping Setting の Ambient Occlusion を有効にする
- Light を Generate する
