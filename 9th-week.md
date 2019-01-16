## RenderTexture を使って鏡を作る
- Test シーンを開く
- Player オブジェクトから Photon 関係のコンポーネントを Remove Component して、Player Controller を有効にする
- Project ビュー内で右クリック > Create > Render Texture を選んで新しい Render Texture を作り、名前を MirrorTexture に変える
- Hierarchy ビューで右クリック > GameObject > 3D Object > Quad を選んで Quad オブジェクトを作り、名前を Mirror に変える
- Mirror の位置を適当に調整して見えるようにする
- Mirror の子オブジェクトとして Camera を作り、次のように設定する
  - Transform - Rotation: 0, 180, 0
  - Camera - Render Texture: MirrorTexture
- Mirror の Mesh Renderer - Materials に MirrorTexture をアサインする
- 動作確認して、鏡のような働きをするが、「左右が反転していない」ことを確認する
- Mirror の Transform - Scale を -1, 1, 1 に変えて動作確認し、鏡になることを確認する

## Reflection Probe を使う
- Project ビュー内で右クリック > Create > Material を選んで新しい Material を作り、名前を Reflection に変える
- Reflection の設定で Metallic, Smoothness を 1 にする
- シーン内に Empty Object を作って名前を Reflection に変え、次のように設定を変える
  - Transform - Position: 2, 1.5, 0
  - Reflection Probe コンポーネントを追加し、次のように設定する
    - Type: Realtime
    - Refresh Mode: Every Frame
    - Resolution: 512
- シーン内に Cube オブジェクトを作り、次のように設定する
  - 名前を MirrorCube に変える
  - Transform - Position: 2, 1, 0
  - Transform - Scale: 2, 2, 2
  - Mesh Renderer - Materials: Reflection

RenderTexture, Reflection Probe の使いどころについて考えてみる

## Occlusion Culling 
- Test シーンに壁で迷路を作る
- 壁を高くするとともにカメラを調整して、真後ろの近くから狙う。これにより視界を悪くする。
- 壁を動かした時は NavMesh の Bake を忘れないように
- 壁を Occluder Static かつ Occludee Static に設定する
- メニューの Window > Rendering > Occulusion Culling から Bake する
- 実行して Game ビューとシーンビューを両方確認し、Game ビューで映っていない壁がシーンビューから消えていることを確認する

## Joint を使ってみる
- Test シーンを開く
- 大きさ 0.1 の Sphere を上空に配置する。これを支点とする
- Cube を使って太さ 0.1、長さ 2 の棒作り、支点の真下に来るように配置する
- Cube を使って厚さ 0.1 の板を作り、棒の真下に来るように配置する
- ３つのオブジェクトに Rigidbody を追加する
  - 支点は重力で動かないよう Constraint を使って Position を固定する
  - 板は地面と平行状態に保たれるよう Constraint を使って Rotation を制限する
- 棒に Hinge Joint を２つ追加し、支点・板と接続する
- 支点に MovingPlatformController を追加する
- 実行して、ブランコのような動きをすることを確認する
- プレイヤーを操作して板に乗ってみて、以下を確認する
  - プレイヤーが乗ってもブランコの動きに影響が出ない
  - プレイヤーがブランコに乗った後、ブランコの動きに合わせてプレイヤーが動く必要がある

## Rigidbody を使った PlayerController を作る
- Assets/Resources/PlayerPrefab を duplicate し、名前を PlayerRigidbodyPrefab にする
- PlayerRigidbodyPrefab から Photon 関係のコンポーネントと PlayerController, CharacterController を削除する
- [PlayerControllerRigidbody](https://github.com/dsuz/3rd-term-3d-game/blob/45d05282578dceec2b496b1ad5c80451c8d88092/Assets/PlayerControllerRigidbody.cs) スクリプトを新規に作る
- シーン上の Player オブジェクトを無効にする
- PlayerRigidbodyPrefab をシーンに配置してオブジェクト名を Player に変える
- Player に以下の設定を追加する
  - PlayerControllerRigidbody コンポーネントを追加する
  - Rigidbody コンポーネントの Freeze Rotation にチェックを入れる
  - Sphere Collider を追加して Is Trigger にチェックを入れ、Radius を 0.15 にする
  - Capsule Collider を追加して Center - Y: 0.5、Radius: 0.15 に変更する
- カメラの Target を今作った Player に変える
- 実行して、プレイヤーがブランコに乗った時に先ほどと動きが違うことを確認する

※この PlayerControllerRigidbody のポイントは接地判定です