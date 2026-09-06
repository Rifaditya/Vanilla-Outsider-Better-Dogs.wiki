# 进度与成就指南

*[[首页|zh_cn-Home]] / 进度*

---

## 🏆 驯服/农业类进度树结构

**Vanilla Outsider: Better Dogs** 在 Minecraft 原生进度的「驯服/农业 (Husbandry)」选项卡下直接整合了 13 项专属自定义进度：

```
[驯服/农业根进度]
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

## 📜 完整进度参考表

| 进度标题 | 边框框架 | 展示图标 | 达成条件与触发机制 | 父级进度 |
| :--- | :---: | :---: | :--- | :--- |
| **严加戒备！ (On Guard!)** | 普通 (Task) | `minecraft:bone` | 潜行手持骨头首次指挥一只驯服的狼进入守卫模式 (`betterdogs:guard_wolf_personality`)。 | 根进度 |
| **护卫狼群 (A Pack of Guardians)** | 目标 (Goal) | `minecraft:iron_sword` | 潜行手持骨头将**每种个性**（普通、攻击、和平）的狼各至少一只置入守卫模式。 | 严加戒备！ |
| **巡逻时刻 (On Patrol)** | 目标 (Goal) | `minecraft:shield` | 让处于守卫状态的攻击型狼在其 12 格巡逻半径内击败一只敌对怪物 (`betterdogs:on_patrol`)。 | 严加戒备！ |
| **个性全家福 (A Pack of Personalities)** | 目标 (Goal) | `minecraft:wolf_spawn_egg` | 驯服**每种个性类型**的狼各至少一只：普通型、攻击型与和平型 (`betterdogs:tame_wolf_personality`)。 | 根进度 |
| **近亲繁殖 (Keep it in the family)** | 普通 (Task) | `minecraft:rotten_flesh` | 让两只近亲关系的狼（同窝兄弟姐妹或父母/子女）繁殖并产下一只近亲侏儒 (`betterdogs:inbred_wolf`)。 | 根进度 |
| **新鲜血液 (Fresh Blood)** | 目标 (Goal) | `minecraft:bone` | 将近亲侏儒与无血缘关系的野生或外来狼繁殖，产下健康幼崽以挽救血统 (`betterdogs:outcross_runt`)。 | 近亲繁殖 |
| **重新开始 (A Fresh Start)** | 挑战 (Challenge) | `minecraft:golden_apple` | 手持金苹果右键点击近亲侏儒将其彻底治愈 (`betterdogs:cure_inbred`)。奖励：100 经验。 | 近亲繁殖 |
| **双喜临门 (Double Trouble)** | 普通 (Task) | `minecraft:wolf_spawn_egg` | 繁殖两只驯服的狼并在单次繁殖中生出 **2 只幼崽** (`betterdogs:wolf_litter`)。 | 根进度 |
| **三阳开泰 (Triple Threat)** | 目标 (Goal) | `minecraft:wolf_spawn_egg` | 繁殖两只驯服的狼并在单次繁殖中生出 **3 只幼崽** (`betterdogs:wolf_litter`)。 | 双喜临门 |
| **幼犬倾盆 (Puppy Rain)** | 挑战 (Challenge) | `minecraft:wolf_spawn_egg` | 繁殖两只驯服的狼并迎来上限 **4 只幼崽** 的超级一窝 (`betterdogs:wolf_litter`)。奖励：100 经验。 | 三阳开泰 |
| **产仔传奇 (Litter Legend)** | 挑战 (Challenge) | `minecraft:experience_bottle` | 体验所有窝产规模：至少各经历一次生出 2 只、3 只和 4 只幼崽的繁殖。奖励：250 经验。 | 双喜临门 |
| **寻找新家 (Looking for a Home)** | 普通 (Task) | `minecraft:paper` | 潜行手持纸张右键点击自己的驯服狼，将其置于待领养状态 (`betterdogs:put_up_for_adoption`)。 | 根进度 |
| **自助服务 (Self-Service)** | 普通 (Task) | `minecraft:cooked_beef` | 让受伤的驯服狼自动食用掉落在地上的肉类自愈生命值 (`betterdogs:self_service`)。 | 根进度 |

---

## 🛠️ 触发器类型与技术判据

模组开发者和整合包作者可在自定义数据包中引用这些原生判据触发器：

* `betterdogs:tame_wolf_personality` — 当玩家驯服狼时触发。检查个性枚举 (`NORMAL`, `AGGRESSIVE`, `PACIFIST`)。
* `betterdogs:guard_wolf_personality` — 当狼进入守卫模式时触发。
* `betterdogs:inbred_wolf` — 当繁殖产生近亲侏儒幼崽时触发。
* `betterdogs:outcross_runt` — 当近亲侏儒与无血缘关系的狼交配成功时触发。
* `betterdogs:cure_inbred` — 当使用金苹果治愈近亲侏儒狼时触发。
* `betterdogs:wolf_litter` — 当幼崽生成时触发，传递一窝幼崽数量参数。
* `betterdogs:put_up_for_adoption` — 当对狼激活纸张领养状态时触发。
* `betterdogs:on_patrol` — 当攻击型守卫狼在巡逻防区内击杀怪物时触发。
* `betterdogs:self_service` — 当狗通过食用地面食物自愈时触发。

---

*返回 [[首页|zh_cn-Home]]*
