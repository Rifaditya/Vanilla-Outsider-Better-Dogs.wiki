# 名前空間付きゲームルール一覧

*[[ホーム|ja_jp-Home]] / ゲームルール*

---

## ⚙️ ゲームルール完全仕様

**Vanilla Outsider: Better Dogs** のすべてのサーバー設定は、`betterdogs:` 接頭辞を持つ名前空間付き GameRule を通じて動的に管理されます。サーバー管理者は `/gamerule` やコマンドスイートから即座に変更可能です。

### カテゴリ: §lVanilla Outsider: Better Dogs

| ゲームルールキー | データ型 | 初期値 | 機能説明 |
| :--- | :---: | :---: | :--- |
| `betterdogs:bd_wolf_spawn_multiplier_percent` | Integer | `150` | バイオーム設定におけるオオカミのスポーン重み倍率（150 = 1.5倍）。 |
| `betterdogs:bd_dynamic_climate_variants` | Boolean | `true` | Modバイオームにおいて気候物理パラメータに基づき毛色テクスチャを動的決定する。 |
| `betterdogs:bd_wolf_min_scale_percent` | Integer | `70` | オオカミの最小スケール比率（70%）。描画サイズおよび当たり判定を制御。 |
| `betterdogs:bd_wolf_max_scale_percent` | Integer | `145` | オオカミの最大スケール比率（145%）。描画サイズおよび当たり判定を制御。 |
| `betterdogs:bd_storm_anxiety` | Boolean | `true` | true の場合、雷雨時に個性の度合いに応じてオオカミが怯え、震える。 |
| `betterdogs:bd_cliff_safety` | Boolean | `true` | true の場合、移動や追撃時に危険な崖や奈落へ転落することを防止する。 |
| `betterdogs:bd_creeper_awareness` | Boolean | `true` | true の場合、懐いた犬が爆発寸前のクリーパーを察知し、1.5倍速で退避する。 |
| `betterdogs:bd_creeper_evasion_enabled` | Boolean | `true` | true の場合、着火したクリーパーに対する戦術的な退避ダッシュを有効化する。 |
| `betterdogs:bd_flee_low_health` | Boolean | `true` | true の場合、HP低下時（<30%）に戦闘から離脱して逃走を試みる。 |
| `betterdogs:bd_friendly_fire_protection` | Boolean | `true` | true の場合、飼い主が誤って味方の犬へ攻撃ダメージを与えるのを防ぐ。 |
| `betterdogs:bd_dogs_eat_raw_food` | Boolean | `true` | true の場合、懐いた犬が地面に落ちた生の肉を自動で食べて回復する。 |
| `betterdogs:bd_dogs_eat_cooked_food` | Boolean | `true` | true の場合、懐いた犬が地面に落ちた焼いた肉を自動で食べて回復する。 |
| `betterdogs:bd_enable_refuse_ground_food` | Boolean | `true` | true の場合、懐いて生まれた子犬の一部が地面の餌を拒絶する性格を持つ。 |
| `betterdogs:bd_refuse_ground_food_chance` | Integer | `30` | 懐いて生まれた犬が地面の餌を拒絶する性格になる確率（0〜100%）。 |
| `betterdogs:bd_favorite_treats` | Boolean | `true` | true の場合、UUIDシードに基づく大好物のおやつを持ち、全回復とダッシュを発動する。 |
| `betterdogs:bd_aggressive_health` | Integer | `-10` | 攻撃型のオオカミに対する最大HP加算値（ハーフハート単位、-10でハート5個減少）。 |
| `betterdogs:bd_aggro_speed_percent` | Integer | `15` | 攻撃型のオオカミに対する戦闘ダッシュ速度補正（+15%）。 |
| `betterdogs:bd_aggro_dmg_percent` | Integer | `-15` | 攻撃型のオオカミに対する攻撃力補正（-15%）。 |
| `betterdogs:bd_aggro_follow_start` | Integer | `10` | 攻撃型のオオカミが飼い主の追従を開始する距離（10ブロック）。 |
| `betterdogs:bd_aggro_chase_dist` | Integer | `50` | 攻撃型のオオカミが敵を追撃する最大距離上限（50ブロック）。 |
| `betterdogs:bd_aggro_detect_range` | Integer | `20` | 攻撃型のオオカミが敵対モブを索敵する検知範囲（20ブロック）。 |
| `betterdogs:bd_aggro_flee_chance` | Integer | `10` | 攻撃型のオオカミが低HP時に逃走を試みる確率（10%）。 |
| `betterdogs:bd_paci_health` | Integer | `20` | 平和主義のオオカミに対する最大HP加算値（+20でハート10個増加）。 |
| `betterdogs:bd_paci_speed_percent` | Integer | `-10` | 平和主義のオオカミに対する戦闘ダッシュ速度補正（-10%）。 |
| `betterdogs:bd_paci_dmg_percent` | Integer | `15` | 平和主義のオオカミに対する攻撃力補正（+15%）。 |
| `betterdogs:bd_paci_knockback_percent` | Integer | `50` | 平和主義のオオカミによる攻撃のノックバック強化比率（+50%）。 |
| `betterdogs:bd_paci_follow_start` | Integer | `6` | 平和主義のオオカミが飼い主の追従を開始する距離（6ブロック）。 |
| `betterdogs:bd_paci_flee_chance` | Integer | `100` | 平和主義のオオカミが低HP時に逃走を試みる確率（100%）。 |
| `betterdogs:bd_pacifist_guard_buffs` | Boolean | `false` | true の場合、平和主義の警備犬が周囲の飼い主へ再生能力と耐性バフを付与する。 |
| `betterdogs:bd_normal_follow_start` | Integer | `10` | 普通型のオオカミが飼い主の追従を開始する距離（10ブロック）。 |
| `betterdogs:bd_normal_flee_chance` | Integer | `50` | 普通型のオオカミが低HP時に逃走を試みる確率（50%）。 |
| `betterdogs:bd_spawn_normal_percent` | Integer | `60` | 野生の普通型オオカミのスポーン比率（60%）。 |
| `betterdogs:bd_spawn_aggro_percent` | Integer | `20` | 野生の攻撃型オオカミのスポーン比率（20%）。 |
| `betterdogs:bd_spawn_paci_percent` | Integer | `20` | 野生の平和主義オオカミのスポーン比率（20%）。 |
| `betterdogs:bd_breed_same_chance` | Integer | `80` | 親の個性が一致している場合に同個性を継承する確率（80%）。 |
| `betterdogs:bd_breed_same_other_chance` | Integer | `10` | 親の個性が一致している場合に別バリアントへ変異する確率（10%）。 |
| `betterdogs:bd_breed_mixed_dominant_chance` | Integer | `40` | 普通型とバリアントの交配時に優性の普通型を継承する確率（40%）。 |
| `betterdogs:bd_breed_mixed_recessive_chance` | Integer | `40` | 普通型とバリアントの交配時に劣性のバリアントを継承する確率（40%）。 |
| `betterdogs:bd_enable_inbred_curing` | Boolean | `true` | true の場合、金のリンゴを与えることで近親交配のペナルティを治療できる。 |
| `betterdogs:bd_show_runt_particles` | Boolean | `false` | true の場合、近親交配の未熟児が腐肉のパーティクルを放つ。 |
| `betterdogs:bd_guard_patrol_range_aggressive` | Integer | `12` | 攻撃型のガード巡回半径（12ブロック）。 |
| `betterdogs:bd_guard_patrol_range_normal` | Integer | `0` | 普通型のガード巡回半径（0 = その場に留まる定点警備）。 |
| `betterdogs:bd_guard_patrol_range_pacifist` | Integer | `3` | 平和主義のガード巡回半径（3ブロック）。 |
| `betterdogs:bd_horn_command_range` | Integer | `64` | ヤギの角の戦術指示が届く最大距離（64ブロック）。 |
| `betterdogs:bd_horn_override_duration` | Integer | `600` | ヤギの角による戦術状態上書きの持続時間（600tick = 30秒）。 |
| `betterdogs:bd_allow_unrestricted_dog_riding` | Boolean | `false` | true の場合、犬にあらゆる乗り物エンティティへの乗車を指示できる。 |
| `betterdogs:bd_gift_feed_threshold` | Integer | `10` | 懐いた犬が朝のプレゼントを届けるために必要な友好スキンシップ回数（10回）。 |
| `betterdogs:bd_pack_flanking_tactics` | Boolean | `true` | true の場合、直線突撃ではなく敵の側面へ回り込む包囲戦術をとる。 |
| `betterdogs:bd_flanking_raycast_check` | Boolean | `true` | true の場合、側面回り込みルート上に壁や深い穴がないかレイキャスト検証を行う。 |
| `betterdogs:bd_nemesis_system` | Boolean | `true` | true の場合、仲間を倒した敵モブ種に対して一時的な怨恨を抱く。 |
| `betterdogs:bd_nemesis_duration_days` | Integer | `3` | 特定の敵モブ種に対して怨恨を保持するゲーム内日数（3日間）。 |
| `betterdogs:bd_debugging` | Boolean | `false` | AIシステムログを詳細出力し、`/betterdogs debug` コマンドを解禁する。 |

---

*へ戻る [[ホーム|ja_jp-Home]] | を見る [[Brigadier コマンド構文リファレンス|ja_jp-Commands]]*
