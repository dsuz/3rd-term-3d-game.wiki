今回は Photon を使ったネットワークを学ぶ。まずは Photon のサービスに登録し、SDK とサンプルをダウンロードして実行し、どのようなことができるか知る。その後、簡単なネットワークアプリを作成する。

# Photon に登録し、必要な設定をする

- [photon のサイト](https://www.photonengine.com/ja/photon) でユーザー登録し、サインインする
- 新しくアプリを２つ作る。設定は次の通り
  - Photon の種別: Photon Realtime, アプリケーション名: test realtime
  - Photon の種別: Photon Chat, アプリケーション名: test chat
  - 作ったアプリケーションのアプリケーション ID がどこに表示されているか確認する

# SDK をプロジェクトにインポートし、初期設定をする

- アセット [PUN2 - Free](https://assetstore.unity.com/packages/tools/network/pun-2-free-119922) をインポートする（API Updater は通してよい）
- PUN Setup にさっき作った Photon Realtime のアプリケーション ID をコピペする（これは誤って Skip してしまっても問題ない）
- Project から PhotonServerSettings を探し、インスペクタから Settings の下にある App Id Realtime と App Id Chat にそれぞれアプリケーション ID をコピペする
- メニューの Window > Photon Unity Networking の下にあるものをチェックしておく

※「Realtime の App Id を入れないと実行できない」ことに注意すること

# SDK に含まれるサンプルを実行する

- Build Settings を確認し、Windows アプリケーションをビルドする
- ビルドしたアプリケーションを２つ起動し、Basics と Feature Demos を操作してみる
- 一通り操作方法がわかったら、アプリを共有して、各自でアプリを起動して互いに接続し、操作してみる

# 簡単なアプリケーション（キャラクターの同期）をする
## 接続処理を作る

- 新しいシーン TestPhoton を作り、Build Settings の先頭にシーンを追加する
- 新しいスクリプト [NetworkManager](https://github.com/dsuz/3rd-term-3d-game/blob/4dcee5e254e042220246598840b55d0f01470a1a/Assets/NetworkManager.cs) を作る
- シーンに Empty Object を配置し、名前を Manager に変えて NetworkManager コンポーネントを追加する
- 実行して Console の出力を確認する
- ビルドして、ビルドした実行ファイルと Unity Editor を両方実行し、Console の出力を確認する

## キャラクターの位置情報を同期する

- シーン上の原点に Plane 配置する
- /Assets/Resources フォルダを作る（特殊な名前なので、必ずこの名前にすること）
- プレハブ PlayerPrefab を /Assets/Resources に移動する
- プレハブ PlayerPrefab をシーンに配置し、以下の設定をする
  - Player Controller (Script) を無効にする
  - Photon View コンポーネントを追加する
  - Photon Transform View コンポーネントを追加する
  - Photon View の Observed Components に同じオブジェクトの Photon Animator View コンポーネントをドラッグ＆ドロップして追加する
  - Apply ボタンをクリックしてシーン上での設定変更をプレハブに反映させる
  - プレハブ /Assets/Resources/PlayerPrefab に設定が反映されていることを確認する
- シーン上の PlayerPrefab を無効にするか削除する
- スクリプト NetworkManager の OnJoinedRoom() 内の SpawnPlayer の呼び出しをコメントインする
- 実行して、部屋に参加した後にプレイヤーが生成されることを確認する
- ビルドして、複数のアプリを起動したり Unity Editor からも実行して位置情報が同期されることを確認する

## キャラクターのアニメーション情報を同期する

- プレハブ /Assets/Resources/PlayerPrefab に対して次の設定変更をする
  - Photon Animator View コンポーネントを追加する
  - Photon Animator View の Synchronize Parameters をすべて Discrete にする
  - Photon View の Observed Components に Photon Animator View を追加する
- ビルドして、複数のアプリを起動したり Unity Editor からも実行してアニメーションが同期されることを確認する

# 課題
1. 頭の上に PhotonNetwork.LocalPlayer.NickName を表示する（参考: [uGUIをキャラクターの上に表示する手っ取り早い方法](https://tech.pjin.jp/blog/2017/07/14/unity_ugui_sync_rendermode/)）
1. 今まで作業していた SampleScene 上でマルチプレイできるようにする（カメラをどうするかがポイントとなる）
