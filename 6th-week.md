# MovingPlatform を Character Controller に対応させる

- 各 MovingPlatform オブジェクトに Box Collider を追加し、以下の設定をする
  - Is Trigger: true
  - Center: (0, 1, 0)
- [MovingPlatformController](https://github.com/dsuz/3rd-term-3d-game/blob/3b38408227aefa7922707cc55e970b58e4922707/Assets/MovingPlatformController.cs) を更新する
- 実行して Character Controller ベースのプレイヤーキャラクターが MovingPlatform に乗った時にも一緒に動くことを確認する

# HP ゲージを作る

- UI > Slider オブジェクトを追加し、名前を HpGauge に変える
- HpGauge の子オブジェクト Handle Slide Area を無効にする
- HpGauge - Slider コンポーネントを以下のように設定する
  - Interractable: false
- HpGauge の子オブジェクト BackGround の Color を赤にする
- HpGauge の子オブジェクト Fill Area > Fill を次のように設定する
  - Image コンポーネント > Color を緑にする
- Fill Area と Fill の Rect Transform コンポーネントを次のように設定する
    - Left: 0
    - Top: 0
    - Pos Z: 0
    - Right: 0
    - Bottom: 0
- これで Slider の Value を 0~1 まで動かし、左右いっぱいまで動けば OK です
- HP ゲージを左上に固定するために HpGauge - Rect Transform コンポーネントを次のように設定する
  - Anchor Preset: Top Left
  - Pos X: 90
  - Pos Y: -20
  - Scale: (1, 2, 1)

参考: [【uGUI】SliderでHPバーを作る](https://qiita.com/2dgames_jp/items/31435fcef08dcd04c499)

# HP ゲージをスクリプトから操作する

- [GameManager](https://github.com/dsuz/3rd-term-3d-game/blob/c7bb3b278e0a755e02b14187cb67c0429cac852c/Assets/GameManager.cs) を更新する
- [AttackController](https://github.com/dsuz/3rd-term-3d-game/blob/c7bb3b278e0a755e02b14187cb67c0429cac852c/Assets/AttackController.cs) を更新する
- Manager オブジェクト - GameManager コンポーネントの Hp Gauge に HpGauge をアサインする
- 実行して、ゲームスタート時には HP ゲージが満タンであること、敵から殴られたら HP ゲージが減ってゆくこと、HP ゲージがなくなったら Console に "Die." と出力されることを確認する

# タイトル画面を作る

- 新しいシーンを作り、TitleScene として保存する
- Camera コンポーネントを設定する
  - Projection: Orthographic
  - Clear Flags: Solid Color
  - Background: 好きな色

## TextMesh Pro を使って飾り文字を作る

- TextMesh Pro をインポートする
  - Unity 2018 の場合は最初から入っている。Project の Packages に入っていない場合はメニューの Window > Package Manager からインストールする
  - Unity 2017 の場合は Asset Store [（リンク）](https://assetstore.unity.com/packages/essentials/beta-projects/textmesh-pro-84126) からインポートする
- メニューの [GameObject] -> [UI] -> [TextMesh Pro -Text] を選んでオブジェクトを作り、作られたオブジェクトの名前を "TextMeshPro Text" から TitleText に変える
- TitleText の位置を適当に調整する - Reset Position してから Rect Transform - Pos Y を大きくするとちょうどよいでしょう
- TitleText の Text Mesh Pro UGUI コンポーネント - TEXT INPUT BOX に New Text という文字列が入っているので、これを適当に変える
- その他の Text Mesh Pro UGUI コンポーネントの設定を変えてみる。以下の設定を変えるとわかりやすいでしょう。
  - Font Asset
  - Material Preset
  - Font Style
  - Color Gradient にチェックを入れ、Gradient (Preset) を変更してみる
  - Font Size は大きくした方がよいでしょう。その時に２行にまたがってほしくない場合などは Alignment を中央に設定し Rect Transform - Width を大きくするとよいでしょう
- TextMesh Pro の詳しい使い方は [TextMeshProの使い方](https://qiita.com/hinagawa/items/b606c6a2fd56d559a375) を参照したり、アセットに付属しているサンプルシーンやプレハブを参考にしてください

### 課題

タイトル画面を飾り付けてください。

- TextMesh Pro を活用してタイトル文字を自由に飾り付けてください
- できる人は TextMesh Pro を使った日本語のタイトルを表示してみましょう。無料のフォントは [こちら](https://freesoft-100.com/web/freefont.html) からダウンロードできます。
- 背景を適当に飾り付けてもよいです。できる人は Animation を使ってみましょう

## スタートボタンを作る

- UI > Button でオブジェクトを作り、設定する
  - 名前を StartButton に変える
  - 位置を適当に変える
  - Text を Start に変える
- Asset Store から [Simple Fade Scene Transition System](https://assetstore.unity.com/packages/tools/particles-effects/simple-fade-scene-transition-system-81753) をインポートする
- スクリプト [SceneLoader](https://github.com/dsuz/3rd-term-3d-game/blob/f2d1126dc1ddf2135ee50d409979d09f666c0553/Assets/SceneLoader.cs) を新たに作る
- Empty Object を作り、名前を SceneLoader に変えて SceneLoader コンポーネントを追加する
- StartButton の On Click に、オブジェクト: SceneLoader、Function: SceneLoader.LoadScene をアサインし、パラメーターに GameScene を設定する
- メニューの File > Build Settings... から Scenes In Build に TitleScene, GameScene を追加する
- TitleScene を実行して Start ボタンを押したら GameScene に切り替わることを確認する

# GameScene からタイトルに戻る処理を加える

- GameScene を開く
- Manager オブジェクトに SceneLoader コンポーネントを追加する
- [SoundManager](https://github.com/dsuz/3rd-term-3d-game/blob/c816e70b7feb2c301011fe01326c69319784ce34/Assets/SoundManager.cs) を更新する
- 実行して、ゴールした時・タイムオーバー時にタイトル画面にフェードすることを確認する

# 課題

HP が 0 になった時にタイトル画面に遷移するようにしてください

- GameManager.Die() に処理を加えてましょう
- 適当に演出を加えましょう
- プレイヤーに HP が 0 になった時にアニメーションさせるのもよいです。SD_unitychan_motion_humanoid に KneelDown というアニメーションがあります。
