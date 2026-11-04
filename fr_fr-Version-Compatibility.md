# Compatibilité des versions et politique de cycle de vie

*[[Accueil|fr_fr-Home]] / Compatibilité des versions*

---

## 🗺️ Matrice de compatibilité des versions Minecraft

**Vanilla Outsider: Better Dogs** suit la règle architecturale **1 Jar 1 Version (Un JAR par version)**. Des binaires dédiés sont compilés et étiquetés spécifiquement pour chaque version de Minecraft :

| Version de Minecraft | Tag de version du mod | Version Java | Loom et outils de build | Statut de support | Guide cible |
| :--- | :--- | :---: | :--- | :---: | :--- |
| **MC 1.20.1** | `1.0.70+1.20.1` | Java 17 | Loom 1.10.2 / Mojang Mappings | 🟢 Version active | [[Guide MC 1.20.1|Minecraft-1.20.1-Guide]] |
| **MC 1.21.1** | `1.0.70+1.21.1` | Java 21 | Loom 1.10.2 / Mojang Mappings | 🟢 Version active | [[Guide MC 1.21.1|Minecraft-1.21.1-Guide]] |
| **MC 1.21.11** | `1.0.73+1.21.11` | Java 21 | Loom-Remap 1.15-SNAPSHOT | 🟢 Version active | [[Guide MC 1.21.11|Minecraft-1.21.11-Guide]] |
| **MC 26.1.2** | `4.24.1+26.1.2` | Java 25 | Loom 1.15+ / Gradle 9.3+ | 🟢 Version active | [[Guide MC 26.1.2|Minecraft-26.1.2-Guide]] |
| **MC 26.2** | `4.24.8+26.2` | Java 25 | Loom 1.15+ / Gradle 9.3+ | 🟢 Cible principale | [[Guide MC 26.2|Minecraft-26.2-Guide]] |
| **MC 26.3** | `4.24.8+26.3` | Java 25 | Loom 1.15+ / Gradle 9.3+ | 🟢 Build Snapshot | [[Guide MC 26.3|Minecraft-26.3-Guide]] |

---

## 📜 Historique des versions et migration 26.x

### Origines (MC 1.21.11)
**Better Dogs** a débuté à l'époque de Minecraft 1.21.x. Les premières versions ont posé le concept fondamental : donner aux loups vanilla des personnalités distinctes (Agressif, Pacifiste, Normal) et une variation de taille sans introduire d'objets ou d'entités non-vanilla.

### L'ère de modernisation 26.x
1. **Garde sans dépendance (Zero-Dependency Guard)** : `ModVersionGuard` a été intégré via DasikLibrary pour protéger les serveurs contre les plantages de classloader.
2. **Syntaxe moderne des identifiants** : Tous les identifiants sont passés à `Identifier.fromNamespaceAndPath("vanilla-outsider-better-dogs", path)`.
3. **Limites de dépendance ouvertes** : `fabric.mod.json` utilise des bornes inférieures ouvertes (`"minecraft": ">=26.2-"`), évitant les blocages stricts du lanceur.

---

## ⏳ Politique de support et de dépréciation

1. **Cible principale (MC 26.2)** : Reçoit toutes les nouvelles fonctionnalités, optimisations d'IA et corrections de bugs.
2. **Suivi des snapshots (MC 26.3)** : Suit l'API des snapshots Mojang pour une compatibilité immédiate dès le jour de sortie.
3. **Builds de maintenance (MC 26.1.2)** : Reçoit les correctifs de sécurité critiques rétroportés depuis la branche principale.

## 🌍 Compatibilité avec les mondes existants et intégration en jeu

**Vanilla Outsider: Better Dogs** est 100% rétrocompatible et peut être **ajouté ou retiré** en toute sécurité en cours de partie dans des sauvegardes existantes.

### Que se passe-t-il lors d'un ajout en cours de partie ?
* **Aucune perte de données** : Les loups existants restent apprivoisés avec leurs propriétaires. Leurs noms, points de vie, teintures de collier et équipements sont préservés.
* **Initialisation automatique** : L'API Fabric Data Attachment initialise les données sans réinitialisation ni perte de vie.
* **Attribution par défaut** : Les loups existants reçoivent le trait `NORMAL` et la taille standard.
* **Déverrouillage immédiat des fonctionnalités** :
  * **Mode Garde** : S'accroupir + Clic droit avec un os pour assigner un poste de sentinelle.
  * **Friandises préférées** : Soigne complètement et octroie des bonus.
  * **Ordres de cornes de chèvre** : Réaction tactique aux appels de cornes.
  * **Système d'adoption** : S'accroupir + Clic droit avec du papier pour proposer l'adoption à un autre joueur.
  * **Débarquement de véhicules** : S'accroupir + Clic droit avec un bâton pour faire descendre les chiens des bateaux ou wagons.
  * **Reproduction** : Les nouveaux chiots bénéficient de la génétique et de portées variées (1 à 4 chiots).

### Que se passe-t-il lors d'un retrait en cours de partie (désinstallation) ?
* **Désinstallation 100% sûre** : La suppression du mod n'endommagera **jamais** vos mondes et ne causera aucun plantage de registres manquants.
* **Aucun encombrement de registre** : Le mod n'ajoute aucun type d'entité ni de bloc personnalisé, s'appuyant uniquement sur le `Wolf` vanilla et les objets standards.
* **Retour au comportement vanilla** : Les loups reprennent fidèlement l'IA vanilla tout en conservant leurs propriétaires, noms et colliers.
---

## ❓ Foire Aux Questions : Avertissement de Console NeoForge

### Message : "Identified an attempt to add synced data to a foreign entity"

#### 1. Que contient le message dans la console ?
Au lancement de Better Dogs sous NeoForge (MC 1.20.1, 1.21.1 et 1.21.11), la console affiche :
```text
[modloading-sync-worker/WARN]: Identified an attempt to add synced data to a foreign entity: this is highly discouraged.
Entity class: net.minecraft.world.entity.animal.wolf.Wolf
Mixins into entity class: net.vanillaoutsider.betterdogs.mixin.WolfMixin
Modders should use syncable data attachments instead, as they do not suffer from potential ID mismatches.
```

#### 2. S'agit-il d'une erreur ou d'un plantage ?
**Non. Cet avertissement est 100% inoffensif.**
* C'est une simple notification de niveau **`WARN`** imprimée **une seule fois** au démarrage.
* Elle ne provoque **aucun** crash, aucun ralentissement, aucune désynchronisation multijoueur et aucune corruption de sauvegarde.

#### 3. Pourquoi ce message apparaît-il ?
Better Dogs synchronise deux états visuels des loups :
1. `isSubdued` — La posture de soumission amicale lorsqu'un loup adulte perd amicalement contre un chiot.
2. `isSpectatorWagging` — Le remuement de queue lorsqu'un joueur en mode Spectateur s'approche.

Better Dogs utilise le composant officiel de base de Minecraft **`SynchedEntityData`** — le même que le jeu de base utilise pour la couleur des colliers, la posture assise et la santé. NeoForge suggère aux créateurs d'utiliser ses propres Data Attachments sur les entités de base, ce qui génère cet avis.

#### 4. Pourquoi Better Dogs utilise-t-il le système vanilla ?
* **Compatibilité Multi-Loader Native** : Conçu sur un cœur `:common` partagé entre Fabric et NeoForge. Fabric ne dispose pas des Data Attachments propres à NeoForge.
* **Aucune bibliothèque tierce encombrante** : Évite d'ajouter des dépendances lourdes (telles qu'Architectury API).
* **Comportement strictement identique** : Fonctionne de manière stable et fiable sur les deux chargeurs avec protections try-catch.

---
*Retour à [[Accueil|fr_fr-Home]]*
