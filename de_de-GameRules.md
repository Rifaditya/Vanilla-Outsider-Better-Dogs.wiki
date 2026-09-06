# Namespaced GameRules-Referenz

*[[Startseite|de_de-Home]] / GameRules*

---

## ⚙️ Vollständige GameRules-Spezifikation

Alle Serveroptionen in **Vanilla Outsider: Better Dogs** werden dynamisch über namespaced GameRules unter dem Präfix `betterdogs:` gesteuert. Betreiber können diese jederzeit über `/gamerule` anpassen.

### Kategorie: §lVanilla Outsider: Better Dogs

| GameRule-Schlüssel | Datentyp | Standard | Beschreibung |
| :--- | :---: | :---: | :--- |
| `betterdogs:bd_wolf_spawn_multiplier_percent` | Integer | `150` | Multiplikator für das Spawn-Gewicht von Wölfen in Biomen (150 = 1,5x Gewicht). |
| `betterdogs:bd_dynamic_climate_variants` | Boolean | `true` | Weist Mod-Biomen anhand der Klimaphysik dynamisch passende Fellvarianten zu. |
| `betterdogs:bd_wolf_min_scale_percent` | Integer | `70` | Minimaler Skalierungsprozentsatz für Wölfe (70%). Steuert Rendern und Hitbox. |
| `betterdogs:bd_wolf_max_scale_percent` | Integer | `145` | Maximaler Skalierungsprozentsatz für Wölfe (145%). Steuert Rendern und Hitbox. |
| `betterdogs:bd_storm_anxiety` | Boolean | `true` | Wenn true, winseln und zittern Wölfe bei Gewitter basierend auf ihrer Persönlichkeit. |
| `betterdogs:bd_cliff_safety` | Boolean | `true` | Wenn true, verhindert, dass Wölfe von Klippen stürzen. |
| `betterdogs:bd_creeper_awareness` | Boolean | `true` | Wenn true, erkennen Hunde zischende Creeper und fliehen mit 1,5-facher Geschwindigkeit. |
| `betterdogs:bd_creeper_evasion_enabled` | Boolean | `true` | Wenn true, aktiviert gezieltes Ausweichen vor aktivierten Creeper-Zündern. |
| `betterdogs:bd_flee_low_health` | Boolean | `true` | Wenn true, versuchen Wölfe mit wenig Gesundheit (<30%), aus dem Kampf zu fliehen. |
| `betterdogs:bd_friendly_fire_protection` | Boolean | `true` | Wenn true, verhindert, dass Besitzer ihren eigenen Hunden Schaden zufügen. |
| `betterdogs:bd_dogs_eat_raw_food` | Boolean | `true` | Wenn true, fressen gezähmte Hunde am Boden liegendes rohes Fleisch zur Heilung. |
| `betterdogs:bd_dogs_eat_cooked_food` | Boolean | `true` | Wenn true, fressen gezähmte Hunde am Boden liegendes gebratenes Fleisch zur Heilung. |
| `betterdogs:bd_enable_refuse_ground_food` | Boolean | `true` | Wenn true, verweigern manche von Geburt an gezähmte Hunde Bodenfutter. |
| `betterdogs:bd_refuse_ground_food_chance` | Integer | `30` | Chance (0-100%), dass ein von Geburt an gezähmter Hund Bodenfutter verweigert. |
| `betterdogs:bd_favorite_treats` | Boolean | `true` | Wenn true, hat jeder Wolf ein geheimes Lieblingsleckerli (per UUID bestimmt). |
| `betterdogs:bd_aggressive_health` | Integer | `-10` | Zusätzliche Lebenspunkte für aggressive Wölfe (-5 Herzen). |
| `betterdogs:bd_aggro_speed_percent` | Integer | `15` | Sprint-Geschwindigkeits-Modifikator für aggressive Wölfe (+15% Geschwindigkeit). |
| `betterdogs:bd_aggro_dmg_percent` | Integer | `-15` | Angriffsschaden-Modifikator für aggressive Wölfe (-15% Schaden). |
| `betterdogs:bd_aggro_follow_start` | Integer | `10` | Startdistanz für das Folgen bei aggressiven Wölfen (10 Blöcke). |
| `betterdogs:bd_aggro_chase_dist` | Integer | `50` | Maximale Verfolgungsdistanz für aggressive Wölfe (50 Blöcke). |
| `betterdogs:bd_aggro_detect_range` | Integer | `20` | Erfassungsreichweite für aggressive Wölfe (20 Blöcke). |
| `betterdogs:bd_aggro_flee_chance` | Integer | `10` | Fluchtchance für aggressive Wölfe bei niedriger Gesundheit (10%). |
| `betterdogs:bd_paci_health` | Integer | `20` | Zusätzliche Lebenspunkte für pazifistische Wölfe (+10 Herzen). |
| `betterdogs:bd_paci_speed_percent` | Integer | `-10` | Sprint-Geschwindigkeits-Modifikator für pazifistische Wölfe (-10% Geschwindigkeit). |
| `betterdogs:bd_paci_dmg_percent` | Integer | `15` | Angriffsschaden-Modifikator für pazifistische Wölfe (+15% Schaden). |
| `betterdogs:bd_paci_knockback_percent` | Integer | `50` | Rückstoßmodifikator für pazifistische Angriffe (+50%). |
| `betterdogs:bd_paci_follow_start` | Integer | `6` | Startdistanz für das Folgen bei pazifistischen Wölfen (6 Blöcke). |
| `betterdogs:bd_paci_flee_chance` | Integer | `100` | Fluchtchance für pazifistische Wölfe bei niedriger Gesundheit (100%). |
| `betterdogs:bd_pacifist_guard_buffs` | Boolean | `false` | Wenn true, verleihen pazifistische Wachhunde Regeneration und Resistenz auf Besitzer. |
| `betterdogs:bd_normal_follow_start` | Integer | `10` | Startdistanz für das Folgen bei normalen Wölfen (10 Blöcke). |
| `betterdogs:bd_normal_flee_chance` | Integer | `50` | Fluchtchance für normale Wölfe bei niedriger Gesundheit (50%). |
| `betterdogs:bd_spawn_normal_percent` | Integer | `60` | Spawn-Gewichtung für normale Wölfe (60%). |
| `betterdogs:bd_spawn_aggro_percent` | Integer | `20` | Spawn-Gewichtung für aggressive Wölfe (20%). |
| `betterdogs:bd_spawn_paci_percent` | Integer | `20` | Spawn-Gewichtung für pazifistische Wölfe (20%). |
| `betterdogs:bd_breed_same_chance` | Integer | `80` | Vererbungschance bei gleichen Eltern (80%). |
| `betterdogs:bd_breed_same_other_chance` | Integer | `10` | Mutationschance auf andere Variante bei gleichen Eltern (10%). |
| `betterdogs:bd_breed_mixed_dominant_chance` | Integer | `40` | Dominante Normal-Vererbung bei gemischten Eltern (40%). |
| `betterdogs:bd_breed_mixed_recessive_chance` | Integer | `40` | Rezessive Varianten-Vererbung bei gemischten Eltern (40%). |
| `betterdogs:bd_enable_inbred_curing` | Boolean | `true` | Wenn true, heilt ein Goldener Apfel genetische Inzucht-Strafen. |
| `betterdogs:bd_show_runt_particles` | Boolean | `false` | Wenn true, stoßen Inzucht-Kümmerlinge Partikel verrotteten Fleisches aus. |
| `betterdogs:bd_guard_patrol_range_aggressive` | Integer | `12` | Wachpatrouillen-Radius für aggressive Hunde (12 Blöcke). |
| `betterdogs:bd_guard_patrol_range_normal` | Integer | `0` | Wachpatrouillen-Radius für normale Hunde (0 = fester Posten). |
| `betterdogs:bd_guard_patrol_range_pacifist` | Integer | `3` | Wachpatrouillen-Radius für pazifistische Hunde (3 Blöcke). |
| `betterdogs:bd_horn_command_range` | Integer | `64` | Maximale Reichweite für Ziegenhorn-Befehle (64 Blöcke). |
| `betterdogs:bd_horn_override_duration` | Integer | `600` | Dauer taktischer Horn-Befehle in Ticks (600 Ticks = 30 Sekunden). |
| `betterdogs:bd_allow_unrestricted_dog_riding` | Boolean | `false` | Wenn true, dürfen Hunde auf beliebigen Fahrzeug-Entitäten reiten. |
| `betterdogs:bd_gift_feed_threshold` | Integer | `10` | Interaktions-Schwelle für morgendliche Geschenke (10). |
| `betterdogs:bd_pack_flanking_tactics` | Boolean | `true` | Wenn true, umzingeln Wölfe Ziele dynamisch von den Flanken. |
| `betterdogs:bd_flanking_raycast_check` | Boolean | `true` | Wenn true, prüft Raycasting, ob Flankierungswege frei von Abgründen sind. |
| `betterdogs:bd_nemesis_system` | Boolean | `true` | Wenn true, hegt das Rudel Rache gegen Mobs, die Rudelmitglieder getötet haben. |
| `betterdogs:bd_nemesis_duration_days` | Integer | `3` | Dauer der Rudelfehde in Spieltagen (3 Tage). |
| `betterdogs:bd_debugging` | Boolean | `false` | Aktiviert detaillierte KI-Logs und schaltet `/betterdogs debug` frei. |

---

*Zurück zu [[Startseite|de_de-Home]] | Siehe [[Brigadier-Befehlssuite-Referenz|de_de-Commands]]*
