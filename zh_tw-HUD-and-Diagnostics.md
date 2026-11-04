# HUD 與診斷指南

*[[首頁|zh_tw-Home]] / HUD 與診斷*

---

## 🔍 Jade (WTHIT) HUD 浮層資訊整合

**Vanilla Outsider: Better Dogs** 原生內嵌了針對 **Jade (WTHIT)** 的官方外掛 (`BetterDogsJadePlugin`)，在注視狼實體時顯示即時夥伴診斷資訊：

```
┌──────────────────────────────────────────────┐
│  狼 [攻擊型]                           │
│  生命值: ❤❤❤❤❤❤❤❤❤❤ (20/20)               │
│  最愛零食: 熟豬肉             │
│  狀態: 守衛中 (哨位: 12, 64, -145)      │
└──────────────────────────────────────────────┘
```

### HUD 元件

| HUD 元件 | 本地化鍵名 | 功能說明 |
| :--- | :--- | :--- |
| **個性徽章** | `config.jade.plugin_vanilla-outsider-better-dogs.wolf_info` | 顯示當前啟動的個性特徵（普通型、攻擊型、和平型）。 |
| **近親侏儒警告** | `betterdogs.jade.inbred` | 當狼遭受近親繁殖懲罰時顯示鮮明的警告徽章。 |
| **最愛零食提示** | `betterdogs.jade.treat` | 顯示目標狼被發現的最愛零食物品。 |
| **動態血條顯示** | `config.jade.plugin_vanilla-outsider-better-dogs.wolf_health` | 渲染精確的最大生命值條，即時計入個性 HP 加成。 |

---

## ✨ 視覺粒子與警示濃度

### 1. 守衛警示粒子 (`guardParticleDensity`)
處於守衛模式的狼會散發微弱的視覺警示粒子，標示其活躍的哨兵防區：
* **可選檔位**：`off`（關閉）、`low`（低）、`medium`（中，預設）、`high`（高）。
* **設定路徑**：可在用戶端設定介面或 `config/betterdogs.json` 中調節。

### 2. 近親侏儒粒子 (`bd_show_runt_particles`)
* **行為表現**：若開啟（`/gamerule betterdogs:bd_show_runt_particles true`），已馴服的近親侏儒狼會散發微弱的腐肉粒子，幫助玩家直觀識別近親缺陷。

---

## 🛠️ 除錯棒與診斷管理

當透過 `/gamerule betterdogs:bd_debugging true` 啟用除錯模式後，伺服器管理員可使用快捷診斷工具：

### 原版除錯棒 (Debug Stick) 快捷操作
* **個性循環切換**：手持原版除錯棒點擊右鍵狼實體，可按順序循環切換個性 (`NORMAL` -> `AGGRESSIVE` -> `PACIFIST`)。
* **體型縮放調節**：蹲下 (Shift) + 手持除錯棒點擊右鍵狼實體，可循環切換其實體渲染體型縮放比例。
---

## 📋 控制台診斷與 NeoForge 警告說明

* 有關 NeoForge 安全控制台啟動警告的詳細說明，請參閱 [[版本相容性矩陣|zh_tw-Version-Compatibility]]。

---
*返回 [[首頁|zh_tw-Home]]*
