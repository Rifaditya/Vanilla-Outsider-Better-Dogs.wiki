# Справочник игровых правил GameRules

*[[Главная|ru_ru-Home]] / GameRules*

---

## ⚙️ Полный список игровых правил

Все параметры сервера в **Vanilla Outsider: Better Dogs** динамически управляются через GameRules с префиксом `betterdogs:`. Операторы могут изменять их в реальном времени через команду `/gamerule`.

### Категория: §lVanilla Outsider: Better Dogs

| Ключ GameRule | Тип данных | По умолчанию | Описание |
| :--- | :---: | :---: | :--- |
| `betterdogs:bd_wolf_spawn_multiplier_percent` | Integer | `150` | Множитель шанса спавна волков в биомах (150 = 1.5x вес спавна). |
| `betterdogs:bd_dynamic_climate_variants` | Boolean | `true` | Динамический расчет окраса волков для модовых биомов по климатической физике. |
| `betterdogs:bd_wolf_min_scale_percent` | Integer | `70` | Минимальный процент масштаба волка (70%). Влияет на размер рендера и хитбокс. |
| `betterdogs:bd_wolf_max_scale_percent` | Integer | `145` | Максимальный процент масштаба волка (145%). Влияет на размер рендера и хитбокс. |
| `betterdogs:bd_storm_anxiety` | Boolean | `true` | Если true, волки скулят и дрожат во время грозы в зависимости от характера. |
| `betterdogs:bd_cliff_safety` | Boolean | `true` | Если true, предотвращает падение волков с опасных обрывов при перемещении. |
| `betterdogs:bd_creeper_awareness` | Boolean | `true` | Если true, прирученные собаки замечают раздувающихся криперов и убегают со скоростью 1.5x. |
| `betterdogs:bd_creeper_evasion_enabled` | Boolean | `true` | Если true, включает тактическое уклонение от взрыва крипера. |
| `betterdogs:bd_flee_low_health` | Boolean | `true` | Если true, волки с низким уровнем здоровья (<30%) пытаются сбежать из боя. |
| `betterdogs:bd_friendly_fire_protection` | Boolean | `true` | Если true, предотвращает нанесение урона владельцем своим собакам. |
| `betterdogs:bd_dogs_eat_raw_food` | Boolean | `true` | Если true, прирученные собаки автоматически едят брошенное на землю сырое мясо. |
| `betterdogs:bd_dogs_eat_cooked_food` | Boolean | `true` | Если true, прирученные собаки автоматически едят брошенное на землю приготовленное мясо. |
| `betterdogs:bd_enable_refuse_ground_food` | Boolean | `true` | Если true, некоторые собаки, рожденные прирученными, отказываются есть с земли. |
| `betterdogs:bd_refuse_ground_food_chance` | Integer | `30` | Шанс в процентах (0-100), что собака откажется от еды с земли. |
| `betterdogs:bd_favorite_treats` | Boolean | `true` | Если true, у каждого волка есть скрытое любимое лакомство (по UUID). |
| `betterdogs:bd_aggressive_health` | Integer | `-10` | Бонусные очки здоровья (полусердца) для агрессивных волков (-5 сердец). |
| `betterdogs:bd_aggro_speed_percent` | Integer | `15` | Модификатор скорости бега для агрессивных волков (+15% скорости). |
| `betterdogs:bd_aggro_dmg_percent` | Integer | `-15` | Модификатор урона атаки для агрессивных волков (-15% урона). |
| `betterdogs:bd_aggro_follow_start` | Integer | `10` | Дистанция начала следования для агрессивных волков (10 блоков). |
| `betterdogs:bd_aggro_chase_dist` | Integer | `50` | Максимальная дистанция погони для агрессивных волков (50 блоков). |
| `betterdogs:bd_aggro_detect_range` | Integer | `20` | Дальность обнаружения врагов для агрессивных волков (20 блоков). |
| `betterdogs:bd_aggro_flee_chance` | Integer | `10` | Шанс побега агрессивных волков при низком здоровье (10%). |
| `betterdogs:bd_paci_health` | Integer | `20` | Бонусные очки здоровья (полусердца) для пацифистов (+10 сердец). |
| `betterdogs:bd_paci_speed_percent` | Integer | `-10` | Модификатор скорости бега для пацифистов (-10% скорости). |
| `betterdogs:bd_paci_dmg_percent` | Integer | `15` | Модификатор урона атаки для пацифистов (+15% урона). |
| `betterdogs:bd_paci_knockback_percent` | Integer | `50` | Модификатор отбрасывания при атаке для пацифистов (+50%). |
| `betterdogs:bd_paci_follow_start` | Integer | `6` | Дистанция начала следования для пацифистов (6 блоков). |
| `betterdogs:bd_paci_flee_chance` | Integer | `100` | Шанс побега пацифистов при низком здоровье (100%). |
| `betterdogs:bd_pacifist_guard_buffs` | Boolean | `false` | Если true, собаки-пацифисты накладывают Регенерацию и Сопротивление на владельца. |
| `betterdogs:bd_normal_follow_start` | Integer | `10` | Дистанция начала следования для обычных волков (10 блоков). |
| `betterdogs:bd_normal_flee_chance` | Integer | `50` | Шанс побега обычных волков при низком здоровье (50%). |
| `betterdogs:bd_spawn_normal_percent` | Integer | `60` | Вес спавна для обычных диких волков (60%). |
| `betterdogs:bd_spawn_aggro_percent` | Integer | `20` | Вес спавна для агрессивных диких волков (20%). |
| `betterdogs:bd_spawn_paci_percent` | Integer | `20` | Вес спавна для диких волков-пацифистов (20%). |
| `betterdogs:bd_breed_same_chance` | Integer | `80` | Шанс наследования точного характера родителей при совпадении (80%). |
| `betterdogs:bd_breed_same_other_chance` | Integer | `10` | Шанс мутации в другой характер при совпадении родителей (10%). |
| `betterdogs:bd_breed_mixed_dominant_chance` | Integer | `40` | Шанс доминантного наследования Normal при скрещивании (40%). |
| `betterdogs:bd_breed_mixed_recessive_chance` | Integer | `40` | Шанс рецессивного наследования варианта при скрещивании (40%). |
| `betterdogs:bd_enable_inbred_curing` | Boolean | `true` | Если true, кормление золотым яблоком лечит штрафы инбридинга. |
| `betterdogs:bd_show_runt_particles` | Boolean | `false` | Если true, собаки-карлики от инбридинга испускают частицы гнилой плоти. |
| `betterdogs:bd_guard_patrol_range_aggressive` | Integer | `12` | Радиус патруля агрессивного стража (12 блоков). |
| `betterdogs:bd_guard_patrol_range_normal` | Integer | `0` | Радиус патруля обычного стража (0 = фиксированный пост). |
| `betterdogs:bd_guard_patrol_range_pacifist` | Integer | `3` | Радиус патруля стража-пацифиста (3 блока). |
| `betterdogs:bd_horn_command_range` | Integer | `64` | Максимальная дистанция команд козьего рога (64 блока). |
| `betterdogs:bd_horn_override_duration` | Integer | `600` | Длительность тактического переопределения команды рога (600 тиков = 30 сек). |
| `betterdogs:bd_allow_unrestricted_dog_riding` | Boolean | `false` | Если true, разрешает собакам кататься на любых сущностях. |
| `betterdogs:bd_gift_feed_threshold` | Integer | `10` | Количество взаимодействий для получения утренних подарков (10). |
| `betterdogs:bd_pack_flanking_tactics` | Boolean | `true` | Если true, волки окружают цели с флангов вместо лобовой атаки. |
| `betterdogs:bd_flanking_raycast_check` | Boolean | `true` | Если true, проверяет трассировку лучей для подтверждения чистоты пути обхода. |
| `betterdogs:bd_nemesis_system` | Boolean | `true` | Если true, стая держит обиду на мобов, убивших сородича. |
| `betterdogs:bd_nemesis_duration_days` | Integer | `3` | Количество игровых дней обиды стаи на тип моба (3 дня). |
| `betterdogs:bd_debugging` | Boolean | `false` | Включает подробные журналы ИИ и разблокирует подкоманды `/betterdogs debug`. |

---

*Вернуться на [[Главная|ru_ru-Home]] | Смотреть [[Справочник команд Brigadier|ru_ru-Commands]]*
