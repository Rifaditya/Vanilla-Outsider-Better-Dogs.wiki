# Referencia de GameRules con espacio de nombres

*[[Inicio|es_es-Home]] / GameRules*

---

## ⚙️ Especificación completa de GameRules

Todas las opciones del servidor en **Vanilla Outsider: Better Dogs** se controlan dinámicamente mediante GameRules bajo el prefijo `betterdogs:`. Los operadores pueden modificarlas en tiempo real con `/gamerule`.

### Categoría: §lVanilla Outsider: Better Dogs

| Clave de GameRule | Tipo de dato | Predeterminado | Descripción |
| :--- | :---: | :---: | :--- |
| `betterdogs:bd_wolf_spawn_multiplier_percent` | Integer | `150` | Multiplicador para el peso de aparición de lobos en biomas (150 = 1.5x peso). |
| `betterdogs:bd_dynamic_climate_variants` | Boolean | `true` | Resuelve dinámicamente variantes de pelaje para biomas de mods según la física del clima. |
| `betterdogs:bd_wolf_min_scale_percent` | Integer | `70` | Porcentaje mínimo de escala de lobos (70%). Controla renderizado y caja de colisión. |
| `betterdogs:bd_wolf_max_scale_percent` | Integer | `145` | Porcentaje máximo de escala de lobos (145%). Controla renderizado y caja de colisión. |
| `betterdogs:bd_storm_anxiety` | Boolean | `true` | Si es true, los lobos lloriquean y tiemblan durante las tormentas según su personalidad. |
| `betterdogs:bd_cliff_safety` | Boolean | `true` | Si es true, evita que los lobos caigan por acantilados peligrosos o al vacío. |
| `betterdogs:bd_creeper_awareness` | Boolean | `true` | Si es true, los perros domesticados detectan creepers activos y huyen a 1.5x de velocidad. |
| `betterdogs:bd_creeper_evasion_enabled` | Boolean | `true` | Si es true, habilita la carrera táctica de evasión ante mechas de creeper encendidas. |
| `betterdogs:bd_flee_low_health` | Boolean | `true` | Si es true, los lobos con poca salud (<30%) intentan huir del combate. |
| `betterdogs:bd_friendly_fire_protection` | Boolean | `true` | Si es true, evita que los dueños dañen a sus perros domesticados. |
| `betterdogs:bd_dogs_eat_raw_food` | Boolean | `true` | Si es true, los perros consumen automáticamente carne cruda del suelo para curarse. |
| `betterdogs:bd_dogs_eat_cooked_food` | Boolean | `true` | Si es true, los perros consumen automáticamente carne cocinada del suelo para curarse. |
| `betterdogs:bd_enable_refuse_ground_food` | Boolean | `true` | Si es true, algunos perros nacidos domesticados rechazan comer comida del suelo. |
| `betterdogs:bd_refuse_ground_food_chance` | Integer | `30` | Probabilidad (0-100%) de que un perro rechace comida del suelo. |
| `betterdogs:bd_favorite_treats` | Boolean | `true` | Si es true, cada lobo tiene una golosina favorita oculta vinculada a su UUID. |
| `betterdogs:bd_aggressive_health` | Integer | `-10` | Puntos de salud extra (medios corazones) para lobos agresivos (-5 corazones). |
| `betterdogs:bd_aggro_speed_percent` | Integer | `15` | Modificador de velocidad al correr para lobos agresivos (+15% velocidad). |
| `betterdogs:bd_aggro_dmg_percent` | Integer | `-15` | Modificador de daño de ataque para lobos agresivos (-15% daño). |
| `betterdogs:bd_aggro_follow_start` | Integer | `10` | Distancia para empezar a seguir para lobos agresivos (10 bloques). |
| `betterdogs:bd_aggro_chase_dist` | Integer | `50` | Límite máximo de distancia de persecución para lobos agresivos (50 bloques). |
| `betterdogs:bd_aggro_detect_range` | Integer | `20` | Rango de detección de monstruos hostiles para lobos agresivos (20 bloques). |
| `betterdogs:bd_aggro_flee_chance` | Integer | `10` | Probabilidad de que un lobo agresivo huya con poca salud (10%). |
| `betterdogs:bd_paci_health` | Integer | `20` | Puntos de salud extra (medios corazones) para lobos pacifistas (+10 corazones). |
| `betterdogs:bd_paci_speed_percent` | Integer | `-10` | Modificador de velocidad al correr para lobos pacifistas (-10% velocidad). |
| `betterdogs:bd_paci_dmg_percent` | Integer | `15` | Modificador de daño de ataque para lobos pacifistas (+15% daño). |
| `betterdogs:bd_paci_knockback_percent` | Integer | `50` | Modificador de empuje aplicado a los ataques de lobos pacifistas (+50%). |
| `betterdogs:bd_paci_follow_start` | Integer | `6` | Distancia para empezar a seguir para lobos pacifistas (6 bloques). |
| `betterdogs:bd_paci_flee_chance` | Integer | `100` | Probabilidad de que un lobo pacifista huya con poca salud (100%). |
| `betterdogs:bd_pacifist_guard_buffs` | Boolean | `false` | Si es true, los perros guardia pacifistas aplican Regeneración y Resistencia a su dueño. |
| `betterdogs:bd_normal_follow_start` | Integer | `10` | Distancia para empezar a seguir para lobos normales (10 bloques). |
| `betterdogs:bd_normal_flee_chance` | Integer | `50` | Probabilidad de que un lobo normal huya con poca salud (50%). |
| `betterdogs:bd_spawn_normal_percent` | Integer | `60` | Peso de aparición natural para lobos normales (60%). |
| `betterdogs:bd_spawn_aggro_percent` | Integer | `20` | Peso de aparición natural para lobos agresivos (20%). |
| `betterdogs:bd_spawn_paci_percent` | Integer | `20` | Peso de aparición natural para lobos pacifistas (20%). |
| `betterdogs:bd_breed_same_chance` | Integer | `80` | Probabilidad de heredar el rasgo exacto si ambos padres coinciden (80%). |
| `betterdogs:bd_breed_same_other_chance` | Integer | `10` | Probabilidad de mutar a otra variante si ambos padres coinciden (10%). |
| `betterdogs:bd_breed_mixed_dominant_chance` | Integer | `40` | Probabilidad de herencia dominante normal al cruzar Normal + Variante (40%). |
| `betterdogs:bd_breed_mixed_recessive_chance` | Integer | `40` | Probabilidad de herencia recesiva de variante al cruzar Normal + Variante (40%). |
| `betterdogs:bd_enable_inbred_curing` | Boolean | `true` | Si es true, alimentar con una manzana dorada cura las penalizaciones por endogamia. |
| `betterdogs:bd_show_runt_particles` | Boolean | `false` | Si es true, los perros enanos endogámicos emiten partículas de carne podrida. |
| `betterdogs:bd_guard_patrol_range_aggressive` | Integer | `12` | Radio de patrulla de guardia agresivo en bloques (12 bloques). |
| `betterdogs:bd_guard_patrol_range_normal` | Integer | `0` | Radio de patrulla de guardia normal en bloques (0 = puesto fijo). |
| `betterdogs:bd_guard_patrol_range_pacifist` | Integer | `3` | Radio de patrulla de guardia pacifista en bloques (3 bloques). |
| `betterdogs:bd_horn_command_range` | Integer | `64` | Rango máximo en bloques para órdenes con cuerno de cabra (64 bloques). |
| `betterdogs:bd_horn_override_duration` | Integer | `600` | Duración en ticks de los comandos tácticos de cuerno (600 ticks = 30 s). |
| `betterdogs:bd_allow_unrestricted_dog_riding` | Boolean | `false` | Si es true, permite ordenar a los perros montar en cualquier entidad de vehículo. |
| `betterdogs:bd_gift_feed_threshold` | Integer | `10` | Interacciones requeridas para que un perro traiga regalos matutinos (10). |
| `betterdogs:bd_pack_flanking_tactics` | Boolean | `true` | Si es true, los lobos rodean a sus objetivos en lugar de cargar en línea recta. |
| `betterdogs:bd_flanking_raycast_check` | Boolean | `true` | Si es true, verifica con trazado de rayos que las rutas de flanqueo estén despejadas. |
| `betterdogs:bd_nemesis_system` | Boolean | `true` | Si es true, la manada guarda rencor a los tipos de monstruos que mataron a un compañero. |
| `betterdogs:bd_nemesis_duration_days` | Integer | `3` | Días en el juego que la manada guarda rencor a un tipo de monstruo (3 días). |
| `betterdogs:bd_debugging` | Boolean | `false` | Habilita registros de depuración del sistema de IA y subcomandos `/betterdogs debug`. |

---

*Volver a [[Inicio|es_es-Home]] | Ver [[Referencia de la suite de comandos Brigadier|es_es-Commands]]*
