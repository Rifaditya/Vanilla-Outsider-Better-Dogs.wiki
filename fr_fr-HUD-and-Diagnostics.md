# Guide du HUD et des diagnostics

*[[Accueil|fr_fr-Home]] / HUD et Diagnostics*

---

## 🔍 Intégration de l'overlay HUD Jade (WTHIT)

**Vanilla Outsider: Better Dogs** inclut un plugin natif pour **Jade (WTHIT)** (`BetterDogsJadePlugin`) affichant des diagnostics complets :

```
┌──────────────────────────────────────────────┐
│  Loup [Agressif]                           │
│  Santé : ❤❤❤❤❤❤❤❤❤❤ (20/20)               │
│  Friandise préférée : Côtelette de porc cuite             │
│  Statut : En garde (Poste : 12, 64, -145)      │
└──────────────────────────────────────────────┘
```

### Composant HUD

| Composant HUD | Clé de localisation | Description |
| :--- | :--- | :--- |
| **Badge de personnalité** | `config.jade.plugin_vanilla-outsider-better-dogs.wolf_info` | Affiche le trait de personnalité (Normal, Agressif, Pacifiste). |
| **Alerte de consanguinité** | `betterdogs.jade.inbred` | Affiche un badge d'avertissement en cas de pénalité de consanguinité. |
| **Friandise préférée** | `betterdogs.jade.treat` | Affiche la friandise préférée identifiée pour le loup. |
| **Barre de santé dynamique** | `config.jade.plugin_vanilla-outsider-better-dogs.wolf_health` | Affiche une barre de PV précise incluant les bonus de personnalité. |

---

## ✨ Particules visuelles et alarmes

### 1. Particules d'alarme de garde (`guardParticleDensity`)
Les loups en garde émettent des particules discrètes :
* **Modes** : `off`, `low`, `medium` (défaut), `high`.
* **Configuration** : Réglable dans le menu GUI ou `config/betterdogs.json`.

### 2. Particules d'avorton (`bd_show_runt_particles`)
* **Comportement** : Si activé (`/gamerule betterdogs:bd_show_runt_particles true`), émet des particules de chair putréfiée.

---

## 🛠️ Bâton de débogage et diagnostics

Avec le débogage activé (`/gamerule betterdogs:bd_debugging true`), les administrateurs ont des raccourcis :

### Raccourcis du bâton de débogage (Debug Stick)
* **Changement de personnalité** : Clic droit avec le Debug Stick pour alterner (`NORMAL` -> `AGGRESSIVE` -> `PACIFIST`).
* **Changement de taille** : Shift + Clic droit avec le Debug Stick pour alterner l'échelle de taille.
---

## 📋 Diagnostics de Console & Notification NeoForge

* Consultez [[Compatibilité des Versions|fr_fr-Version-Compatibility]] pour l'explication complète sur l'avertissement sécurisé de NeoForge.

---
*Retour à [[Accueil|fr_fr-Home]]*
