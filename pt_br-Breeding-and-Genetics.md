# Reprodução, genética e tamanho da ninhada

*[[Início|pt_br-Home]] / Reprodução e Genética*

---

## 🧬 Resumo do sistema genético

| Parâmetro | Especificação |
| :--- | :--- |
| **Tamanho máx. da ninhada** | Até **4 filhotes** (`bd_wolf_litter_max_size`) |
| **Chance de filhote extra** | **20%** por filhote adicional (`bd_wolf_litter_extra_chance`) |
| **Herança de pais iguais** | **80%** de chance de herdar o traço exato (`bd_breed_same_chance`) |
| **Mutação de pais iguais** | **10%** de chance de mutação para variante (`bd_breed_same_other_chance`) |
| **Dominância normal mista** | **40%** de chance de herdar Normal (`bd_breed_mixed_dominant_chance`) |
| **Variante recessiva mista** | **40%** de chance de herdar a variante (`bd_breed_mixed_recessive_chance`) |
| **Reversão diluída para Normal** | **50%** na cruza de Agressivo + Pacifista (`bd_breed_diluted_normal_chance`) |
| **Faixa de escala física** | **70%** (`bd_wolf_min_scale_percent`) a **145%** (`bd_wolf_max_scale_percent`) |
| **Cura de consanguinidade** | Maçã dourada (`minecraft:golden_apple`) (`bd_enable_inbred_curing`) |

---

## 🎲 1. Probabilidades de herança genética

Ao reproduzir dois lobos domesticados com carne, a personalidade do filhote é definida por cálculos ponderados:

$$\text{Offspring Personality} = \begin{cases} 
\text{Parent Trait} & \text{Prob} = 80\% \quad (\text{Matching Parents}) \\
\text{Variant Mutation} & \text{Prob} = 10\% \quad (\text{Matching Parents}) \\
\text{Dominant Normal} & \text{Prob} = 40\% \quad (\text{Normal + Variant}) \\
\text{Recessive Variant} & \text{Prob} = 40\% \quad (\text{Normal + Variant}) \\
\text{Diluted Reversion} & \text{Prob} = 50\% \quad (\text{Aggressive + Pacifist})
\end{cases}$$

---

## 🐕 2. Tamanhos variáveis de ninhada

Diferente do vanilla (que gera 1 filhote), **Better Dogs** calcula ninhadas dinâmicas de 1 a 4 filhotes:

**Primeiro filhote**: Garantido (100%).
**Segundo filhote**: Chance de 20% (progresso `litter_two`).
**Terceiro filhote**: Chance de 20% (progresso `litter_three`).
**Quarto filhote**: Chance de 20% (progresso `litter_four`).

---

## 🧬 3. Consanguinidade e recuperação de linhagem

* **Penalidade de raquítico**: Cruzar parentes próximos marca o filhote como `is_inbred: 1b`. O tamanho é limitado a 80% e emite partículas de carne podre (`bd_show_runt_particles`).
* **Cura com maçã dourada**: Alimentar com maçã dourada cura as penalidades, concede o progresso **Um Novo Começo (A Fresh Start)** (+100 XP) e redefine para `is_inbred: 0b`.
* **Cruzamento externo**: Cruzar um raquítico com um lobo não aparentado produz um filhote saudável (progresso `outcross_runt`).

---

*Voltar para [[Início|pt_br-Home]] | Ver [[Personalidades dos lobos e IA de combate|pt_br-Wolf-Personalities]]*
