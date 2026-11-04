# Versionskompatibilität & Lebenszyklus-Richtlinie

*[[Startseite|de_de-Home]] / Versionskompatibilität*

---

## 🗺️ Minecraft Versionskompatibilitäts-Matrix

**Vanilla Outsider: Better Dogs** folgt dem Architekturgesetz **1 Jar 1 Version (Ein JAR pro Version)**. Für jede Minecraft-Release-Version werden dedizierte Binärdateien kompiliert und getaggt:

| Minecraft-Version | Mod-Release-Tag | Java-Version | Loom & Build-Tools | Support-Status | Ziel-Leitfaden |
| :--- | :--- | :---: | :--- | :---: | :--- |
| **MC 1.20.1** | `1.0.70+1.20.1` | Java 17 | Loom 1.10.2 / Mojang Mappings | 🟢 Aktiver Release | [[MC 1.20.1 Leitfaden|Minecraft-1.20.1-Guide]] |
| **MC 1.21.1** | `1.0.70+1.21.1` | Java 21 | Loom 1.10.2 / Mojang Mappings | 🟢 Aktiver Release | [[MC 1.21.1 Leitfaden|Minecraft-1.21.1-Guide]] |
| **MC 1.21.11** | `1.0.73+1.21.11` | Java 21 | Loom-Remap 1.15-SNAPSHOT | 🟢 Aktiver Release | [[MC 1.21.11 Leitfaden|Minecraft-1.21.11-Guide]] |
| **MC 26.1.2** | `4.24.1+26.1.2` | Java 25 | Loom 1.15+ / Gradle 9.3+ | 🟢 Aktiver Release | [[MC 26.1.2 Leitfaden|Minecraft-26.1.2-Guide]] |
| **MC 26.2** | `4.24.8+26.2` | Java 25 | Loom 1.15+ / Gradle 9.3+ | 🟢 Primäres Ziel | [[MC 26.2 Leitfaden|Minecraft-26.2-Guide]] |
| **MC 26.3** | `4.24.8+26.3` | Java 25 | Loom 1.15+ / Gradle 9.3+ | 🟢 Snapshot-Build | [[MC 26.3 Leitfaden|Minecraft-26.3-Guide]] |

---

## 📜 Versionshistorie & Migration auf 26.x

### Ursprünge (MC 1.21.11)
**Better Dogs** entstand ursprünglich in der Minecraft 1.21.x-Ära. Erste Builds legten das Kernkonzept fest: Vanilla-Wölfen einzigartige Persönlichkeiten (Aggressiv, Pazifistisch, Normal) und Größenskalierung zu verleihen, ohne fremde Gegenstände oder Entitäten einzuführen.

### Die 26.x Modernisierungs-Ära
1. **Zero-Dependency Guard**: `ModVersionGuard` wurde über DasikLibrary integriert, um Server vor Classloader-Abstürzen zu schützen.
2. **Moderne Identifier-Syntax**: Alle Bezeichner wurden auf `Identifier.fromNamespaceAndPath("vanilla-outsider-better-dogs", path)` umgestellt.
3. **Offene Abhängigkeitsgrenzen**: `fabric.mod.json` nutzt offene Untergrenzen (`"minecraft": ">=26.2-"`), um starre Launcher-Sperren zu verhindern.

---

## ⏳ Support- und Deprecation-Richtlinie

1. **Primäres Ziel (MC 26.2)**: Erhält alle neuen Spielfunktionen, KI-Optimierungen und sofortige Fehlerbehebungen.
2. **Snapshot-Tracking (MC 26.3)**: Verfolgt Mojang-API-Änderungen für sofortige Einsatzbereitschaft am Veröffentlichungstag.
3. **Wartungs-Builds (MC 26.1.2)**: Erhält kritische Fehlerbehebungen, die von der Hauptlinie rückportiert werden.

## 🌍 Kompatibilität mit bestehenden Welten & Nachrüstung

**Vanilla Outsider: Better Dogs** ist zu 100% abwärtskompatibel und kann jederzeit **völlig sicher** zu bestehenden Spielständen hinzugefügt oder entfernt werden.

### Was passiert beim Hinzufügen mitten im Spiel?
* **Kein Datenverlust**: Bestehende Wölfe bleiben ihren Besitzern treu. Namen, Gesundheit, Halsbänder und Ausrüstung bleiben vollständig erhalten.
* **Automatische Initialisierung**: Die Fabric Data Attachment API initialisiert Datenstrukturen nahtlos ohne Entity-Resets.
* **Standard-Persönlichkeit**: Bestehende Wölfe erhalten die Persönlichkeit `NORMAL` und Standardgröße.
* **Sofortige Funktionsfreischaltung**:
  * **Wachmodus**: Schleichen + Rechtsklick mit Knochen setzt Wachposten.
  * **Lieblingsleckerlis**: Füttern heilt vollständig und gewährt Boni.
  * **Ziegenhornbefehle**: Reagieren auf taktische Signale.
  * **Adoptionssystem**: Schleichen + Rechtsklick mit Papier ermöglicht Weitergabe an andere Spieler.
  * **Absitzen**: Schleichen + Rechtsklick mit Stock oder Rute lässt Hunde aus Booten/Loren aussteigen.
  * **Zucht**: Nachkommen nutzen die vollständige Genetik und Wurfgrößen (1-4 Welpen).

### Was passiert beim Entfernen mitten im Spiel (Deinstallation)?
* **100% sichere Deinstallation**: Das Entfernen der Mod beschädigt **niemals** Spielstände und verursacht keine Registry-Abstürze.
* **Keine Registry-Verschmutzung**: Verwendet ausschließlich die Vanilla-`Wolf`-Entität und Standard-Gegenstände (Knochen, Papier, Ziegenhörner, Stöcke).
* **Nahtlose Rückkehr zur Vanilla-KI**: Wölfe kehren nahtlos zum Standardverhalten zurück, behalten aber Besitzer, Namen und Halsbänder.
---

## ❓ Häufig gestellte Fragen: NeoForge-Konsolenwarnung

### Hinweis: "Identified an attempt to add synced data to a foreign entity"

#### 1. Wie lautet der Eintrag in der Konsole?
Beim Starten von Better Dogs unter NeoForge (MC 1.20.1, 1.21.1 und 1.21.11) meldet der Log:
```text
[modloading-sync-worker/WARN]: Identified an attempt to add synced data to a foreign entity: this is highly discouraged.
Entity class: net.minecraft.world.entity.animal.wolf.Wolf
Mixins into entity class: net.vanillaoutsider.betterdogs.mixin.WolfMixin
Modders should use syncable data attachments instead, as they do not suffer from potential ID mismatches.
```

#### 2. Ist das ein Fehler oder Absturz?
**Nein. Dieser Hinweis ist zu 100% harmlos.**
* Es handelt sich um eine **`WARN`**-Meldung, die **nur ein einziges Mal** beim Spielstart ausgegeben wird.
* Sie verursacht **weder** Abstürze, Lags, Multiplayer-Desynchronisationen noch Datenverluste in Welten.

#### 3. Warum erscheint diese Meldung?
Better Dogs synchronisiert zwei visuelle Zustände der Wölfe:
1. `isSubdued` — Die verspielte Unterwerfungshaltung, wenn ein erwachsener Hund spielerisch gegen einen Welpen verliert.
2. `isSpectatorWagging` — Das Schwanzwedeln bei der Erkennung unsichtbarer Spieler im Zuschauermodus.

Better Dogs nutzt hierfür das offizielle Vanilla-System **`SynchedEntityData`** – exakt dasselbe System, das auch Vanilla-Minecraft für Halsbandfarben, Sitzposition und Gesundheit verwendet. NeoForge empfiehlt für Vanilla-Entities eigene Data Attachments und druckt daher diesen Hinweis.

#### 4. Warum nutzt Better Dogs das Vanilla-SynchedEntityData?
* **Universelle Multi-Loader-Kompatibilität**: Basiert auf einem einheitlichen `:common`-Modul für Fabric und NeoForge. Fabric besitzt kein NeoForge Data Attachments-System.
* **Keine schweren Fremdbibliotheken**: Benötigt keine großen Adapter-Bibliotheken (wie Architectury API).
* **Identisches & stabiles Verhalten**: Läuft auf beiden Mod-Loadern absolut identisch mit fehlertoleranten try-catch-Schutzmechanismen.

---
*Zurück zu [[Startseite|de_de-Home]]*
