# Guide des progrès et réalisations

*[[Accueil|fr_fr-Home]] / Progrès*

---

## 🏆 Arborescence des progrès d'Agriculture

**Vanilla Outsider: Better Dogs** ajoute 13 progrès dans l'onglet Agriculture (Husbandry) :

```
[Racine Agriculture]
  └── On Guard!
        ├── A Pack of Guardians
        └── On Patrol
  └── A Pack of Personalities
  └── Keep it in the family
        ├── Fresh Blood
        └── A Fresh Start
  └── Double Trouble
        ├── Triple Threat
        │     └── Puppy Rain
        └── Litter Legend
  └── Looking for a Home
  └── Self-Service
```

---

## 📜 Référence complète des progrès

| Titre | Cadre | Icône | Critères d'obtention | Progrès parent |
| :--- | :---: | :---: | :--- | :--- |
| **En garde ! (On Guard!)** | Tâche (Task) | `minecraft:bone` | Mettez un loup en mode Garde pour la première fois avec un os accroupi. | Racine |
| **Une meute de gardiens (A Pack of Guardians)** | Objectif (Goal) | `minecraft:iron_sword` | Mettez en garde au moins un loup de **chaque personnalité**. | En garde ! |
| **En patrouille (On Patrol)** | Objectif (Goal) | `minecraft:shield` | Faites éliminer un monstre par votre loup agressif en patrouille. | En garde ! |
| **Une meute de personnalités (A Pack of Personalities)** | Objectif (Goal) | `minecraft:wolf_spawn_egg` | Apprivoisez au moins un loup de **chaque type de personnalité**. | Racine |
| **Affaire de famille (Keep it in the family)** | Tâche (Task) | `minecraft:rotten_flesh` | Faites se reproduire des loups apparentés et obtenez un avorton consanguin. | Racine |
| **Sang neuf (Fresh Blood)** | Objectif (Goal) | `minecraft:bone` | Croisez un avorton avec un loup non apparenté pour assainir la lignée. | Affaire de famille |
| **Un nouveau départ (A Fresh Start)** | Défi (Challenge) | `minecraft:golden_apple` | Guérissez un avorton avec une pomme dorée. Récompense : 100 XP. | Affaire de famille |
| **Double problème (Double Trouble)** | Tâche (Task) | `minecraft:wolf_spawn_egg` | Obtenez une portée de **2 chiots** lors d'une reproduction. | Racine |
| **Triple menace (Triple Threat)** | Objectif (Goal) | `minecraft:wolf_spawn_egg` | Obtenez une portée de **3 chiots** lors d'une reproduction. | Double problème |
| **Pluie de chiots (Puppy Rain)** | Défi (Challenge) | `minecraft:wolf_spawn_egg` | Obtenez la portée maximale de **4 chiots**. Récompense : 100 XP. | Triple menace |
| **Légende des portées (Litter Legend)** | Défi (Challenge) | `minecraft:experience_bottle` | Obtenez des portées de 2, 3 et 4 chiots au moins une fois. Récompense : 250 XP. | Double problème |
| **À la recherche d'un foyer (Looking for a Home)** | Tâche (Task) | `minecraft:paper` | Proposez un chien à l'adoption avec du papier accroupi. | Racine |
| **Libre-service (Self-Service)** | Tâche (Task) | `minecraft:cooked_beef` | Laissez un chien blessé se soigner en mangeant de la viande au sol. | Racine |

---

## 🛠️ Critères techniques

Les créateurs de datapacks peuvent utiliser ces déclencheurs :

* `betterdogs:tame_wolf_personality` — Déclenché lors de l'apprivoisement d'un loup.
* `betterdogs:guard_wolf_personality` — Déclenché lors du passage en mode Garde.
* `betterdogs:inbred_wolf` — Déclenché lors de la naissance d'un avorton.
* `betterdogs:outcross_runt` — Déclenché lors du croisement assaini.
* `betterdogs:cure_inbred` — Déclenché lors de la guérison à la pomme dorée.
* `betterdogs:wolf_litter` — Déclenché à la naissance avec le nombre de chiots.
* `betterdogs:put_up_for_adoption` — Déclenché lors de la mise en adoption.
* `betterdogs:on_patrol` — Déclenché lors de l'élimination d'un monstre en garde.
* `betterdogs:self_service` — Déclenché lors du soin par nourriture au sol.

---

*Retour à [[Accueil|fr_fr-Home]]*
