# Wachmodus & Wächter-Patrouillen

*[[Startseite|de_de-Home]] / Wachmodus & Wächter*

---

## 🛡️ Übersicht des Wachsystems

| Merkmal | Spezifikation |
| :--- | :--- |
| **Aktivierungstrigger** | Schleichen (Shift) + Rechtsklick mit einem **Knochen** (`minecraft:bone`) auf gezähmten Wolf |
| **Erforderlicher Zustand** | Gezähmter Wolf im Besitz des Spielers |
| **Aggressiver Patrouillenradius** | **12 Blöcke** (`bd_guard_patrol_range_aggressive`) |
| **Normaler Patrouillenradius** | **0 Blöcke** (Fester Wachposten) (`bd_guard_patrol_range_normal`) |
| **Pazifistischer Patrouillenradius** | **3 Blöcke** (`bd_guard_patrol_range_pacifist`) |
| **Pazifistischer Spezial-Buff** | Regeneration I & Resistenz I Aura auf Besitzer innerhalb von 3 Blöcken (`bd_pacifist_guard_buffs`) |
| **Partikel-Indikatoren** | Wachalarm-Partikel (`off`, `low`, `medium`, `high`) |
| **Zugehörige Fortschritte** | **Auf der Hut! (On Guard!)** & **Ein Rudel von Wächtern (A Pack of Guardians)** |

---

## 📐 1. Patrouillenradien & Wächter-KI

Bei Aktivierung des Wachmodus wird die aktuelle Position des Wolfes als **Wachankerposten** `(guard_x, guard_y, guard_z)` gespeichert. Die KI wechselt vom Folgen zum Wachen:

```
        Aggressive Patrouille (12 Blöcke)
      ┌─────────────────────────────────────┐
      │   . . . . . . . . . . . . . . . .   │
      │   . . . . . . . . . . . . . . . .   │
      │   . . . . . ┌─────────┐ . . . . .   │
      │   . . . . . │ Pazifist (3 Bl)│ . . . . .   │
      │   . . . . . │  [POSTEN]│ . . . . .   │
      │   . . . . . └─────────┘ . . . . .   │
      │   . . . . . . . . . . . . . . . .   │
      └─────────────────────────────────────┘
```

### Patrouillenmechanik nach Persönlichkeit
1. **Aggressiver Wächter**: Patrouilliert in einem 12-Blöcke-Radius. Greift feindliche Monster sofort an. Das Besiegen eines Monsters schaltet **Auf Streife (On Patrol)** frei.
2. **Normaler Wächter**: Bleibt fest auf seinem Posten (0 Blöcke Radius). Verteidigt den Posten gegen herannahende Gefahren.
3. **Pazifistischer Wächter**: Wandert im 3-Blöcke-Radius. Verleiht dem Besitzer im 3-Block-Umfeld jede Sekunde **Regeneration I** und **Resistenz I**.

---

## 🔀 2. Statusbefehle & Aktivierung

* **Manuelle Aktivierung**: Schleichen + Rechtsklick mit einem Knochen.
* **Ziegenhorn-Aktivierung**: Das Blasen eines **Nachdenken-Horns (Ponder Horn)** im 64-Blöcke-Radius befiehlt allen folgenden Wölfen, an Ort und Stelle den Wachmodus einzunehmen.
* **Deaktivierung**: Erneutes Schleichen + Rechtsklick mit einem Knochen beendet den Wachmodus und lässt den Wolf wieder folgen.

---

*Zurück zu [[Startseite|de_de-Home]] | Siehe [[Wolf-Persönlichkeiten & Kampf-KI|de_de-Wolf-Personalities]]*
