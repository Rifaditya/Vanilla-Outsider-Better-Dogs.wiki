# Справочник команд Brigadier

*[[Главная|ru_ru-Home]] / Команды*

---

## 💻 Синтаксис и команды Brigadier

Администраторы сервера (Уровень прав 2 / `LEVEL_GAMEMASTERS`) могут управлять правилами и тестировать сценарии через нативные команды:

### 1. Управление GameRules (`/gamerule`)
Параметры сервера можно динамически обновлять в любое время с помощью стандартной команды `/gamerule`:

```
/gamerule betterdogs:bd_friendly_fire_protection false
/gamerule betterdogs:bd_wolf_min_scale_percent 80
/gamerule betterdogs:bd_debugging true
```

### 2. Встроенное дерево отладочных команд Brigadier (`/betterdogs`)

Дерево команд `/betterdogs` предоставляет расширенные инструменты отладки поведения ИИ. Подкоманды открываются правилом `/gamerule betterdogs:bd_debugging true`:

```
/betterdogs debug personality <targets> <type>
/betterdogs debug action <targets> <actionType> [secondaryTarget]
/betterdogs debug territory
```

* **`/betterdogs debug personality <targets> <normal|aggressive|pacifist>`**: Динамически принудительно задает черту личности выбранным волкам.
* **`/betterdogs debug action <targets> <actionType> [secondaryTarget]`**: Заставляет волков немедленно выполнить социальное действие (например, `howl`, `zoomies`, `beg`, `fetch`).
* **`/betterdogs debug territory`**: Создает сценарий территориального спора диких стай вокруг игрока для проверки логики войны, объединения и отступления.

---

*Вернуться на [[Главная|ru_ru-Home]] | Смотреть [[Справочник игровых правил GameRules|ru_ru-GameRules]]*
