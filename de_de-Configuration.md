# Konfiguration & GUI-Integrationsleitfaden

*[[Startseite|de_de-Home]] / Konfiguration & GUI*

---

## ⚙️ Konfigurationsarchitektur & Serverautorität

**Vanilla Outsider: Better Dogs** nutzt ein zweistufiges Konfigurationsmodell mit vollständiger Serverautorität:

```
┌─────────────────────────────────────────────────────────┐
│                      Globale Konfigurationsdatei        │
│                      (config/betterdogs.json)           │
│      Definiert Standardwerte NUR für NEUE Welten    │
└────────────────────────────┬────────────────────────────┘
                             │ (Initialisierung bei Welterstellung)
                             ▼
┌─────────────────────────────────────────────────────────┐
│                        Aktive Welt-GameRules            │
│                          (betterdogs:bd_*)              │
│    Dynamische Serverautorität für bestehende Welten │
└─────────────────────────────────────────────────────────┘
```

> [!WARNING]
> **Warnung zur globalen Konfigurationsdatei**: Änderungen in `config/betterdogs.json` oder über das Hauptmenü **gelten nur für neu erstellte Welten**. In bestehenden Welten passen Sie Regeln über `/gamerule betterdogs:<regel> <wert>` an.

---

## 🎨 Client-GUI-Integration (ModMenu & YACL v3)

**Better Dogs** bietet optionale grafische Konfigurationsmenüs über **ModMenu** und **YetAnotherConfigLib v3 (YACL)**:

### 1. ModMenu-Integration
Wählen Sie in der ModMenu-Liste **Vanilla Outsider: Better Dogs** und klicken Sie auf **Konfigurieren**.

### 2. Kategorienübersicht in YACL
Das Menü ist in übersichtliche Kategorien unterteilt:

* **Allgemeine Optionen**: Geschwindigkeits-Buffs, Gewitter-Angst, Klippenschutz und Creeper-Vermeidung.
* **Wolf-Persönlichkeiten**: Gesundheit, Sprint-Geschwindigkeit, Schaden und Folgedistanzen für alle Persönlichkeiten.
* **Genetik & Zucht**: Vererbungschancen, Mutationsraten und Inzuchtheilung.
* **Wilde Territorien**: Rudelgrößen, Konfliktmatrizen und Suchradien.
* **Geschenke & Belohnungen**: Interaktionsschwellen und Abklingzeiten für Morgengeschenke.
* **Grafik & Leistung**: Partikeldichte für Wachhunde und Kümmerling-Partikel.

---

## 🛡️ Serversicherheit & Classloader-Schutz

Alle GUI-Klassen sind hinter Client-Entrypoints isoliert. Auf Dedicated Servern läuft Better Dogs ohne ModMenu oder YACL **vollkommen crashfrei**.

---

*Zurück zu [[Startseite|de_de-Home]]*
