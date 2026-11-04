# HUD- & Diagnose-Leitfaden

*[[Startseite|de_de-Home]] / HUD & Diagnose*

---

## 🔍 Jade (WTHIT) HUD-Overlay-Integration

**Vanilla Outsider: Better Dogs** enthält ein natives Plugin für **Jade (WTHIT)** (`BetterDogsJadePlugin`), das beim Ansehen von Wölfen Live-Diagnosen anzeigt:

```
┌──────────────────────────────────────────────┐
│  Wolf [Aggressiv]                           │
│  Gesundheit: ❤❤❤❤❤❤❤❤❤❤ (20/20)               │
│  Lieblingsleckerli: Gebratenes Schweinefleisch             │
│  Status: Auf Wache (Posten: 12, 64, -145)      │
└──────────────────────────────────────────────┘
```

### HUD-Komponente

| HUD-Komponente | Lokalisierungsschlüssel | Beschreibung |
| :--- | :--- | :--- |
| **Persönlichkeitsplakette** | `config.jade.plugin_vanilla-outsider-better-dogs.wolf_info` | Zeigt das aktive Merkmal (Normal, Aggressiv, Pazifist) an. |
| **Inzucht-Warnung** | `betterdogs.jade.inbred` | Zeigt eine Warnung an, wenn der Wolf unter Inzuchtstrafen leidet. |
| **Lieblingsleckerli** | `betterdogs.jade.treat` | Zeigt das entdeckte Lieblingsleckerli des Wolfes an. |
| **Dynamische Gesundheitsleiste** | `config.jade.plugin_vanilla-outsider-better-dogs.wolf_health` | Zeigt genaue Lebensleisten unter Einbezug von Persönlichkeitsboni an. |

---

## ✨ Visuelle Partikel & Alarmdichten

### 1. Wachalarm-Partikel (`guardParticleDensity`)
Wachende Wölfe stoßen subtile Alarmpartikel aus:
* **Modi**: `off`, `low`, `medium` (Standard), `high`.
* **Konfiguration**: In der GUI oder `config/betterdogs.json` einstellbar.

### 2. Kümmerling-Partikel (`bd_show_runt_particles`)
* **Verhalten**: Bei Aktivierung (`/gamerule betterdogs:bd_show_runt_particles true`) stoßen Kümmerlinge Fleischpartikel aus.

---

## 🛠️ Debug-Stock & Diagnoseverwaltung

Bei aktiviertem Debugging (`/gamerule betterdogs:bd_debugging true`) erhalten Administratoren Zugriff auf Diagnosekürzel:

### Debug-Stock-Kürzel
* **Persönlichkeitswechsel**: Rechtsklick mit einem Debug-Stock wechselt die Persönlichkeit (`NORMAL` -> `AGGRESSIVE` -> `PACIFIST`).
* **Größenanpassung**: Shift + Rechtsklick mit einem Debug-Stock wechselt die Skalierung des Wolfs.
---

## 📋 Konsolendiagnose & NeoForge-Hinweise

* Eine ausführliche Erklärung zum harmlosen NeoForge-Startlog-Hinweis finden Sie unter [[Versionskompatibilität|de_de-Version-Compatibility]].

---
*Zurück zu [[Startseite|de_de-Home]]*
