# Particle System 

今回は Particle System の各パラメーターについて学び、まずは既存のパーティクルを編集して変えることができるようになることをまず目指す。

今回使う素材をダウンロードしてインポートする。
[ダウンロード](https://github.com/dsuz/3rd-term-3d-game/blob/11th-week/unitypackages/ParticleEffectResources.unitypackage)

## Particle　System のオブジェクトを作る

Hierarchy ビューでシーンのルートを右クリックして GameObject > Effects > Particle System

## 各パラメーターの意味

まずはよく使うモジュールのパラメーターを確認していく

### Main モジュールのパラメーターを確認していく

パーティクルの全体的な設定を行う Main モジュールを見ていく。

まずはすぐに確認できるものから試していく。

- Looping: エフェクトをループ再生する
- Duration: 再生時間（Delay は含まない）
- Start Delay: 開始時の遅延
- Start Lifetime: パーティクルの生存時間
- Start Speed: 開始時のスピード
- Start Size: 開始時のサイズ
- Start Color: 開始時の色
- Gravity Modifier: 重力の影響を受ける係数
- Simulation Space: Local だと Transform に合わせてパーティクルも動く。World だと動かない
- Simulation Speed: Particle 再生の TimeScale に対する係数を設定する（Delay も含む）
- Delta Time: DeltaTime を使うか、Unscaled Delata を使うかを選ぶ - つまり Time.timeScale に影響されない実時間を使うか、それとも影響された deltaTime を使うか選ぶ
- Scaling Mode: 親の Scale を継承するかどうかを設定する。Hierarchy だと受ける。Local だと受けない。
- Play On Awake: オブジェクト生成時に再生する
- Max Particles: 放出されるパーティクルの最大数
- Stop Action: パーティクルの再生が停止した時に何が起きるかを設定する

[全てのプロパティ](https://docs.unity3d.com/ja/current/Manual/PartSysMainModule.html)

### 既存のパーティクルを編集してみる

Standard Assets のプレハブを編集してみる

ExplosionMobile の Start Color を変えてみるのがわかりやすい

このように「パラメーターの意味を確認する」>「変更した時にどう変わるか確認する」>「既存のものを編集してみる」という順番でやってみると学びやすい

### Emission モジュール

Emission モジュールでは Particle の放出量を決める

- Rate over Time: 時間当たりの放出数
- Rate over Distance: 移動距離当たりの放出量
- Busts: Time, Count, Cycles, Interval で「どのタイミングで」「いくつのパーティクルを」「何回」「どれくらいの間隔で」放出するか決める。なお Interval を 0.02 より小さくすると、放出されるパーティクルが少なくなる

[全てのプロパティ](https://docs.unity3d.com/ja/current/Manual/PartSysEmissionModule.html)

ここでまた既存のパーティクルを編集してみる

ExplosionMobile の Sparks を編集してみるとよい

### Shape モジュール

Shape モジュールではパーティクルが放出される形状を設定する（パーティクルそのものの形ではない）

- Shape: 形状を決める。Shape の設定によってパラメーターが変わる。形状は gizmo として表示される
- Texture: テクスチャを貼る
- Position, Rotation, Scale: パーティクル射出方向を制御する

[全てのプロパティ](https://docs.unity3d.com/ja/current/Manual/PartSysShapeModule.html)

### Size over Lifetime モジュール

Size over Lifetime モジュールでは時間（寿命）経過に伴ってパーティクルのサイズを変化させる設定をする

- Separate Axes: デフォルトでは x, y, z 軸すべてのサイズが変化するが、これを有効にすると x, y, z 軸それぞれにサイズ変化を設定することができる
- Size: 大きさを設定する

[全てのプロパティ](https://docs.unity3d.com/ja/current/Manual/PartSysSizeOverLifeModule.html)

### Render Mode モジュール

パーティクルの形、マテリアル、表示順などを設定をする

- Remder Mode: Billboard ではそのまま表示する。Stretched Billboard では延ばして表示する。
- Material: パーティクルにマテリアルを指定する
- Pivot: パーティクルの位置をずらす軸を設定する

[全てのプロパティ](https://docs.unity3d.com/ja/current/Manual/PartSysRendererModule.html)

### もっとたくさんのパラメーター解説を一覧で知りたいなら

- [Unity パーティクルシステム 基本説明](http://hayakawa-pencil-1951.hatenablog.com/entry/2016/08/06/065309)
- [Unity パーティクルシステム超入門](https://qiita.com/nenjiru/items/04d5dc9f518125394b19)
- [Unity ゲームエフェクト入門（書籍）](https://www.amazon.co.jp/dp/4798144126)
- "particle" "prewarm" "start speed" "start delay" のようなキーワードで検索するとよい

## Hit Effect を作る

ここまで学んだものを使って攻撃のヒットエフェクトを作る。

- 次の名前の Particle System のオブジェクトを作る
  -  par1_alpha（爆発の中心となる光のエフェクト）
  -  parline1_add（星のように飛び散るエフェクト）
  -  ring1_add（輪っかが大きくなるエフェクト）
- par1_alpha を設定する
  - Renderer モジュールを以下のように設定する
    - Material: eff_par2_alpha
  - Main モジュールを以下のように設定する
    - Duration: 2.00
    - Looping: Off
    - Start Lifetime: 0.2
    - Start Speed: 0
    - Start Size: 4
    - Start Color: 255, 255, 100, 255
  - Emisiion モジュールを以下のように設定する
    - Rate over Time: 0
    - Bursts: 0.00, 1, 1, 0
  - Shape モジュールはオフにする
  - Size over Lifetime モジュールを以下のように設定する
    - Size: Curve を選び、プリセットカーブの左から５番目（急に小さくなる）を選ぶ
- parline_add を設定する
  - Renderer モジュールを以下のように設定する
    - Render Mode: Stretched Billboeard
    - Length Scale: 10
    - Material: eff_par2_add
  - Main モジュールを以下のように設定する
    - Duration: 2.00
    - Looping: Off
    - Start Lifetime: Random Between Two Constants, 0.15, 0.2
    - Start Speed: 3.5
    - Start Size: 0.3
    - Start Color: 255, 255, 100, 255
  - Emission モジュールを以下のように設定する
    - Rate: 0
    - Bursts: 0, 30, 1, 0
  - Shape モジュールを以下のように設定する
    - Shape: Sphere
    - Radius: 1.94
  - Size over Lifetime モジュールを以下のように設定する
    - Size: Curve を選び、プリセットカーブの左から3番目（まっすぐ小さくなる）を選ぶ 
- ring1_add を設定する
  - Renderer モジュールを以下のように設定する
    - Material: eff_ring1_add
  - Main モジュールを以下のように設定する
    - Duration: 2.00
    - Looping: Off
    - Start Lifetime: 0.2
    - Start Speed: 0
    - Start Size: 3
    - Start Color: 255, 255, 100, 255
  - Emission モジュールを以下のように設定する
    - Rate: 0
    - Bursts: 0, 1, 1, 0
  - Shape モジュールはオフにする
  - Size over Lifetime モジュールを以下のように設定する
    - Size: Curve を選び、プリセットカーブの左から2つ目（まっすぐ大きくなる）を選ぶ
- エフェクトを重ねるためにオブジェクトの親子関係を設定する
  - parline1_add, ring1_add を par1_alpha の子に設定する

## その他のモジュール

### Color over Lifetime モジュール

Size over Lifetime モジュールでは時間（寿命）経過に伴ってパーティクルの色を変化させる

[マニュアル](https://docs.unity3d.com/ja/current/Manual/PartSysColorOverLifeModule.html)

## ビームを作る

ここまで学んだ設定を組み合わせてビームエフェクトを作る。

- 次の名前の Particle System オブジェクトを作る
  - glitter1_add（輝き）
  - parline1_add（ビーム）
  - parline1_alpha
- glitter1_add の Particle System を設定する
  - Renderer モジュールを次のように設定する
    - Material: eff_glitter1_add
  - Main モジュールを以下のように設定する
    - Looping: Off
    - Start Lifetime: 0.2
    - Start Speed: 0
    - Start Size: Random Between Two Constants, 2, 3
    - Start Rotation: Random Between Two Constants, 0, 360
    - Start Color: 86, 171, 255, 255
  - Emission モジュールを以下のように設定する
    - Rate: 25
  - Shape モジュールを Off にする
  - Size over Lifetime モジュールを次のように設定する
    - Size: Curve を選び、プリセットカーブの左から３つ目（まっすぐ小さくなる）を選ぶ
- parline1_add の Particle System を設定する
  - Renderer モジュールを次のように設定する
    - Render Mode: Stretched Billboard
    - Length Scale: 5
    - Material: eff_parline_add
  - Main モジュールを以下のように設定する
    - Looping: Off
    - Start Lifetime: 0.3
    - Start Speed: -0.1
    - Start Size: 8
  - Emission モジュールを以下のように設定する
    - Rate: 15
  - Shape モジュールを Off にする
  - Color over Lifetime モジュールを白→青に変わるように設定する
    - ３～４段階にグラデーションを設定するとよい
  - Size over Lifetime モジュールを次のように設定する
    - Size: Curve を選び、0.5 くらいから 1 になるようカーブを設定する
- parline1_alpha の Particle System を設定する
  - Renderer モジュールを次のように設定する
    - Render Mode: Stretched Billboard
    - Length Scale: 5
    - Sorting Fudge: -100
    - Material: eff_parl1_alpha
  - Main モジュールを以下のように設定する
    - Looping: Off
    - Start Lifetime: 1
    - Start Speed: 20
    - Start Size: Random Between Two Constants, 0.1, 0.2
    - Start Color: 150, 238, 255, 255
  - Emission モジュールを以下のように設定する
    - Rate: 100
  - Shape モジュールを次のように設定する
    - Shape: Cone
    - Angle: 3
    - Radius: 0.25
  - Color over Lifetime モジュールで徐々に透明になるよう設定する
- 各オブジェクトの親子関係を設定し、レーザーが射出する位置にキラキラを置くようにする