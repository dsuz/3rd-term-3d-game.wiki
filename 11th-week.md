# Particle System 

今回は Particle System の各パラメーターについて学び、まずは既存のパーティクルを編集して変えることができるようになることをまず目指す。

## Particle　System のオブジェクトを作る

Hierarchy ビューでシーンのルートを右クリックして GameObject > Effects > Particle System

## 各パラメーターの意味

### Main モジュールのパラメーターを確認していく

パーティクルの全体的な設定を行う Main モジュールを
まずはすぐに確認できるものからやっていく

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