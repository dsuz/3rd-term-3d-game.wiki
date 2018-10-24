# 音 (BGM, SE) を鳴らす
- Asset Store から次のアセットをプロジェクトにインポートする
  - [FREE Casual Game SFX Pack](https://assetstore.unity.com/packages/audio/sound-fx/free-casual-game-sfx-pack-54116) 
  - [Dark Future Music](https://assetstore.unity.com/packages/audio/music/electronic/dark-future-music-3777)
    - Asset Store からアセットをインポートした時は、Assets の下のどこにファイルがインポートされたか確認しておくこと
    - 音を鳴らして確認する方法を知っておくこと
- Hierarchy の Manager オブジェクトに、新しく作った [SoundManager スクリプト](https://github.com/dsuz/3rd-term-3d-game/blob/988453a16831bc9c40370ef043cf0c2225508541/Assets/SoundManager.cs)を追加する
- [GameManager スクリプト](https://github.com/dsuz/3rd-term-3d-game/blob/988453a16831bc9c40370ef043cf0c2225508541/Assets/GameManager.cs)を更新する
- Manager オブジェクトの Inspector から Sound Manager コンポーネントのフィールドに対して以下のようにオブジェクトをアサインする
  - Bgm: Military_LoneTrumpeteer_Loop
  - Get Item: DM-CGS-15
- Manager オブジェクトに AudioSource コンポーネントが追加されていない場合は、追加する。AudioSource コンポーネントの Play On Awake はチェックを外しておく
- 実行して BGM が流れ、ゴールまたはタイムオーバー時に BGM が止まること、さらにコインを取った時に SE が流れることを確認できれば OK です。

**課題:** ゴールした時とタイムオーバー時にも SE が流れるようにしてください。SE は何でもよいですが、選ぶのに困ったらゴールした時の SE は DM-CGS-18、タイムオーバー時は DM-CGS-17 を鳴らしてください。

# 内部変数を UI に表示する
- シーンに UI → Canvas オブジェクトを追加する。この時 Hierarchy に EventSystem オブジェクトが追加されたことを確認すること。
- Canvas オブジェクトの Canvas Scaler コンポーネントの設定を次のように変える
  - UI Scale Mode: Scale With Screen Size
  - Reference Resolution: X: 800, Y: 600
- Hierarchy 上の Canvas の下に UI → Text オブジェクトを追加し、名前を Time に変える。
- Time オブジェクトの設定を次のように変える
  - Rect Transform
    - Anchor: top right (preset)
    - Pos X, Pos Y: -150, -15
    - Width, Height: 300, 30
  - Text (Script)
    - Text: `Time: xxx.xxx / xxx.xxx`
    - Font Size: 24
    - Alignment: 右寄せ
    - Horizontal Overflow: Overflow
    - Color: カラーピッカーを使って濃い青にする
- [GameManager スクリプト](https://github.com/dsuz/3rd-term-3d-game/blob/d6e08bfab0b0c722025962cc154c1f9ec5a94540/Assets/GameManager.cs)を更新する
- Manager オブジェクト - Game Manger コンポーネント - Time Text フィールドに Time オブジェクトをアサインする（オブジェクトピッカーを使うとよいでしょう）

**課題:** 得点を画面に表示してください。設定は以下のガイドに沿うと間違いがないでしょう。

- Canvas の下に UI → Text オブジェクトを追加し、名前を Score に変える
- Score オブジェクトの設定を次のように変える
  - Rect Transform
    - Anchor: top right (preset)
    - Pos X, Pos Y: -150, -45
    - Width, Height: 300, 30
  - Text (Script)
    - Text: `Score: xxxxx`
    - Font Size: 24
    - Alignment: 右寄せ
    - Horizontal Overflow: Overflow

# 演出を加えた文字表示をする

- Canvas オブジェクトの下に UI → Text オブジェクトを追加し、名前を Start に変える
- Start オブジェクトの設定を次のように変える
  - Rect Transform
    - Pos X, Pos Y: 0, 0
  - Text (Script)
    - Text: `<b><i><color=orange>Game Start !</color></i></b>`
    - Font Size: 48
    - Alignment: 中央寄せ、中央寄せ
    - Horizontal Overflow: Overflow
    - Vertical Overflow: Overflow
  - 上記の Text はリッチテキストを使って書式を指定している。どのような書式が指定できるかはマニュアルの[リッチテキスト](https://docs.unity3d.com/ja/current/Manual/StyledText.html)に説明がある。
- Start オブジェクトに Animation コンポーネントを追加する
- Hierarchy で Start オブジェクトを選んだ状態で Animation ウインドウを開き、Create ボタンをクリックし、GameStart.anim という名前で保存する
- Inspector から Start オブジェクト - Animation コンポーネント - Animation フィールドに GameStart をアサインする
- Hierarchy で Start オブジェクトを選んだ状態で Animation ウインドウを開いて次の操作をする
  - Add Property → Rect Transform → Scale を選んで + をクリックして追加する
  - 最後のキーフレームを 2:00 に移動し、0:30 と 1:30 にキーフレームを追加する ![image](images/AddKeyFrames.png)
  - Scale.x を各キーフレームで以下の値になるように設定する
    - 0:00 0
    - 0:30 1
    - 1:30 1
    - 2:00 0 ![image](images/AnimationCurves.png)
  - Animation ウインドウの再生ボタンを押して動作を確認する
- シーンを再生して動作を確認する。Game Start! という文字が現れ、小さくなって消えれば OK です。
- Start オブジェクト - Animation コンポーネント - Play Automatically のチェックを外す
- [GameManager スクリプト](https://github.com/dsuz/3rd-term-3d-game/blob/8a95735bc6f067bf9baabf08dd7867de5f289e0b/Assets/GameManager.cs)を更新する
- Manger オブジェクト - GameManager コンポーネント - Start Anim に、シーン内の Start オブジェクトをアサインする
- シーンを再生して動作を確認する。Game Start! のアニメーションが終わってから BGM が鳴って Time の更新が始まれば OK です。
- これは uGUI に対してアニメーションクリップを割り当てることで動きを作っている。詳しいやり方や仕組みについては「uGUI アニメーション」で検索するとよいでしょう（例: [uGUIでAnimatorを使う：AnimationClipを作成、再生する](http://redfreshet.com/2015/09/17/unity_animator_2/)）

**課題:** 同じように演出を加えた文字をゴール時にも表示するようにしてください。
