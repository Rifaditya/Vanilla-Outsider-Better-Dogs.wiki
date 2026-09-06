# Cornes de chèvre et ordres tactiques de meute

*[[Accueil|fr_fr-Home]] / Cornes de chèvre et tactique*

---

## 📯 Aperçu du système de commandement à la corne

| Paramètre | Spécification |
| :--- | :--- |
| **Objet utilisé** | Corne de chèvre vanilla (`minecraft:goat_horn`) |
| **Portée effective des ordres** | **64 blocs** (`bd_horn_command_range`) |
| **Délai d'expiration de trajet** | **400 ticks** (20 secondes) (`bd_horn_pathing_timeout`) |
| **Durée de remplacement tactique** | **600 ticks** (30 secondes) (`bd_horn_override_duration`) |
| **Entités concernées** | Loups apprivoisés du joueur dans le rayon |

---

## 🎵 1. Types de corne et ordres tactiques

Utiliser une corne émet des ordres tactiques aux loups apprivoisés dans un rayon de 64 blocs :

| Type de corne de chèvre | Ordre tactique | Effet comportemental |
| :--- | :--- | :--- |
| **Corne de réflexion (Ponder)** | **Établir les postes de garde** | Ordonne à tous les loups de passer en mode Garde sur leur position actuelle. |
| **Corne de chant (Sing)** | **Consigne défensive** | Ordonne aux loups agressifs d'adopter les règles pacifistes pendant 30 secondes (`bd_horn_override_duration`). |
| **Corne d'appel (Seek / Call)** | **Rappel de la meute** | Rappelle les loups en poursuite immédiatement auprès du joueur. |

---

## ⏱️ 2. Délais de trajet et d'override

* **Expiration de trajet** : Les loups tentent de rejoindre l'appel pendant **400 ticks (20s)** (`bd_horn_pathing_timeout`) avant d'annuler si le terrain est dangereux.
* **Durée tactique** : Le comportement temporaire dure **600 ticks (30s)** (`bd_horn_override_duration`) avant retour à la personnalité normale.

---

*Retour à [[Accueil|fr_fr-Home]] | Voir [[Mode Garde et patrouilles de sentinelles|fr_fr-Guard-Mode-and-Sentinels]]*
