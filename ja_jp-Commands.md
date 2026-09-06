# Brigadier コマンド構文リファレンス

*[[ホーム|ja_jp-Home]] / コマンド*

---

## 💻 Brigadier コマンド構文と仕様

サーバー管理者（権限レベル 2 / `LEVEL_GAMEMASTERS`）は、ネイティブコマンドを使用して設定の管理や検証シナリオを実行できます：

### 1. GameRule の動的管理 (`/gamerule`)
サーバーオプションは Minecraft のネイティブな `/gamerule` コマンドを通じていつでも動的に更新できます：

```
/gamerule betterdogs:bd_friendly_fire_protection false
/gamerule betterdogs:bd_wolf_min_scale_percent 80
/gamerule betterdogs:bd_debugging true
```

### 2. 組み込み Brigadier デバッグコマンドツリー (`/betterdogs`)

`/betterdogs` コマンドツリーは AI の挙動を検証するための高度なデバッグ機能を提供します。これらは `/gamerule betterdogs:bd_debugging true` で有効化されます：

```
/betterdogs debug personality <targets> <type>
/betterdogs debug action <targets> <actionType> [secondaryTarget]
/betterdogs debug territory
```

* **`/betterdogs debug personality <targets> <normal|aggressive|pacifist>`**: 選択した対象のオオカミの個性を強制的に設定します。
* **`/betterdogs debug action <targets> <actionType> [secondaryTarget]`**: 対象のオオカミに指定したソーシャルアクション（`howl`, `zoomies`, `beg`, `fetch` 等）を即座に実行させます。
* **`/betterdogs debug territory`**: プレイヤーの周囲に野生パックの縄張り抗争シナリオを生成し、抗争・統合・撤退AIをテストします。

---

*へ戻る [[ホーム|ja_jp-Home]] | を見る [[名前空間付きゲームルール一覧|ja_jp-GameRules]]*
