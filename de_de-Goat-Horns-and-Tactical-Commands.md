# Ziegenhörner & taktische Rudelbefehle

*[[Startseite|de_de-Home]] / Ziegenhörner & Taktik*

---

## 📯 Übersicht des Ziegenhorn-Befehlssystems

| Parameter | Spezifikation |
| :--- | :--- |
| **Verwendeter Gegenstand** | Vanilla-Ziegenhorn (`minecraft:goat_horn`) |
| **Effektive Reichweite** | **64 Blöcke** (`bd_horn_command_range`) |
| **Pfadfindungs-Timeout** | **400 Ticks** (20 Sekunden) (`bd_horn_pathing_timeout`) |
| **Dauer der Verhaltensänderung** | **600 Ticks** (30 Sekunden) (`bd_horn_override_duration`) |
| **Betroffene Entitäten** | Gezähmte Wölfe des Spielers in Reichweite |

---

## 🎵 1. Hornarten & taktische Befehle

Das Blasen eines Ziegenhorns erteilt taktische Befehle an alle eigenen Wölfe im 64-Blöcke-Radius:

| Ziegenhorn-Typ | Taktischer Befehl | Verhaltenseffekt |
| :--- | :--- | :--- |
| **Nachdenken-Horn (Ponder)** | **Wachposten einrichten** | Befiehlt allen folgenden Wölfen, an Ort und Stelle den Wachmodus einzunehmen. |
| **Singen-Horn (Sing)** | **Taktische Zurückhaltung** | Weist aggressive Wölfe an, für 30 Sekunden (`bd_horn_override_duration`) defensive Pazifistenregeln zu befolgen. |
| **Rufen-Horn (Seek / Call)** | **Rudel zurückrufen** | Ruft Wölfe sofort zum Spieler zurück und bricht laufende Angriffe ab. |

---

## ⏱️ 2. Pfadfindungs- & Override-Timeouts

* **Pfadfindungs-Timeout**: Wölfe laufen bis zu **400 Ticks (20s)** (`bd_horn_pathing_timeout`) zum Hornruf und brechen bei Hindernissen wie Lava sicher ab.
* **Override-Dauer**: Der defensive Modus bleibt **600 Ticks (30s)** (`bd_horn_override_duration`) aktiv, bevor die Wölfe zur normalen KI zurückkehren.

---

*Zurück zu [[Startseite|de_de-Home]] | Siehe [[Wachmodus & Wächter-Patrouillen|de_de-Guard-Mode-and-Sentinels]]*
