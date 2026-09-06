# Nourriture au sol et friandises préférées

*[[Accueil|fr_fr-Home]] / Nourriture au sol et friandises*

---

## 🥩 Aperçu de l'alimentation au sol et friandises

| Paramètre | Spécification |
| :--- | :--- |
| **Nourriture au sol** | Consommation automatique de viande crue/cuite (`bd_dogs_eat_raw_food`, `bd_dogs_eat_cooked_food`) |
| **Refus de la nourriture au sol** | 30% de chance chez les chiots nés apprivoisés (`bd_refuse_ground_food_chance`) |
| **Attribution de la friandise** | Génération déterministe par graine d'UUID (`bd_favorite_treats`) |
| **Seuil d'interactions pour cadeaux** | **10 interactions positives** (`bd_gift_feed_threshold`) |
| **Délai entre interactions** | **100 ticks** (5 secondes) (`bd_gift_interaction_cooldown`) |

---

## 🍖 1. Détection de nourriture au sol et auto-guérison

Les chiens blessés recherchent automatiquement la viande tombée au sol :

* **Soin** : Manger de la viande au sol restaure les PV et génère des cœurs (progrès `self_service`).
* **Trait de refus** : Les chiens avec ce trait ignorent la nourriture au sol et doivent être nourris à la main.

---

## 🎁 2. Friandises préférées et cadeaux matinaux

### Friandises préférées (`bd_favorite_treats`)
Chaque loup possède une friandise préférée secrète :
* **Effet** : Donner la friandise préférée soigne instantanément, affiche des cœurs et déclenche un accès de folie joyeuse (**Zoomies**) !

### Cadeaux matinaux
Les loups ayant accumulé assez d'interactions (`bd_gift_feed_threshold`) apportent des cadeaux à l'aube :
* **Cadeaux Agressifs** : Os (40%), Chair putréfiée (35%), Flèches (15%).
* **Cadeaux Pacifistes** : Baies sucrées (30%), Graines (25%), Fleurs (20%), Champignons (15%).

---

*Retour à [[Accueil|fr_fr-Home]] | Voir [[Élevage, génétique et taille des portées|fr_fr-Breeding-and-Genetics]]*
