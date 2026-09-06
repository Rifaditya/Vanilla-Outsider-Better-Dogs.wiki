# Alimentação do chão e petiscos favoritos

*[[Início|pt_br-Home]] / Alimentação do chão e petiscos*

---

## 🥩 Resumo de alimentação e petiscos

| Parâmetro | Especificação |
| :--- | :--- |
| **Comer comida do chão** | Consumo automático de carne crua/assada (`bd_dogs_eat_raw_food`, `bd_dogs_eat_cooked_food`) |
| **Traço de recusa de comida** | 30% de chance em cães nascidos domesticados (`bd_refuse_ground_food_chance`) |
| **Semente do petisco favorito** | Determinada de forma única pelo UUID do lobo (`bd_favorite_treats`) |
| **Limite de interação para presentes** | **10 interações positivas** (`bd_gift_feed_threshold`) |
| **Tempo de espera de interação** | **100 ticks** (5 segundos) (`bd_gift_interaction_cooldown`) |

---

## 🍖 1. Rotas de comida no chão e autocura

Cães feridos buscam automaticamente por carne largada no chão:

* **Cura**: Comer carne restaura a saúde do cão (progresso `self_service`).
* **Traço de recusa**: Cães com este traço ignoram carne no chão e devem ser alimentados diretamente na mão.

---

## 🎁 2. Petiscos favoritos e presentes matinais

### Petiscos favoritos (`bd_favorite_treats`)
Cada lobo possui um petisco favorito oculto:
* **Efeito**: Alimentar com o petisco favorito cura totalmente o lobo, emite corações e aciona corridas de euforia (**Zoomies**)! 

### Presentes matinais
Lobos com muitas interações positivas (`bd_gift_feed_threshold`) trazem presentes ao amanhecer:
* **Presentes Agressivos**: Ossos (40%), Carne podre (35%), Flechas (15%).
* **Presentes Pacifistas**: Frutas vermelhas (30%), Sementes (25%), Flores (20%), Cogumelos (15%).

---

*Voltar para [[Início|pt_br-Home]] | Ver [[Reprodução, genética e tamanho da ninhada|pt_br-Breeding-and-Genetics]]*
