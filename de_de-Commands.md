# Brigadier-Befehlssuite-Referenz

*[[Startseite|de_de-Home]] / Befehle*

---

## 💻 Brigadier-Befehlssuite & Syntax

Server-Administratoren (Rechte-Stufe 2 / `LEVEL_GAMEMASTERS`) können Serverregeln dynamisch verwalten und Debug-Szenarien ausführen:

### 1. Dynamische GameRule-Verwaltung (`/gamerule`)
Serveroptionen können jederzeit dynamisch über Minecrafts nativen `/gamerule`-Befehl aktualisiert werden:

```
/gamerule betterdogs:bd_friendly_fire_protection false
/gamerule betterdogs:bd_wolf_min_scale_percent 80
/gamerule betterdogs:bd_debugging true
```

### 2. Integrierter Brigadier-Debug-Befehlsbaum (`/betterdogs`)

Der `/betterdogs`-Befehlsbaum bietet erweiterte Debug-Werkzeuge zum Testen von KI-Verhalten. Unterbefehle erfordern `/gamerule betterdogs:bd_debugging true`:

```
/betterdogs debug personality <targets> <type>
/betterdogs debug action <targets> <actionType> [secondaryTarget]
/betterdogs debug territory
```

* **`/betterdogs debug personality <targets> <normal|aggressive|pacifist>`**: Erzwingt dynamisch die Persönlichkeitseigenschaft ausgewählter Wölfe.
* **`/betterdogs debug action <targets> <actionType> [secondaryTarget]`**: Zwingt Wölfe, sofort soziale Aktionen auszuführen (`howl`, `zoomies`, `beg`, `fetch`).
* **`/betterdogs debug territory`**: Erzeugt ein vorkonfiguriertes territoriales Rudel-Disput-Szenario um den Spieler.

---

*Zurück zu [[Startseite|de_de-Home]] | Siehe [[Namespaced GameRules-Referenz|de_de-GameRules]]*
