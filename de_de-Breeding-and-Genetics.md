# Zucht, Genetik & Wurfgrößen

*[[Startseite|de_de-Home]] / Zucht & Genetik*

---

## 🧬 Übersicht des Genetiksystems

| Parameter | Spezifikation |
| :--- | :--- |
| **Maximale Wurfgröße** | Bis zu **4 Welpen** (`bd_wolf_litter_max_size`) |
| **Chance auf extra Welpen** | **20%** pro zusätzlichem Welpen (`bd_wolf_litter_extra_chance`) |
| **Vererbung gleicher Eltern** | **80%** Chance, das exakte Merkmal zu erben (`bd_breed_same_chance`) |
| **Mutation gleicher Eltern** | **10%** Mutationschance auf eine Variante (`bd_breed_same_other_chance`) |
| **Dominante Normal-Vererbung** | **40%** Normal-Chance bei gemischten Eltern (`bd_breed_mixed_dominant_chance`) |
| **Rezessive Varianten-Vererbung** | **40%** Varianten-Chance bei gemischten Eltern (`bd_breed_mixed_recessive_chance`) |
| **Verdünnte Reversion zu Normal** | **50%** bei Zucht von Aggressiv + Pazifist (`bd_breed_diluted_normal_chance`) |
| **Körper-Skalierungsbereich** | **70%** (`bd_wolf_min_scale_percent`) bis **145%** (`bd_wolf_max_scale_percent`) |
| **Heilung von Inzucht** | Goldener Apfel (`minecraft:golden_apple`) (`bd_enable_inbred_curing`) |

---

## 🎲 1. Genetische Vererbungswahrscheinlichkeiten

Werden zwei gezähmte Wölfe mit Fleisch gepaart, wird die Persönlichkeit des Welpen durch dynamische Berechnungen ermittelt:

$$\text{Offspring Personality} = \begin{cases} 
\text{Parent Trait} & \text{Prob} = 80\% \quad (\text{Matching Parents}) \\
\text{Variant Mutation} & \text{Prob} = 10\% \quad (\text{Matching Parents}) \\
\text{Dominant Normal} & \text{Prob} = 40\% \quad (\text{Normal + Variant}) \\
\text{Recessive Variant} & \text{Prob} = 40\% \quad (\text{Normal + Variant}) \\
\text{Diluted Reversion} & \text{Prob} = 50\% \quad (\text{Aggressive + Pacifist})
\end{cases}$$

---

## 🐕 2. Variable Wurfgrößen

Anders als in Vanilla (immer 1 Welpe) berechnet **Better Dogs** dynamische Wurfgrößen von 1 bis 4 Welpen:

**Erster Welpe**: Garantiert (100%).
**Zweiter Welpe**: 20% Chance (Fortschritt `litter_two`).
**Dritter Welpe**: 20% Chance (Fortschritt `litter_three`).
**Vierter Welpe**: 20% Chance (Fortschritt `litter_four`).

---

## 🧬 3. Inzucht & Wiederherstellung der Linie

* **Inzucht-Kümmerling-Strafe**: Die Kreuzung eng verwandter Wölfe markiert Nachkommen als `is_inbred: 1b`. Sie sind auf max. 80% Größe begrenzt und stoßen Verrottetes-Fleisch-Partikel aus (`bd_show_runt_particles`).
* **Heilung durch Goldenen Apfel**: Füttern eines Goldenen Apfels heilt den Kümmerling, verleiht **Ein Neuanfang (A Fresh Start)** (+100 XP) und setzt `is_inbred: 0b`.
* **Auswilderung**: Die Zucht eines Inzucht-Kümmerlings mit einem unverwandten Wolf bringt einen gesunden Welpen hervor (Fortschritt `outcross_runt`).

---

*Zurück zu [[Startseite|de_de-Home]] | Siehe [[Wolf-Persönlichkeiten & Kampf-KI|de_de-Wolf-Personalities]]*
