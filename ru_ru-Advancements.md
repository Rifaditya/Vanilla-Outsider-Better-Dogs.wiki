# Руководство по достижениям

*[[Главная|ru_ru-Home]] / Достижения*

---

## 🏆 Дерево достижений вкладки «Сельское хозяйство»

**Vanilla Outsider: Better Dogs** добавляет 13 достижений во вкладку «Сельское хозяйство» (Husbandry):

```
[Корень «Сельское хозяйство»]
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

## 📜 Полная таблица достижений

| Название | Рамка | Иконка | Требования и критерии | Родительское достижение |
| :--- | :---: | :---: | :--- | :--- |
| **На страже! (On Guard!)** | Обычное (Task) | `minecraft:bone` | Впервые переведите прирученного волка в режим охраны костью в приседе. | Корень |
| **Стая защитников (A Pack of Guardians)** | Цель (Goal) | `minecraft:iron_sword` | Переведите в режим охраны хотя бы по одному волку **каждой личности**. | На страже! |
| **В дозоре (On Patrol)** | Цель (Goal) | `minecraft:shield` | Победите монстра охраняющим Агрессивным волком в радиусе 12 блоков. | На страже! |
| **Стая личностей (A Pack of Personalities)** | Цель (Goal) | `minecraft:wolf_spawn_egg` | Приручите хотя бы по одному волку **каждого типа личности**. | Корень |
| **Дело семейное (Keep it in the family)** | Обычное (Task) | `minecraft:rotten_flesh` | Скрестите двух близкородственных волков и получите карлика от инбридинга. | Корень |
| **Свежая кровь (Fresh Blood)** | Цель (Goal) | `minecraft:bone` | Скрестите карлика с неродственным волком для оздоровления линии. | Дело семейное |
| **С чистого листа (A Fresh Start)** | Испытание (Challenge) | `minecraft:golden_apple` | Вылечите карлика золотым яблоком (`betterdogs:cure_inbred`). Награда: 100 XP. | Дело семейное |
| **Двойная радость (Double Trouble)** | Обычное (Task) | `minecraft:wolf_spawn_egg` | Получите помёт из **2 щенков** за одно разведение. | Корень |
| **Тройной сюрприз (Triple Threat)** | Цель (Goal) | `minecraft:wolf_spawn_egg` | Получите помёт из **3 щенков** за одно разведение. | Двойная радость |
| **Щенячий дождь (Puppy Rain)** | Испытание (Challenge) | `minecraft:wolf_spawn_egg` | Получите максимальный помёт из **4 щенков** (`betterdogs:wolf_litter`). Награда: 100 XP. | Тройной сюрприз |
| **Легендарный заводчик (Litter Legend)** | Испытание (Challenge) | `minecraft:experience_bottle` | Получите пометы из 2, 3 и 4 щенков хотя бы раз. Награда: 250 XP. | Двойная радость |
| **В поисках дома (Looking for a Home)** | Обычное (Task) | `minecraft:paper` | Выставьте собаку на усыновление с помощью бумаги в приседе. | Корень |
| **Самообслуживание (Self-Service)** | Обычное (Task) | `minecraft:cooked_beef` | Позвольте раненой собаке исцелиться, съев мясо с земли. | Корень |

---

## 🛠️ Технические критерии триггеров

Разработчики датапаков могут использовать эти триггеры:

* `betterdogs:tame_wolf_personality` — Срабатывает при приручении волка.
* `betterdogs:guard_wolf_personality` — Срабатывает при входе в режим охраны.
* `betterdogs:inbred_wolf` — Срабатывает при рождении карлика от инбридинга.
* `betterdogs:outcross_runt` — Срабатывает при ауткроссинге карлика.
* `betterdogs:cure_inbred` — Срабатывает при исцелении золотым яблоком.
* `betterdogs:wolf_litter` — Срабатывает при рождении помета щенков.
* `betterdogs:put_up_for_adoption` — Срабатывает при выставлении на усыновление.
* `betterdogs:on_patrol` — Срабатывает при убийстве монстра в дозоре.
* `betterdogs:self_service` — Срабатывает при поедании мяса с земли.

---

*Вернуться на [[Главная|ru_ru-Home]]*
