# Cría, genética y tamaño de camada

*[[Inicio|es_es-Home]] / Cría y genética*

---

## 🧬 Resumen del sistema genético

| Parámetro | Especificación |
| :--- | :--- |
| **Tamaño máx. de camada** | Hasta **4 cachorros** (`bd_wolf_litter_max_size`) |
| **Probabilidad de cachorro extra** | **20%** por cachorro adicional (`bd_wolf_litter_extra_chance`) |
| **Herencia de padres iguales** | **80%** de probabilidad de heredar el rasgo (`bd_breed_same_chance`) |
| **Mutación de padres iguales** | **10%** de mutar a otra variante (`bd_breed_same_other_chance`) |
| **Dominancia normal mixta** | **40%** de probabilidad de heredar Normal (`bd_breed_mixed_dominant_chance`) |
| **Variante recesiva mixta** | **40%** de probabilidad de heredar la variante (`bd_breed_mixed_recessive_chance`) |
| **Reversión diluida a Normal** | **50%** al cruzar Agresivo + Pacifista (`bd_breed_diluted_normal_chance`) |
| **Rango de escala física** | **70%** (`bd_wolf_min_scale_percent`) a **145%** (`bd_wolf_max_scale_percent`) |
| **Cura para la endogamia** | Manzana dorada (`minecraft:golden_apple`) (`bd_enable_inbred_curing`) |

---

## 🎲 1. Probabilidades de herencia genética

Cuando se crían dos lobos domesticados usando carne, la personalidad de la cría se define mediante cálculos ponderados:

$$\text{Offspring Personality} = \begin{cases} 
\text{Parent Trait} & \text{Prob} = 80\% \quad (\text{Matching Parents}) \\
\text{Variant Mutation} & \text{Prob} = 10\% \quad (\text{Matching Parents}) \\
\text{Dominant Normal} & \text{Prob} = 40\% \quad (\text{Normal + Variant}) \\
\text{Recessive Variant} & \text{Prob} = 40\% \quad (\text{Normal + Variant}) \\
\text{Diluted Reversion} & \text{Prob} = 50\% \quad (\text{Aggressive + Pacifist})
\end{cases}$$

---

## 🐕 2. Tamaño de camada variable

A diferencia de vanilla (que produce 1 cachorro), **Better Dogs** calcula camadas dinámicas de 1 a 4 crías:

**Primer cachorro**: Garantizado (100%).
**Segundo cachorro**: Tirada del 20% (progreso `litter_two`).
**Tercer cachorro**: Tirada del 20% (progreso `litter_three`).
**Cuarto cachorro**: Tirada del 20% (progreso `litter_four`).

---

## 🧬 3. Endogamia y recuperación de linaje

* **Penalización por endogamia**: El cruce de lobos cercanamente emparentados marca al cachorro como `is_inbred: 1b`. Tienen un límite de tamaño máximo del 80% y emiten partículas de carne podrida (`bd_show_runt_particles`).
* **Cura con manzana dorada**: Alimentar al enano endogámico con una manzana dorada elimina las penalizaciones, otorga el progreso **Borrón y cuenta nueva (A Fresh Start)** (+100 XP) y fija `is_inbred: 0b`.
* **Exogamia**: Cruzar al enano endogámico con un lobo no emparentado produce un cachorro sano (progreso `outcross_runt`).

---

*Volver a [[Inicio|es_es-Home]] | Ver [[Personalidades de lobos e IA de combate|es_es-Wolf-Personalities]]*
