# Référence des GameRules avec espace de noms

*[[Accueil|fr_fr-Home]] / GameRules*

---

## ⚙️ Spécification complète des GameRules

Toutes les options de serveur de **Vanilla Outsider: Better Dogs** sont gérées dynamiquement par les GameRules préfixées par `betterdogs:`. Les opérateurs peuvent les modifier en direct via `/gamerule`.

### Catégorie : §lVanilla Outsider: Better Dogs

| Clé GameRule | Type de donnée | Défaut | Description |
| :--- | :---: | :---: | :--- |
| `betterdogs:bd_wolf_spawn_multiplier_percent` | Integer | `150` | Multiplicateur de poids d'apparition des loups dans les biomes (150 = 1.5x). |
| `betterdogs:bd_dynamic_climate_variants` | Boolean | `true` | Attribue dynamiquement les variantes de pelage aux biomes moddés selon le climat. |
| `betterdogs:bd_wolf_min_scale_percent` | Integer | `70` | Pourcentage d'échelle minimale des loups (70%). Ajuste rendu et boîte de collision. |
| `betterdogs:bd_wolf_max_scale_percent` | Integer | `145` | Pourcentage d'échelle maximale des loups (145%). Ajuste rendu et boîte de collision. |
| `betterdogs:bd_storm_anxiety` | Boolean | `true` | Si true, les loups gémissent et tremblent pendant les orages selon leur caractère. |
| `betterdogs:bd_cliff_safety` | Boolean | `true` | Si true, empêche les loups de tomber des falaises dangereuses ou dans le vide. |
| `betterdogs:bd_creeper_awareness` | Boolean | `true` | Si true, les chiens apprivoisés fuient les creepers actifs à 1.5x de vitesse. |
| `betterdogs:bd_creeper_evasion_enabled` | Boolean | `true` | Si true, active la course d'évasion tactique face aux mèches de creepers. |
| `betterdogs:bd_flee_low_health` | Boolean | `true` | Si true, les loups blessés (<30% PV) tentent de fuir le combat. |
| `betterdogs:bd_friendly_fire_protection` | Boolean | `true` | Si true, empêche les propriétaires de blesser accidentellement leurs chiens. |
| `betterdogs:bd_dogs_eat_raw_food` | Boolean | `true` | Si true, les chiens mangent automatiquement la viande crue au sol pour se soigner. |
| `betterdogs:bd_dogs_eat_cooked_food` | Boolean | `true` | Si true, les chiens mangent automatiquement la viande cuite au sol pour se soigner. |
| `betterdogs:bd_enable_refuse_ground_food` | Boolean | `true` | Si true, certains chiens nés apprivoisés refusent de manger la nourriture au sol. |
| `betterdogs:bd_refuse_ground_food_chance` | Integer | `30` | Pourcentage de chance (0-100%) qu'un chien refuse la nourriture au sol. |
| `betterdogs:bd_favorite_treats` | Boolean | `true` | Si true, chaque loup possède une friandise préférée secrète liée à son UUID. |
| `betterdogs:bd_aggressive_health` | Integer | `-10` | Points de santé bonus pour les loups agressifs (-5 cœurs). |
| `betterdogs:bd_aggro_speed_percent` | Integer | `15` | Modificateur de vitesse de sprint pour les loups agressifs (+15% vitesse). |
| `betterdogs:bd_aggro_dmg_percent` | Integer | `-15` | Modificateur de dégâts d'attaque pour les loups agressifs (-15% dégâts). |
| `betterdogs:bd_aggro_follow_start` | Integer | `10` | Distance de début de suivi pour les loups agressifs (10 blocs). |
| `betterdogs:bd_aggro_chase_dist` | Integer | `50` | Distance limite de poursuite pour les loups agressifs (50 blocs). |
| `betterdogs:bd_aggro_detect_range` | Integer | `20` | Rayon de détection des ennemis pour les loups agressifs (20 blocs). |
| `betterdogs:bd_aggro_flee_chance` | Integer | `10` | Chance de fuite des loups agressifs à basse santé (10%). |
| `betterdogs:bd_paci_health` | Integer | `20` | Points de santé bonus pour les loups pacifistes (+10 cœurs). |
| `betterdogs:bd_paci_speed_percent` | Integer | `-10` | Modificateur de vitesse de sprint pour les loups pacifistes (-10% vitesse). |
| `betterdogs:bd_paci_dmg_percent` | Integer | `15` | Modificateur de dégâts d'attaque pour les loups pacifistes (+15% dégâts). |
| `betterdogs:bd_paci_knockback_percent` | Integer | `50` | Modificateur de recul appliqué aux attaques des loups pacifistes (+50%). |
| `betterdogs:bd_paci_follow_start` | Integer | `6` | Distance de début de suivi pour les loups pacifistes (6 blocs). |
| `betterdogs:bd_paci_flee_chance` | Integer | `100` | Chance de fuite des loups pacifistes à basse santé (100%). |
| `betterdogs:bd_pacifist_guard_buffs` | Boolean | `false` | Si true, les chiens de garde pacifistes confèrent Régénération et Résistance au maître. |
| `betterdogs:bd_normal_follow_start` | Integer | `10` | Distance de début de suivi pour les loups normaux (10 blocs). |
| `betterdogs:bd_normal_flee_chance` | Integer | `50` | Chance de fuite des loups normaux à basse santé (50%). |
| `betterdogs:bd_spawn_normal_percent` | Integer | `60` | Poids d'apparition des loups normaux (60%). |
| `betterdogs:bd_spawn_aggro_percent` | Integer | `20` | Poids d'apparition des loups agressifs (20%). |
| `betterdogs:bd_spawn_paci_percent` | Integer | `20` | Poids d'apparition des loups pacifistes (20%). |
| `betterdogs:bd_breed_same_chance` | Integer | `80` | Chance d'hériter du trait identique si les parents correspondent (80%). |
| `betterdogs:bd_breed_same_other_chance` | Integer | `10` | Chance de muter vers une variante si les parents correspondent (10%). |
| `betterdogs:bd_breed_mixed_dominant_chance` | Integer | `40` | Chance d'héritage dominant Normal lors de croisements mixtes (40%). |
| `betterdogs:bd_breed_mixed_recessive_chance` | Integer | `40` | Chance d'héritage récessif de variante lors de croisements mixtes (40%). |
| `betterdogs:bd_enable_inbred_curing` | Boolean | `true` | Si true, donner une pomme dorée guérit les pénalités de consanguinité. |
| `betterdogs:bd_show_runt_particles` | Boolean | `false` | Si true, les chiots consanguins émettent des particules de chair putréfiée. |
| `betterdogs:bd_guard_patrol_range_aggressive` | Integer | `12` | Rayon de patrouille de garde agressif en blocs (12 blocs). |
| `betterdogs:bd_guard_patrol_range_normal` | Integer | `0` | Rayon de patrouille de garde normal en blocs (0 = poste fixe). |
| `betterdogs:bd_guard_patrol_range_pacifist` | Integer | `3` | Rayon de patrouille de garde pacifiste en blocs (3 blocs). |
| `betterdogs:bd_horn_command_range` | Integer | `64` | Portée maximale des ordres à la corne de chèvre (64 blocs). |
| `betterdogs:bd_horn_override_duration` | Integer | `600` | Durée en ticks des ordres tactiques de corne (600 ticks = 30 s). |
| `betterdogs:bd_allow_unrestricted_dog_riding` | Boolean | `false` | Si true, autorise les chiens à monter sur n'importe quel véhicule ou monture. |
| `betterdogs:bd_gift_feed_threshold` | Integer | `10` | Nombre d'interactions requises pour recevoir des cadeaux matinaux (10). |
| `betterdogs:bd_pack_flanking_tactics` | Boolean | `true` | Si true, les loups encerclent leurs cibles au lieu d'attaquer en ligne droite. |
| `betterdogs:bd_flanking_raycast_check` | Boolean | `true` | Si true, vérifie par lancer de rayons que les voies de contournement sont praticables. |
| `betterdogs:bd_nemesis_system` | Boolean | `true` | Si true, la meute conserve une rancune contre les monstres ayant tué un allié. |
| `betterdogs:bd_nemesis_duration_days` | Integer | `3` | Nombre de jours en jeu pendant lesquels la meute garde rancune (3 jours). |
| `betterdogs:bd_debugging` | Boolean | `false` | Active les logs de diagnostic de l'IA et déverrouille `/betterdogs debug`. |

---

*Retour à [[Accueil|fr_fr-Home]] | Voir [[Référence de la suite de commandes Brigadier|fr_fr-Commands]]*
