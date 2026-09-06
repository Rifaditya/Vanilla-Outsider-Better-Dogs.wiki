# Fortschritte- & Erfolge-Leitfaden

*[[Startseite|de_de-Home]] / Fortschritte*

---

## 🏆 Landwirtschafts-Fortschrittsbaum

**Vanilla Outsider: Better Dogs** fügt 13 benutzerdefinierte Fortschritte unter der Registerkarte Landwirtschaft (Husbandry) hinzu:

```
[Landwirtschaft-Wurzel]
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

## 📜 Vollständige Fortschritts-Referenztabelle

| Titel | Rahmen | Symbol | Anforderungen & Auslöser | Übergeordneter Fortschritt |
| :--- | :---: | :---: | :--- | :--- |
| **Auf der Hut! (On Guard!)** | Aufgabe (Task) | `minecraft:bone` | Versetze einen Wolf erstmals per Knochen im Schleichen in den Wachmodus. | Wurzel |
| **Ein Rudel von Wächtern (A Pack of Guardians)** | Ziel (Goal) | `minecraft:iron_sword` | Versetze Wölfe **jeder Persönlichkeit** in den Wachmodus. | Auf der Hut! |
| **Auf Streife (On Patrol)** | Ziel (Goal) | `minecraft:shield` | Lass deinen aggressiven Wachhund ein Monster im Wachradius besiegen. | Auf der Hut! |
| **Ein Rudel voller Charaktere (A Pack of Personalities)** | Ziel (Goal) | `minecraft:wolf_spawn_egg` | Zähme mindestens einen Wolf **jeder Persönlichkeit**. | Wurzel |
| **Bleibt in der Familie (Keep it in the family)** | Aufgabe (Task) | `minecraft:rotten_flesh` | Paare verwandte Wölfe und züchte einen Inzucht-Kümmerling. | Wurzel |
| **Frisches Blut (Fresh Blood)** | Ziel (Goal) | `minecraft:bone` | Paare einen Kümmerling mit einem unverwandten Wolf zur Blutauffrischung. | Bleibt in der Familie |
| **Ein Neuanfang (A Fresh Start)** | Herausforderung (Challenge) | `minecraft:golden_apple` | Heile einen Inzucht-Kümmerling mit einem Goldenen Apfel. Belohnung: 100 XP. | Bleibt in der Familie |
| **Doppelter Ärger (Double Trouble)** | Aufgabe (Task) | `minecraft:wolf_spawn_egg` | Züchte zwei Wölfe und erhalte einen Wurf von **2 Welpen**. | Wurzel |
| **Dreifache Bedrohung (Triple Threat)** | Ziel (Goal) | `minecraft:wolf_spawn_egg` | Züchte zwei Wölfe und erhalte einen Wurf von **3 Welpen**. | Doppelter Ärger |
| **Welpenregen (Puppy Rain)** | Herausforderung (Challenge) | `minecraft:wolf_spawn_egg` | Erziele den maximalen Wurf von **4 Welpen**. Belohnung: 100 XP. | Dreifache Bedrohung |
| **Wurf-Legende (Litter Legend)** | Herausforderung (Challenge) | `minecraft:experience_bottle` | Erlebe alle Wurfgrößen (2, 3 und 4 Welpen mindestens einmal). Belohnung: 250 XP. | Doppelter Ärger |
| **Ein neues Zuhause (Looking for a Home)** | Aufgabe (Task) | `minecraft:paper` | Gib einen Hund mit Papier im Schleichen zur Adoption frei. | Wurzel |
| **Selbstbedienung (Self-Service)** | Aufgabe (Task) | `minecraft:cooked_beef` | Lass einen verletzten Hund Fleisch vom Boden fressen, um sich zu heilen. | Wurzel |

---

## 🛠️ Technische Kriterien

Datapack-Ersteller können diese Kriterien nutzen:

* `betterdogs:tame_wolf_personality` — Löst beim Zähmen eines Wolfs aus.
* `betterdogs:guard_wolf_personality` — Löst beim Aktivieren des Wachmodus aus.
* `betterdogs:inbred_wolf` — Löst bei Geburt eines Inzucht-Kümmerlings aus.
* `betterdogs:outcross_runt` — Löst bei Auswilderung des Kümmerlings aus.
* `betterdogs:cure_inbred` — Löst beim Heilen mit Goldenem Apfel aus.
* `betterdogs:wolf_litter` — Löst bei Welpengeburt mit Wurfanzahl-Parameter aus.
* `betterdogs:put_up_for_adoption` — Löst bei Freigabe zur Adoption aus.
* `betterdogs:on_patrol` — Löst bei Monster-Abschuss auf Patrouille aus.
* `betterdogs:self_service` — Löst bei Heilung durch Bodenfutter aus.

---

*Zurück zu [[Startseite|de_de-Home]]*
