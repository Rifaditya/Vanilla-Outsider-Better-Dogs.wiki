# Chevauchée de chiens et transport en véhicules

*[[Accueil|fr_fr-Home]] / Chevauchée et véhicules*

---

## 🚣 Aperçu de l'embarquement en véhicule

| Paramètre | Spécification |
| :--- | :--- |
| **Outils de commande** | Bâton (`minecraft:stick`), Bâton de blaze (`minecraft:blaze_rod`), Bâton de brise (`minecraft:breeze_rod`) |
| **Sélection** | S'accroupir (Shift) + Clic droit avec un outil sur le chien |
| **Embarquement** | S'accroupir (Shift) + Clic droit sur le véhicule cible (Bateau, Wagonnet, Cheval) ou bloc-siège (Escalier) |
| **Débarquement** | S'accroupir (Shift) + Clic droit sur le chien à bord |
| **Objet de garde réservé** | Os (`minecraft:bone`) — *Réservé strictement au mode Garde (`bd_guard_mode`)* |
| **Chevauchée sans limite** | `betterdogs:bd_allow_unrestricted_dog_riding` (Défaut : `false`) |

---

## 🚗 1. Système d'embarquement

Faire monter ou descendre un chien d'un véhicule se fait en 2 étapes :

1. **Sélection** : Accroupi avec un outil, faites un clic droit sur le chien (`"Selected [Nom]"`).
2. **Embarquement** : Toujours avec l'outil, faites un clic droit accroupi sur le véhicule à moins de 12 blocs (`"[Nom] commanded to board [Véhicule]"`).
3. **Débarquement** : Clic droit accroupi sur le chien assis dans le véhicule (`"[Nom] dismounted"`).
4. **Vérification de place** : Si plein, le chat indique `"That seat is already occupied."`.

> [!IMPORTANT]
> **Protection de réservation de l'os**: L'os (`minecraft:bone`) est exclusivement réservé au **Mode Garde** (`bd_guard_mode`) et est exclu du système de monture pour éviter tout conflit.

---

## ⚡ 2. Avis de compatibilité avec Litematica

* Litematica utilise le bâton (`minecraft:stick`) comme outil par défaut et intercepte les clics droits.
* **Solution** : Utilisez un **Bâton de blaze** ou un **Bâton de brise** pour contourner l'interception de Litematica en toute simplicité !

---

## ⚙️ 3. Règle de monture sans restriction (`bd_allow_unrestricted_dog_riding`)

Par défaut, les chiens montent dans les bateaux, wagonnets, chevaux et escaliers. Activer `/gamerule betterdogs:bd_allow_unrestricted_dog_riding true` permet de les faire monter sur n'importe quelle entité !

---

*Retour à [[Accueil|fr_fr-Home]] | Voir [[Système d'adoption|fr_fr-Adoption-System]]*
