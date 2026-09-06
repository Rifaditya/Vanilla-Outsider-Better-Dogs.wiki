# 進度與成就指南

*[[首頁|zh_tw-Home]] / 進度*

---

## 🏆 農業類進度樹結構

**Vanilla Outsider: Better Dogs** 在 Minecraft 原生進度的「農業 (Husbandry)」分頁下直接整合了 13 項專屬自訂進度：

```
[農業根進度]
  └── On Guard!
        ├── A Pack of Guardians
        └── On Patrol
  └── A Pack of Personalities
  └── Keep it in the family
        ├── Fresh Blood
        └── A Fresh Start
  └── Double Trouble
        ├── Triple Threat
        │     └── Puppy Rain
        └── Litter Legend
  └── Looking for a Home
  └── Self-Service
```

---

## 📜 完整進度參考表

| 進度標題 | 邊框框架 | 展示圖示 | 達成條件與觸發機制 | 父級進度 |
| :--- | :---: | :---: | :--- | :--- |
| **嚴加戒備！ (On Guard!)** | 一般 (Task) | `minecraft:bone` | 蹲下手持骨頭首次指揮一隻馴服的狼進入守衛模式 (`betterdogs:guard_wolf_personality`)。 | 根進度 |
| **護衛狼群 (A Pack of Guardians)** | 目標 (Goal) | `minecraft:iron_sword` | 蹲下手持骨頭將**每種個性**（普通、攻擊、和平）的狼各至少一隻置入守衛模式。 | 嚴加戒備！ |
| **巡邏時刻 (On Patrol)** | 目標 (Goal) | `minecraft:shield` | 讓處於守衛狀態的攻擊型狼在其 12 格巡邏半徑內擊敗一隻敵對怪物 (`betterdogs:on_patrol`)。 | 嚴加戒備！ |
| **個性全家福 (A Pack of Personalities)** | 目標 (Goal) | `minecraft:wolf_spawn_egg` | 馴服**每種個性類型**的狼各至少一隻：普通型、攻擊型與和平型 (`betterdogs:tame_wolf_personality`)。 | 根進度 |
| **近親繁殖 (Keep it in the family)** | 一般 (Task) | `minecraft:rotten_flesh` | 讓兩隻近親關係的狼（同窩兄弟姐妹或父母/子女）繁殖並產下一隻近親侏儒 (`betterdogs:inbred_wolf`)。 | 根進度 |
| **新鮮血液 (Fresh Blood)** | 目標 (Goal) | `minecraft:bone` | 將近親侏儒與無血緣關係的野生或外來狼繁殖，產下健康幼崽以挽救血統 (`betterdogs:outcross_runt`)。 | 近親繁殖 |
| **重新開始 (A Fresh Start)** | 挑戰 (Challenge) | `minecraft:golden_apple` | 手持金蘋果點擊右鍵近親侏儒將其徹底治癒 (`betterdogs:cure_inbred`)。獎勵：100 經驗。 | 近親繁殖 |
| **雙喜臨門 (Double Trouble)** | 一般 (Task) | `minecraft:wolf_spawn_egg` | 繁殖兩隻馴服的狼並在單次繁殖中生出 **2 隻幼崽** (`betterdogs:wolf_litter`)。 | 根進度 |
| **三陽開泰 (Triple Threat)** | 目標 (Goal) | `minecraft:wolf_spawn_egg` | 繁殖兩隻馴服的狼並在單次繁殖中生出 **3 隻幼崽** (`betterdogs:wolf_litter`)。 | 雙喜臨門 |
| **幼犬傾盆 (Puppy Rain)** | 挑戰 (Challenge) | `minecraft:wolf_spawn_egg` | 繁殖兩隻馴服的狼並迎來上限 **4 隻幼崽** 的超級一窩 (`betterdogs:wolf_litter`)。獎勵：100 經驗。 | 三陽開泰 |
| **產仔傳奇 (Litter Legend)** | 挑戰 (Challenge) | `minecraft:experience_bottle` | 體驗所有每窩規模：至少各經歷一次生出 2 隻、3 隻和 4 隻幼崽的繁殖。獎勵：250 經驗。 | 雙喜臨門 |
| **尋找新家 (Looking for a Home)** | 一般 (Task) | `minecraft:paper` | 蹲下手持紙張點擊右鍵自己的馴服狼，將其置於待領養狀態 (`betterdogs:put_up_for_adoption`)。 | 根進度 |
| **自助服務 (Self-Service)** | 一般 (Task) | `minecraft:cooked_beef` | 讓受傷的馴服狼自動食用掉落在地上的肉類自愈生命值 (`betterdogs:self_service`)。 | 根進度 |

---

## 🛠️ 觸發器類型與技術判據

模組開發者和整合包作者可在自訂資料包中引用這些原生判據觸發器：

* `betterdogs:tame_wolf_personality` — 當玩家馴服狼時觸發。檢查個性列舉 (`NORMAL`, `AGGRESSIVE`, `PACIFIST`)。
* `betterdogs:guard_wolf_personality` — 當狼進入守衛模式時觸發。
* `betterdogs:inbred_wolf` — 當繁殖產生近親侏儒幼崽時觸發。
* `betterdogs:outcross_runt` — 當近親侏儒與無血緣關係的狼交配成功時觸發。
* `betterdogs:cure_inbred` — 當使用金蘋果治癒近親侏儒狼時觸發。
* `betterdogs:wolf_litter` — 當幼崽生成時觸發，傳遞一窩幼崽數量參數。
* `betterdogs:put_up_for_adoption` — 當對狼啟動紙張領養狀態時觸發。
* `betterdogs:on_patrol` — 當攻擊型守衛狼在巡邏防區內擊殺怪物時觸發。
* `betterdogs:self_service` — 當狗透過食用地面食物自愈時觸發。

---

*返回 [[首頁|zh_tw-Home]]*
