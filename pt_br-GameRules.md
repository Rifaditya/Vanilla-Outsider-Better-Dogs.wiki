# Referência de GameRules com espaço de nomes

*[[Início|pt_br-Home]] / GameRules*

---

## ⚙️ Especificação completa de GameRules

Todas as opções do servidor no **Vanilla Outsider: Better Dogs** são controladas dinamicamente via GameRules sob o prefixo `betterdogs:`. Administradores podem modificá-las em tempo real via `/gamerule`.

### Categoria: §lVanilla Outsider: Better Dogs

| Chave da GameRule | Tipo de Dado | Padrão | Descrição |
| :--- | :---: | :---: | :--- |
| `betterdogs:bd_wolf_spawn_multiplier_percent` | Integer | `150` | Multiplicador para o peso de spawn de lobos nos biomas (150 = 1.5x peso). |
| `betterdogs:bd_dynamic_climate_variants` | Boolean | `true` | Determina dinamicamente pelagens para biomas de mods com base na física climática. |
| `betterdogs:bd_wolf_min_scale_percent` | Integer | `70` | Porcentagem mínima de escala do lobo (70%). Controla renderização e caixa de colisão. |
| `betterdogs:bd_wolf_max_scale_percent` | Integer | `145` | Porcentagem máxima de escala do lobo (145%). Controla renderização e caixa de colisão. |
| `betterdogs:bd_storm_anxiety` | Boolean | `true` | Se true, lobos choramingam e tremem em tempestades com base na personalidade. |
| `betterdogs:bd_cliff_safety` | Boolean | `true` | Se true, impede que os lobos caiam de penhascos perigosos ou no vazio. |
| `betterdogs:bd_creeper_awareness` | Boolean | `true` | Se true, cães domesticados detectam creepers e fogem a 1.5x da velocidade de corrida. |
| `betterdogs:bd_creeper_evasion_enabled` | Boolean | `true` | Se true, ativa a corrida tática de evasão contra pavios acesos de creepers. |
| `betterdogs:bd_flee_low_health` | Boolean | `true` | Se true, lobos com pouca vida (<30%) tentam fugir do combate. |
| `betterdogs:bd_friendly_fire_protection` | Boolean | `true` | Se true, impede que donos causem dano acidental aos seus cães domesticados. |
| `betterdogs:bd_dogs_eat_raw_food` | Boolean | `true` | Se true, cães domesticados comem carne crua do chão para se curar. |
| `betterdogs:bd_dogs_eat_cooked_food` | Boolean | `true` | Se true, cães domesticados comem carne assada do chão para se curar. |
| `betterdogs:bd_enable_refuse_ground_food` | Boolean | `true` | Se true, alguns cães nascidos domesticados recusam comer comida do chão. |
| `betterdogs:bd_refuse_ground_food_chance` | Integer | `30` | Chance percentual (0-100) de um cão recusar comida do chão. |
| `betterdogs:bd_favorite_treats` | Boolean | `true` | Se true, lobos têm um petisco favorito oculto gerado pelo UUID. |
| `betterdogs:bd_aggressive_health` | Integer | `-10` | Pontos de vida bônus para lobos agressivos (-5 corações). |
| `betterdogs:bd_aggro_speed_percent` | Integer | `15` | Modificador de velocidade de corrida para lobos agressivos (+15% velocidade). |
| `betterdogs:bd_aggro_dmg_percent` | Integer | `-15` | Modificador de dano de ataque para lobos agressivos (-15% dano). |
| `betterdogs:bd_aggro_follow_start` | Integer | `10` | Distância para começar a seguir para lobos agressivos (10 blocos). |
| `betterdogs:bd_aggro_chase_dist` | Integer | `50` | Limite de distância de perseguição para lobos agressivos (50 blocos). |
| `betterdogs:bd_aggro_detect_range` | Integer | `20` | Alcance de detecção de monstros hostis para lobos agressivos (20 blocos). |
| `betterdogs:bd_aggro_flee_chance` | Integer | `10` | Chance de fuga para lobos agressivos com pouca vida (10%). |
| `betterdogs:bd_paci_health` | Integer | `20` | Pontos de vida bônus para lobos pacifistas (+10 corações). |
| `betterdogs:bd_paci_speed_percent` | Integer | `-10` | Modificador de velocidade de corrida para lobos pacifistas (-10% velocidade). |
| `betterdogs:bd_paci_dmg_percent` | Integer | `15` | Modificador de dano de ataque para lobos pacifistas (+15% dano). |
| `betterdogs:bd_paci_knockback_percent` | Integer | `50` | Modificador de repulsão aplicado aos ataques de lobos pacifistas (+50%). |
| `betterdogs:bd_paci_follow_start` | Integer | `6` | Distância para começar a seguir para lobos pacifistas (6 blocos). |
| `betterdogs:bd_paci_flee_chance` | Integer | `100` | Chance de fuga para lobos pacifistas com pouca vida (100%). |
| `betterdogs:bd_pacifist_guard_buffs` | Boolean | `false` | Se true, cães de guarda pacifistas concedem Regeneração e Resistência ao dono. |
| `betterdogs:bd_normal_follow_start` | Integer | `10` | Distância para começar a seguir para lobos normais (10 blocos). |
| `betterdogs:bd_normal_flee_chance` | Integer | `50` | Chance de fuga para lobos normais com pouca vida (50%). |
| `betterdogs:bd_spawn_normal_percent` | Integer | `60` | Peso de spawn para lobos normais (60%). |
| `betterdogs:bd_spawn_aggro_percent` | Integer | `20` | Peso de spawn para lobos agressivos (20%). |
| `betterdogs:bd_spawn_paci_percent` | Integer | `20` | Peso de spawn para lobos pacifistas (20%). |
| `betterdogs:bd_breed_same_chance` | Integer | `80` | Chance de herdar a personalidade exata dos pais idênticos (80%). |
| `betterdogs:bd_breed_same_other_chance` | Integer | `10` | Chance de mutação para outra variante de personalidade (10%). |
| `betterdogs:bd_breed_mixed_dominant_chance` | Integer | `40` | Chance de herança dominante Normal ao cruzar Normal + Variante (40%). |
| `betterdogs:bd_breed_mixed_recessive_chance` | Integer | `40` | Chance de herança recessiva de variante ao cruzar Normal + Variante (40%). |
| `betterdogs:bd_enable_inbred_curing` | Boolean | `true` | Se true, alimentar com maçã dourada cura penalidades de consanguinidade. |
| `betterdogs:bd_show_runt_particles` | Boolean | `false` | Se true, cães raquíticos consanguíneos emitem partículas de carne podre. |
| `betterdogs:bd_guard_patrol_range_aggressive` | Integer | `12` | Raio de patrulha de guarda agressivo em blocos (12 blocos). |
| `betterdogs:bd_guard_patrol_range_normal` | Integer | `0` | Raio de patrulha de guarda normal em blocos (0 = posto fixo). |
| `betterdogs:bd_guard_patrol_range_pacifist` | Integer | `3` | Raio de patrulha de guarda pacifista em blocos (3 blocos). |
| `betterdogs:bd_horn_command_range` | Integer | `64` | Distância máxima em blocos para comandos de chifre de cabra (64 blocos). |
| `betterdogs:bd_horn_override_duration` | Integer | `600` | Duração em ticks dos comandos táticos de chifre (600 ticks = 30 segundos). |
| `betterdogs:bd_allow_unrestricted_dog_riding` | Boolean | `false` | Se true, permite comandar cães para montar em qualquer veículo ou entidade. |
| `betterdogs:bd_gift_feed_threshold` | Integer | `10` | Interações necessárias antes de um lobo trazer presentes matinais (10). |
| `betterdogs:bd_pack_flanking_tactics` | Boolean | `true` | Se true, lobos cercam os alvos pelos flancos em vez de atacar em linha reta. |
| `betterdogs:bd_flanking_raycast_check` | Boolean | `true` | Se true, executa testes de raio para checar se as rotas de flanco estão livres. |
| `betterdogs:bd_nemesis_system` | Boolean | `true` | Se true, a alcatéia guarda rancor de tipos de monstros que mataram aliados. |
| `betterdogs:bd_nemesis_duration_days` | Integer | `3` | Dias no jogo que a alcatéia guarda rancor contra o tipo de monstro (3 dias). |
| `betterdogs:bd_debugging` | Boolean | `false` | Habilita logs detalhados de depuração da IA e desbloqueia `/betterdogs debug`. |

---

*Voltar para [[Início|pt_br-Home]] | Ver [[Referência da suíte de comandos Brigadier|pt_br-Commands]]*
