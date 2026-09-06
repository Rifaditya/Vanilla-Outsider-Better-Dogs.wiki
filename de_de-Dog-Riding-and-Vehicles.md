# Hundereiten & Fahrzeugtransport

*[[Startseite|de_de-Home]] / Hundereiten & Fahrzeuge*

---

## 🚣 Übersicht des Fahrzeugeinstiegs

| Parameter | Spezifikation |
| :--- | :--- |
| **Befehlswerkzeuge** | Stock (`minecraft:stick`), Lohenrute (`minecraft:blaze_rod`), Windrute (`minecraft:breeze_rod`) |
| **Auswahl-Geste** | Schleichen (Shift) + Rechtsklick mit Werkzeug auf Hund |
| **Einsteige-Geste** | Schleichen (Shift) + Rechtsklick auf Zielfahrzeug (Boot, Lore, Pferd) oder Sitzblock (Treppen) |
| **Aussteige-Geste** | Schleichen (Shift) + Rechtsklick auf sitzenden Hund |
| **Reservierter Knochen** | Knochen (`minecraft:bone`) — *Ausschließlich für Wachmodus reserviert (`bd_guard_mode`)* |
| **Uneingeschränktes Reiten** | `betterdogs:bd_allow_unrestricted_dog_riding` (Standard: `false`) |

---

## 🚗 1. Transport-Einsteigesystem

Hunden das Ein- oder Aussteigen zu befehlen, erfolgt in zwei Schritten:

1. **Auswahl**: Schleichen + Rechtsklick mit Befehlswerkzeug auf den Hund (`"Selected [Name]"`).
2. **Einsteigen**: Mit dem Werkzeug in der Hand Schleichen + Rechtsklick auf das Fahrzeug innerhalb von 12 Blöcken (`"[Name] commanded to board [Fahrzeug]"`).
3. **Aussteigen**: Schleichen + Rechtsklick auf den sitzenden Hund mit Werkzeug (`"[Name] dismounted"`).
4. **Sitzplatzprüfung**: Ist kein Platz frei, erscheint die Meldung `"That seat is already occupied."`.

> [!IMPORTANT]
> **Knochen-Reservierungsschutz**: Der Knochen (`minecraft:bone`) schaltet strikt den **Wachmodus** (`bd_guard_mode`) um und ist vom Fahrzeugsystem ausgeschlossen, um Konflikte zu vermeiden.

---

## ⚡ 2. Litematica-Kompatibilitätshinweis

* Litematica verwendet standardmäßig den Stock (`minecraft:stick`) als Auswahlwerkzeug und fängt Rechtsklicks ab.
* **Lösung**: Verwenden Sie eine **Lohenrute (Blaze Rod)** oder **Windrute (Breeze Rod)** als Befehlswerkzeug, um Litematica problemlos zu umgehen!

---

## ⚙️ 3. Uneingeschränkte Reit-GameRule (`bd_allow_unrestricted_dog_riding`)

Standardmäßig besteigen Hunde Boote, Loren, Pferde und Treppen. Das Aktivieren von `/gamerule betterdogs:bd_allow_unrestricted_dog_riding true` erlaubt das Aufsitzen auf beliebigen Entitäten!

---

*Zurück zu [[Startseite|de_de-Home]] | Siehe [[Adoptionssystem|de_de-Adoption-System]]*
