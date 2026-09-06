# Adoptionssystem

*[[Startseite|de_de-Home]] / Adoptionssystem*

---

## 📄 Übersicht des Adoptionssystems

| Parameter | Spezifikation |
| :--- | :--- |
| **Aktivierungsgegenstand** | Papier (`minecraft:paper`) |
| **Aktivierungsgeste** | Schleichen (Shift) + Rechtsklick mit Papier auf gezähmten Hund |
| **Übernahmegeste** | Rechtsklick mit leerer Hand auf bereiten Hund |
| **Zugehöriger Fortschritt** | **Ein neues Zuhause (Looking for a Home)** |
| **Abbruch-Trigger** | Erneutes Shift+Rechtsklick mit Papier ODER erlittener Schaden |
| **Persönlichkeitszuweisung** | Weist automatisch zufällige Persönlichkeit zu, falls fehlend |

---

## 🔄 1. Lebenszyklus der Adoption

```
       [Besitzer mit Papier] ──► Schleichen + Rechtsklick
                                        │
                                        ▼
                           [Status: Bereit zur Adoption]
                                        │
         ┌──────────────────────────────┼──────────────────────────────┐
         ▼                              ▼                              ▼
 [Anderer Spieler: Rechtsklick]   [Besitzer: Shift+Klick]     [Hund nimmt Schaden]
         │                              │                              │
         ▼                              ▼                              ▼
 [Besitzer übertragen]       [Adoption abgebrochen]           [Adoption abgebrochen]
 "Du hast [Name] adoptiert!"    "Adoption abgebrochen für..."    "Adoption wegen Schaden abgebrochen..."
```

---

## 📜 2. Chat-Benachrichtigungen & Sicherheit

* **Aktivierung**: Gibt im Chat bekannt, dass der Hund zur Adoption bereitsteht, untermalt von rosa Herzpartikeln.
* **Besitzübertrag**: Aktualisiert die Besitzer-UUID auf den neuen Spieler und setzt alte Wachzustände zurück.
* **Schadensschutz**: Erleidet der Hund Schaden, bricht der Adoptionsstatus sofort ab, um Missbrauch zu verhindern.

---

## 🛡️ 3. Persönlichkeitsabsicherung (v4.24.4+ / v5.0.19+)

Bei der Adoption von Vanilla-Hunden aus älteren Welten:
* **Automatische Zuweisung**: Fehlt der NBT-Tag, erhält der Hund eine zufällige Persönlichkeit (`WolfPersonality.random`).
* **Null-Sicherheit**: `WolfStatManager` greift bei Bedarf sicher auf `WolfPersonality.NORMAL` zurück und verhindert Abstürze.

---

*Zurück zu [[Startseite|de_de-Home]] | Siehe [[Ziegenhörner & taktische Rudelbefehle|de_de-Goat-Horns-and-Tactical-Commands]]*
