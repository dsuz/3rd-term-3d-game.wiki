# ターンベースのネットワークゲームを作る

今日学ぶこと

- ターン管理の基本として三目並べを作る
- Photon の RPC を利用してターンベースのネットワークゲーム（三目並べ）を作る
- UI を比率で指定することにより、配置の乱れない UI を作る
- ログファイルを使って動作確認することを学ぶ

## スタンドアローンの三目並べ（〇×ゲーム, tic-tac-toe）を作る

参考: [Creating a Tic-Tac-Toe game using only the UI](https://unity3d.com/jp/learn/tutorials/tic-tac-toe/introduction-and-setting-project?playlist=17111)

### 画面を作る（比率で UI を指定する）

Hierarchy 上で以下のようにオブジェクトを作る

- Canvas
  - TxtP1 (Text) 左上に配置する
  - TxtP2 (Text) 右上に配置する
  - GamePanel (Panel) 中央に配置する（※）
    - Line1 (Image) 〇×ゲームの線
    - Line2 (Image) 〇×ゲームの線
    - Line3 (Image) 〇×ゲームの線
    - Line4 (Image) 〇×ゲームの線
  - BtnStart (Button) 中央下部に配置する

（※）GamePanel 以下の設定は次のようにする
- GamePanel は Anchor を使って中央の 0.2~0.8 に配置する
- 各 Line は 0.32～0.35、0.65～0.68 に引く

### Check を作る

- 中心に Button を Anchor 0.4～0.6 で配置する
- Button の Image を無効にする
- 新しく [CheckController](https://github.com/dsuz/3rd-term-3d-game/blob/2aaaf6395def9c6708e2695c136972f3f3aeaedb/Assets/CheckController.cs) スクリプトを作り、Button に追加する
- Button の OnClick に自分自身をアサインし、CheckController.OnClick() を指定する
- Button をプレハブ化し、名前を CheckPrefab にする

### Check を配置する

- CheckPrefab を GamePanel 内に全部で 9 つ配置する
- Anchor は 0.08～0.28、0.4～0.6、0.72～0.92 で設定する
- ９つ配置したら、左上から順番に名前を Check0, Check1, ... , Check8 に変える

### ステートマシンを配置する

- Empty Object を作って名前を Manager に変え、新しく作った [TTTManager](https://github.com/dsuz/3rd-term-3d-game/blob/2aaaf6395def9c6708e2695c136972f3f3aeaedb/Assets/TTTManager.cs) スクリプトを追加する
- TTTManager コンポーネントを設定する
  - Check Array の Size を 9 にして、Element 0～8 に Check0～8 をアサインする
  - Txt P1 に TxtP1 をアサインする
  - Txt P2 に TxtP2 をアサインする
  - Start Button に BtnStart をアサインする
-　BtnStart オブジェクトの OnClick に TTTManager.StartGame() をアサインする

### 動作確認

- 実行して動作を確認する
- アスペクト比や Game ビューの大きさを変えて、画面を比率で指定したことの効果を確認する

## ネットワークに対応させる

参考: [RPCs and RaiseEvent](https://doc.photonengine.com/ja-jp/pun/v2/gameplay/rpcsandraiseevent)

### テストする

- 上記の RPCs and RaiseEvent の内容を試してみる
- [ログファイル](https://docs.unity3d.com/ja/2018.1/Manual/LogFiles.html)と Tail について学ぶ

### スタンドアロンのゲームをネットワーク対応する
- [CheckController](https://github.com/dsuz/3rd-term-3d-game/blob/83ea9e3f0c5dbae2c8c74ca5b38a90a9de72bfa5/Assets/CheckController.cs)、[TTTManager](https://github.com/dsuz/3rd-term-3d-game/blob/83ea9e3f0c5dbae2c8c74ca5b38a90a9de72bfa5/Assets/TTTManager.cs) を更新する
- CheckPrefab に Photon View コンポーネントを追加する
- Manager オブジェクトに Photon View コンポーネントを追加する
- BtnStart オブジェクトの OnClick に割り当てている関数を TTTManager.OnClickStartButton に変える
- Build Settings でシーンを追加し、ビルド→実行して動作確認する