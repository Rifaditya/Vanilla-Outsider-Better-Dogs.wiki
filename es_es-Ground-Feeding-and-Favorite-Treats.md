# Alimentación del suelo y golosinas favoritas

*[[Inicio|es_es-Home]] / Alimentación del suelo y golosinas*

---

## 🥩 Resumen de alimentación y golosinas

| Parámetro | Especificación |
| :--- | :--- |
| **Consumo de comida del suelo** | Consumo automático de carne cruda/cocinada (`bd_dogs_eat_raw_food`, `bd_dogs_eat_cooked_food`) |
| **Rasgo de rechazo de comida** | 30% de probabilidad en perros nacidos domesticados (`bd_refuse_ground_food_chance`) |
| **Semilla de golosina favorita** | Semilla determinada por el UUID del lobo (`bd_favorite_treats`) |
| **Umbral de interacciones para regalos** | **10 interacciones positivas** (`bd_gift_feed_threshold`) |
| **Tiempo de espera entre interacciones** | **100 ticks** (5 segundos) (`bd_gift_interaction_cooldown`) |

---

## 🍖 1. Rutas de comida en el suelo y autocuración

Los perros domesticados heridos buscan automáticamente carne caída en el suelo:

* **Curación**: Comer carne del suelo restaura salud y emite partículas de corazón (progreso `self_service`).
* **Rasgo de rechazo**: Los perros con este rasgo ignoran la comida del suelo y requieren alimentación directa a mano.

---

## 🎁 2. Golosinas favoritas y regalos matutinos

### Golosinas favoritas (`bd_favorite_treats`)
Cada lobo tiene una golosina favorita única y oculta:
* **Efecto**: Alimentarlo con su golosina favorita provoca una curación completa instantánea, partículas de corazón y ¡carreras de felicidad (**Zoomies**)! 

### Regalos matutinos
Los lobos con alta afinidad (`bd_gift_feed_threshold`) traen regalos al amanecer:
* **Regalos Agresivos**: Huesos (40%), Carne podrida (35%), Flechas (15%).
* **Regalos Pacifistas**: Bayas dulces (30%), Semillas (25%), Flores (20%), Hongos (15%).

---

*Volver a [[Inicio|es_es-Home]] | Ver [[Cría, genética y tamaño de camada|es_es-Breeding-and-Genetics]]*
