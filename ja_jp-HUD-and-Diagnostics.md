# HUD と診断ガイド

*[[ホーム|ja_jp-Home]] / HUD と診断*

---

## 🔍 Jade (WTHIT) HUD オーバーレイ連携

**Vanilla Outsider: Better Dogs** は **Jade (WTHIT)** 向けプラグイン (`BetterDogsJadePlugin`) を内蔵し、オオカミを見た際にステータス診断を表示します：

```
┌──────────────────────────────────────────────┐
│  オオカミ [攻撃的]                           │
│  体力: ❤❤❤❤❤❤❤❤❤❤ (20/20)               │
│  大好物のおやつ: 焼き豚             │
│  状態: 警備中 (ポスト: 12, 64, -145)      │
└──────────────────────────────────────────────┘
```

### HUD 項目

| HUD 項目 | 翻訳キー | 説明 |
| :--- | :--- | :--- |
| **個性バッジ** | `config.jade.plugin_vanilla-outsider-better-dogs.wolf_info` | 現在の個性（普通、攻撃的、平和主義）を表示。 |
| **未熟児警告** | `betterdogs.jade.inbred` | 近親交配ペナルティを負っている場合に警告を表示。 |
| **大好物のおやつ** | `betterdogs.jade.treat` | 判明している好物アイテムを表示。 |
| **動的HPバー** | `config.jade.plugin_vanilla-outsider-better-dogs.wolf_health` | 個性のHP補正を正確に反映したHPバーを描画。 |

---

## ✨ 視覚パーティクルと警戒濃度

### 1. ガード警戒パーティクル (`guardParticleDensity`)
ガードモード中のオオカミは哨兵ポストを示すパーティクルを放ちます：
* **設定値**: `off`, `low`, `medium` (初期値), `high`。
* **設定場所**: クライアント設定GUIまたは `config/betterdogs.json`。

### 2. 未熟児パーティクル (`bd_show_runt_particles`)
* **挙動**: 有効時 (`/gamerule betterdogs:bd_show_runt_particles true`)、未熟児オオカミが腐肉の粒子を放ちます。

---

## 🛠️ デバッグ棒と診断管理

デバッグを有効化 (`/gamerule betterdogs:bd_debugging true`) すると、管理者はショートカットを利用できます：

### バニラのデバッグ棒 (Debug Stick) ショートカット
* **個性の切り替え**: デバッグ棒を持ってオオカミを右クリックすると、個性が順繰りに切り替わります (`NORMAL` -> `AGGRESSIVE` -> `PACIFIST`)。
* **体型スケール切り替え**: スニーク＋デバッグ棒で右クリックすると、レンダリングサイズが切り替わります。
---

## 📋 ログ診断と NeoForge 警告について

* NeoForge 起動時の安全なアドバイザリ警告の詳細については、[[バージョン互換性マトリクス|ja_jp-Version-Compatibility]] を参照してください。

---
*へ戻る [[ホーム|ja_jp-Home]]*
