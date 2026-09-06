# Élevage, génétique et taille des portées

*[[Accueil|fr_fr-Home]] / Élevage et Génétique*

---

## 🧬 Résumé du système génétique

| Paramètre | Spécification |
| :--- | :--- |
| **Taille max de la portée** | Jusqu'à **4 chiots** (`bd_wolf_litter_max_size`) |
| **Chance de chiot bonus** | **20%** par chiot supplémentaire (`bd_wolf_litter_extra_chance`) |
| **Hérédité parents identiques** | **80%** de chance d'hériter du trait exact (`bd_breed_same_chance`) |
| **Mutation parents identiques** | **10%** de chance de muter vers une variante (`bd_breed_same_other_chance`) |
| **Dominance normale mixte** | **40%** de chance d'hériter de Normal (`bd_breed_mixed_dominant_chance`) |
| **Récessivité variante mixte** | **40%** de chance d'hériter de la variante (`bd_breed_mixed_recessive_chance`) |
| **Réversion diluée à Normal** | **50%** lors du croisement Agressif + Pacifiste (`bd_breed_diluted_normal_chance`) |
| **Échelle de taille physique** | **70%** (`bd_wolf_min_scale_percent`) à **145%** (`bd_wolf_max_scale_percent`) |
| **Guérison de consanguinité** | Pomme dorée (`minecraft:golden_apple`) (`bd_enable_inbred_curing`) |

---

## 🎲 1. Probabilités de transmission génétique

Lorsque deux loups apprivoisés se reproduisent avec de la viande, la personnalité du chiot est déterminée par calculs pondérés :

$$\text{Offspring Personality} = \begin{cases} 
\text{Parent Trait} & \text{Prob} = 80\% \quad (\text{Matching Parents}) \\
\text{Variant Mutation} & \text{Prob} = 10\% \quad (\text{Matching Parents}) \\
\text{Dominant Normal} & \text{Prob} = 40\% \quad (\text{Normal + Variant}) \\
\text{Recessive Variant} & \text{Prob} = 40\% \quad (\text{Normal + Variant}) \\
\text{Diluted Reversion} & \text{Prob} = 50\% \quad (\text{Aggressive + Pacifist})
\end{cases}$$

---

## 🐕 2. Portées à taille variable

Contrairement à la reproduction vanilla (qui donne 1 seul chiot), **Better Dogs** génère des portées de 1 à 4 chiots :

**Premier chiot** : Garanti (100%).
**Deuxième chiot** : Tirage à 20% (progrès `litter_two`).
**Troisième chiot** : Tirage à 20% (progrès `litter_three`).
**Quatrième chiot** : Tirage à 20% (progrès `litter_four`).

---

## 🧬 3. Consanguinité et régénération de lignée

* **Pénalité d'avorton** : Croiser des loups étroitement apparentés marque le chiot comme `is_inbred: 1b`. La taille est plafonnée à 80% avec de légères particules de chair putréfiée (`bd_show_runt_particles`).
* **Guérison à la pomme dorée** : Donner une pomme dorée à un avorton annule le malus, accorde le progrès **Un nouveau départ (A Fresh Start)** (+100 XP) et remet `is_inbred: 0b`.
* **Croisement exogamique** : Accoupler un avorton avec un loup non apparenté donne un chiot parfaitement sain (progrès `outcross_runt`).

---

*Retour à [[Accueil|fr_fr-Home]] | Voir [[Personnalités des loups et IA de combat|fr_fr-Wolf-Personalities]]*
