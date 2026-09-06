# 命名空間遊戲規則參考

*[[首頁|zh_tw-Home]] / 遊戲規則*

---

## ⚙️ 完整遊戲規則規範

**Vanilla Outsider: Better Dogs** 中的所有伺服器選項均透過前綴為 `betterdogs:` 的命名空間遊戲規則進行動態控制。伺服器管理員可隨時透過 `/gamerule` 或遊戲內指令套件進行修改。

### 分類：§lVanilla Outsider: Better Dogs

| GameRule 鍵 | 資料類型 | 預設值 | 功能描述 |
| :--- | :---: | :---: | :--- |
| `betterdogs:bd_wolf_spawn_multiplier_percent` | Integer | `150` | 群系生成設定中狼生成權重的百分比乘數（150 即 1.5倍 生成權重）。 |
| `betterdogs:bd_dynamic_climate_variants` | Boolean | `true` | 若為 true，基於氣候物理參數（雪地、灰燼、銹色、黑色、栗色）動態為模組群系解析狼毛色變體。 |
| `betterdogs:bd_wolf_min_scale_percent` | Integer | `70` | 狼的最小體型縮放百分比（70%）。控制實體渲染大小與實體碰撞箱。 |
| `betterdogs:bd_wolf_max_scale_percent` | Integer | `145` | 狼的最大體型縮放百分比（145%）。控制實體渲染大小與實體碰撞箱。 |
| `betterdogs:bd_storm_anxiety` | Boolean | `true` | 若為 true，雷暴天氣時狼會依據個性產生嗚咽與發抖反應。 |
| `betterdogs:bd_cliff_safety` | Boolean | `true` | 若為 true，防止狼在尋路或追擊目標時跌落危險懸崖或虛空。 |
| `betterdogs:bd_creeper_awareness` | Boolean | `true` | 若為 true，已馴服的狗能感知即將爆炸的苦力怕，並以 1.5倍 疾跑速度徑向逃離。 |
| `betterdogs:bd_creeper_evasion_enabled` | Boolean | `true` | 若為 true，啟用針對點燃苦力怕引線的戰術性疾跑規避防爆 AI。 |
| `betterdogs:bd_flee_low_health` | Boolean | `true` | 若為 true，低生命值（<30%）的狼會嘗試脫離戰鬥逃跑自保。 |
| `betterdogs:bd_friendly_fire_protection` | Boolean | `true` | 若為 true，防止主人透過橫掃攻擊或直接攻擊誤傷自己馴服的狗。 |
| `betterdogs:bd_dogs_eat_raw_food` | Boolean | `true` | 若為 true，馴服的狗會自動食用掉落在地上的生肉以自愈生命值。 |
| `betterdogs:bd_dogs_eat_cooked_food` | Boolean | `true` | 若為 true，馴服的狗會自動食用掉落在地上的熟肉以自愈生命值。 |
| `betterdogs:bd_enable_refuse_ground_food` | Boolean | `true` | 若為 true，部分自幼馴服出生的狗會擁有拒食地面食物的個性傾向。 |
| `betterdogs:bd_refuse_ground_food_chance` | Integer | `30` | 自幼馴服出生的狗產生拒食地面食物特徵的機率（0-100%）。 |
| `betterdogs:bd_favorite_treats` | Boolean | `true` | 若為 true，每隻狼擁有基於 UUID 種子的隱藏最愛零食，餵食後觸發急速狂奔與滿血自愈。 |
| `betterdogs:bd_aggressive_health` | Integer | `-10` | 攻擊型個性狼的額外生命值點數（以半顆心為單位，-10 為 -5 顆心）。 |
| `betterdogs:bd_aggro_speed_percent` | Integer | `15` | 攻擊型個性狼的疾跑速度百分比修飾符（+15% 移動速度）。 |
| `betterdogs:bd_aggro_dmg_percent` | Integer | `-15` | 攻擊型個性狼的攻擊傷害百分比修飾符（-15% 攻擊傷害）。 |
| `betterdogs:bd_aggro_follow_start` | Integer | `10` | 攻擊型個性狼開始跟隨主人的觸發距離（10 格）。 |
| `betterdogs:bd_aggro_chase_dist` | Integer | `50` | 攻擊型個性狼的最大追擊距離上限（50 格）。 |
| `betterdogs:bd_aggro_detect_range` | Integer | `20` | 攻擊型個性狼對敵對怪物的索敵感知範圍（20 格）。 |
| `betterdogs:bd_aggro_flee_chance` | Integer | `10` | 攻擊型個性狼在生命值過低時嘗試逃跑的機率（10%）。 |
| `betterdogs:bd_paci_health` | Integer | `20` | 和平型個性狼的額外生命值點數（以半顆心為單位，+20 為 +10 顆心）。 |
| `betterdogs:bd_paci_speed_percent` | Integer | `-10` | 和平型個性狼的疾跑速度百分比修飾符（-10% 移動速度）。 |
| `betterdogs:bd_paci_dmg_percent` | Integer | `15` | 和平型個性狼的攻擊傷害百分比修飾符（+15% 攻擊傷害）。 |
| `betterdogs:bd_paci_knockback_percent` | Integer | `50` | 和平型個性狼攻擊時施加的擊退力道百分比修飾符（+50% 擊退）。 |
| `betterdogs:bd_paci_follow_start` | Integer | `6` | 和平型個性狼開始跟隨主人的觸發距離（6 格）。 |
| `betterdogs:bd_paci_flee_chance` | Integer | `100` | 和平型個性狼在生命值過低時嘗試逃跑的機率（100%）。 |
| `betterdogs:bd_pacifist_guard_buffs` | Boolean | `false` | 若為 true，和平型守衛狗會向附近的主人施加生命恢復與抗性提升效果。 |
| `betterdogs:bd_normal_follow_start` | Integer | `10` | 普通型個性狼開始跟隨主人的觸發距離（10 格）。 |
| `betterdogs:bd_normal_flee_chance` | Integer | `50` | 普通型個性狼在生命值過低時嘗試逃跑的機率（50%）。 |
| `betterdogs:bd_spawn_normal_percent` | Integer | `60` | 野生普通型狼的自然生成權重百分比（60%）。 |
| `betterdogs:bd_spawn_aggro_percent` | Integer | `20` | 野生攻擊型狼的自然生成權重百分比（20%）。 |
| `betterdogs:bd_spawn_paci_percent` | Integer | `20` | 野生和平型狼的自然生成權重百分比（20%）。 |
| `betterdogs:bd_breed_same_chance` | Integer | `80` | 若雙親個性相同，後代 100% 繼承相同個性的基準機率（80%）。 |
| `betterdogs:bd_breed_same_other_chance` | Integer | `10` | 雙親個性相同時，後代突變為其他個性變體的機率（10%）。 |
| `betterdogs:bd_breed_mixed_dominant_chance` | Integer | `40` | 普通型與變體繁殖時，後代繼承顯性普通個性的機率（40%）。 |
| `betterdogs:bd_breed_mixed_recessive_chance` | Integer | `40` | 普通型與變體繁殖時，後代繼承隱性變體個性的機率（40%）。 |
| `betterdogs:bd_enable_inbred_curing` | Boolean | `true` | 若為 true，餵食金蘋果可治癒近親繁殖的遺傳懲罰。 |
| `betterdogs:bd_show_runt_particles` | Boolean | `false` | 若為 true，馴服的近親侏儒狼會散發微弱的腐肉粒子效果。 |
| `betterdogs:bd_guard_patrol_range_aggressive` | Integer | `12` | 攻擊型守衛狼的哨位巡邏半徑（12 格）。 |
| `betterdogs:bd_guard_patrol_range_normal` | Integer | `0` | 普通型守衛狼的哨位巡邏半徑（0 格為原地定點）。 |
| `betterdogs:bd_guard_patrol_range_pacifist` | Integer | `3` | 和平型守衛狼的哨位巡邏半徑（3 格）。 |
| `betterdogs:bd_horn_command_range` | Integer | `64` | 山羊角發出的指令能夠有效傳達給玩家擁有狼的最大距離（64 格）。 |
| `betterdogs:bd_horn_override_duration` | Integer | `600` | 山羊角戰術狀態覆蓋的持續時間（刻，600 刻即 30 秒）。 |
| `betterdogs:bd_allow_unrestricted_dog_riding` | Boolean | `false` | 若為 true，允許指揮狗騎乘任何實體或載具。 |
| `betterdogs:bd_gift_feed_threshold` | Integer | `10` | 馴服狼早晨帶來晨禮所需的累積友好互動次數門檻（10 次）。 |
| `betterdogs:bd_pack_flanking_tactics` | Boolean | `true` | 若為 true，狼群攻擊時會採用包抄側翼戰術，而非直線衝鋒。 |
| `betterdogs:bd_flanking_raycast_check` | Boolean | `true` | 若為 true，進行射線檢測以確保狼群側翼包抄路線不存在牆壁或懸崖深坑阻擋。 |
| `betterdogs:bd_nemesis_system` | Boolean | `true` | 若為 true，當狼群同伴被某種怪物殺害時，狼群將對該怪物類別記仇仇視。 |
| `betterdogs:bd_nemesis_duration_days` | Integer | `3` | 狼群對特定殺戮怪物類型保持宿敵仇恨的遊戲內天數（3 天）。 |
| `betterdogs:bd_debugging` | Boolean | `false` | 啟用詳細的系統除錯日誌並解鎖 `/betterdogs debug` 除錯子指令。 |

---

*返回 [[首頁|zh_tw-Home]] | 查看 [[Brigadier 指令套件參考|zh_tw-Commands]]*
