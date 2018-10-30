# 準備

- 「タイムオーバー後にゴールしてもゴール扱いになる」というバグがありました。これを修正するために [GameManager](https://github.com/dsuz/3rd-term-3d-game/blob/9c08f1fba5f18bb716caf86231fbaabba4ab2d2c/Assets/GameManager.cs) を更新してください。更新した後は実行し、一通り正しく実行できることを確認してください。UnassignedReferenceException が記録される場合は、GameManager にアサインしたオブジェクトが消えているので、もう一度アサインし直してください。


以下の２つのアセットをプロジェクトにインポートする

- 3D モデルの [Mr. Mo Character](https://assetstore.unity.com/
packages/3d/characters/mr-mo-character-57859)
- 3D モデルの [Fighter Pack Bundle FREE](https://assetstore.unity.com/packages/3d/animations/fighter-pack-bundle-free-36286)


3D モデルの [Goblin robber](https://assetstore.unity.com/packages/3d/characters/humanoids/goblin-robber-66959) アセットをダウンロード・インポートして

このモデルのプレハブはデフォルトで Rig の Animation Type が Generic になっているので、これを Humanoid に変更しましょう。