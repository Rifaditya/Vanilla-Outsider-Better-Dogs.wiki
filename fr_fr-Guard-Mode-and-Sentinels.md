# Mode Garde et patrouilles de sentinelles

*[[Accueil|fr_fr-Home]] / Mode Garde et Sentinelles*

---

## 🛡️ Aperçu du système de garde

| Paramètre | Spécification |
| :--- | :--- |
| **Déclencheur d'activation** | S'accroupir (Shift) + Clic droit avec un **Os** (`minecraft:bone`) sur un loup apprivoisé |
| **État requis** | Loup adulte apprivoisé par le joueur |
| **Rayon de patrouille agressif** | **12 blocs** (`bd_guard_patrol_range_aggressive`) |
| **Rayon de patrouille normal** | **0 bloc** (Poste fixe stationnaire) (`bd_guard_patrol_range_normal`) |
| **Rayon de patrouille pacifiste** | **3 blocs** (`bd_guard_patrol_range_pacifist`) |
| **Buff spécial pacifiste** | Aura de Régénération I et Résistance I pour le maître à moins de 3 blocs (`bd_pacifist_guard_buffs`) |
| **Indicateurs de particules** | Particules d'alarme de garde (`off`, `low`, `medium`, `high`) |
| **Progrès associés** | **En garde ! (On Guard!)** & **Une meute de gardiens (A Pack of Guardians)** |

---

## 📐 1. Rayons de patrouille et IA de sentinelle

Lorsque le mode Garde est activé, la position actuelle du loup est enregistrée en tant que **Poste d'ancrage** `(guard_x, guard_y, guard_z)`. Son IA passe du suivi à la garde sentinelle :

```
        Patrouille Agressive (12 Blocs)
      ┌─────────────────────────────────────┐
      │   . . . . . . . . . . . . . . . .   │
      │   . . . . . . . . . . . . . . . .   │
      │   . . . . . ┌─────────┐ . . . . .   │
      │   . . . . . │ Pacifiste (3 Bl)│ . . . . .   │
      │   . . . . . │  [POSTE]│ . . . . .   │
      │   . . . . . └─────────┘ . . . . .   │
      │   . . . . . . . . . . . . . . . .   │
      └─────────────────────────────────────┘
```

### Mécaniques de patrouille selon la personnalité
1. **Garde Agressif** : Patrouille dans un rayon de 12 blocs. Engage immédiatement tout monstre hostile. Vaincre un monstre débloque **En patrouille (On Patrol)**.
2. **Garde Normal** : Reste fermement à son poste (0 bloc de déplacement). Défend la zone contre les menaces proches.
3. **Garde Pacifiste** : Se déplace dans un rayon de 3 blocs. Diffuse chaque seconde (20 ticks) une aura procurant **Régénération I** et **Résistance I** à son propriétaire.

---

## 🔀 2. Commandes d'état et activation

* **Activation manuelle** : S'accroupir + Clic droit avec un os.
* **Activation à la corne de chèvre** : Utiliser une **Corne de réflexion (Ponder Horn)** à moins de 64 blocs ordonne à tous les loups suivants d'entrer en mode Garde sur place.
* **Désactivation** : Faire à nouveau un clic droit accroupi avec un os désactive le mode Garde et rétablit le suivi normal.

---

*Retour à [[Accueil|fr_fr-Home]] | Voir [[Personnalités des loups et IA de combat|fr_fr-Wolf-Personalities]]*
