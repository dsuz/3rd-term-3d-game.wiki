# Particle System 

今回は Particle System の各パラメーターについて学び、まずは既存のパーティクルを編集して変えることができるようになることをまず目指す。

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

### 全部のパラメーターの解説を知りたいなら

- [Unity パーティクルシステム 基本説明](http://hayakawa-pencil-1951.hatenablog.com/entry/2016/08/06/065309)
- [Unity パーティクルシステム超入門](https://qiita.com/nenjiru/items/04d5dc9f518125394b19)
- [Unity ゲームエフェクト入門（書籍）](https://www.amazon.co.jp/dp/4798144126)
- "particle" "prewarm" "start speed" "start delay" のようなキーワードで検索するとよい

### 既存のパーティクルを編集してみる

Standard Assets のプレハブを編集してみる

ExplosionMobile の Start Color を変えてみるのがわかりやすい

このように「パラメーターの意味を確認する」>「変更した時にどう変わるか確認する」>「既存のものを編集してみる」という順番でやってみると学びやすい

### Emission モジュール

Emission モジュールでは Particle の放出量を決める

- Rate over Time: 時間当たりの放出数
- Rate over Distance: 移動距離当たりの放出量
- Busts: Time, Count, Cycles, Interval で「どのタイミングで」「いくつのパーティクルを」「何回」「どれくらいの間隔で」放出するか決める。なお Interval を 0.02 より小さくすると、放出されるパーティクルが少なくなる

ここでまた既存のパーティクルを編集してみる

ExplosionMobile の Sparks を編集してみるとよい

### Shape モジュール

Shape モジュールではパーティクルが放出される形状を設定する（パーティクルそのものの形ではない）

- Shape: 形状を決める。Shape の設定によってパラメーターが変わる。形状は gizmo として表示される
- Texture: テクスチャを貼る
- Position, Rotation, Scale: パーティクル射出方向を制御する

### Size over Lifetime モジュール

Size over Lifetime モジュールでは時間（寿命）経過に伴ってパーティクルのサイズを変化させる設定をする

- Separate Axes: デフォルトでは x, y, z 軸すべてのサイズが変化するが、これを有効にすると x, y, z 軸それぞれにサイズ変化を設定することができる
- Size: 大きさを設定する

## Hit Effect を作ってみる

ここまで学んだものを使って攻撃のヒットエフェクトを作る。

- リソース（テクスチャ）をダウンロードする
  - https://github.com/dsuz/3rd-term-3d-game/blob/11th-week/unitypackages/HitEffectResources.unitypackage をダウンロードしてインポートする
- 次のような親子関係の Particle System のオブジェクトを作る
  -  親: par1_alpha（爆発の中心となる光のエフェクト）
  -  子: parline1_add（星のように飛び散るエフェクト）
  -  子: ring1_add（輪っかが大きくなるエフェクト）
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
    - Size: Curve を選び、プリセットカーブの左から2目（まっすぐ大きくなる）を選ぶ