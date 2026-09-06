# Guía de progresos y logros

*[[Inicio|es_es-Home]] / Progresos*

---

## 🏆 Árbol de progresos de Ganadería

**Vanilla Outsider: Better Dogs** añade 13 progresos personalizados a la pestaña de Ganadería (Husbandry):

```
[Raíz de Ganadería]
  └── On Guard!
        ├── A Pack of Guardians
        └── On Patrol
  └── A Pack of Personalities
  └── Keep it in the family
        ├── Fresh Blood
        └── A Fresh Start
  └── Double Trouble
        ├── Triple Threat
        │     └── Puppy Rain
        └── Litter Legend
  └── Looking for a Home
  └── Self-Service
```

---

## 📜 Tabla completa de progresos

| Título del progreso | Marco | Icono | Requisitos y criterios de activación | Progreso padre |
| :--- | :---: | :---: | :--- | :--- |
| **¡En guardia! (On Guard!)** | Tarea (Task) | `minecraft:bone` | Pon a un lobo en Modo Guardia por primera vez con un hueso agachado. | Raíz de Ganadería |
| **Una manada de guardianes (A Pack of Guardians)** | Meta (Goal) | `minecraft:iron_sword` | Pon en guardia a un lobo de **cada personalidad** (Normal, Agresivo, Pacifista). | ¡En guardia! |
| **De patrulla (On Patrol)** | Meta (Goal) | `minecraft:shield` | Haz que tu perro guardián agresivo derrote a un monstruo en su patrulla. | ¡En guardia! |
| **Una manada de personalidades (A Pack of Personalities)** | Meta (Goal) | `minecraft:wolf_spawn_egg` | Domestica al menos un lobo de **cada tipo de personalidad**. | Raíz de Ganadería |
| **Todo queda en familia (Keep it in the family)** | Tarea (Task) | `minecraft:rotten_flesh` | Cría dos lobos emparentados y produce un enano endogámico. | Raíz de Ganadería |
| **Sangre fresca (Fresh Blood)** | Meta (Goal) | `minecraft:bone` | Cruza un enano endogámico con un lobo no emparentado para recuperar la línea. | Todo queda en familia |
| **Borrón y cuenta nueva (A Fresh Start)** | Desafío (Challenge) | `minecraft:golden_apple` | Cura a un enano endogámico con una manzana dorada. Recompensa: 100 XP. | Todo queda en familia |
| **Problema doble (Double Trouble)** | Tarea (Task) | `minecraft:wolf_spawn_egg` | Cría dos lobos y obtén una camada de **2 cachorros**. | Raíz de Ganadería |
| **Amenaza triple (Triple Threat)** | Meta (Goal) | `minecraft:wolf_spawn_egg` | Cría dos lobos y obtén una camada de **3 cachorros**. | Problema doble |
| **Lluvia de cachorros (Puppy Rain)** | Desafío (Challenge) | `minecraft:wolf_spawn_egg` | Cría dos lobos y obtén la camada máxima de **4 cachorros**. Recompensa: 100 XP. | Amenaza triple |
| **Leyenda de la camada (Litter Legend)** | Desafío (Challenge) | `minecraft:experience_bottle` | Obtén camadas de 2, 3 y 4 cachorros al menos una vez. Recompensa: 250 XP. | Problema doble |
| **Buscando un hogar (Looking for a Home)** | Tarea (Task) | `minecraft:paper` | Pon en adopción a un perro usando papel agachado. | Raíz de Ganadería |
| **Autoservicio (Self-Service)** | Tarea (Task) | `minecraft:cooked_beef` | Deja que un perro herido se cure comiendo carne del suelo. | Raíz de Ganadería |

---

## 🛠️ Criterios técnicos de activación

Los creadores de datapacks pueden usar estos disparadores:

* `betterdogs:tame_wolf_personality` — Se activa al domesticar un lobo.
* `betterdogs:guard_wolf_personality` — Se activa al entrar en Modo Guardia.
* `betterdogs:inbred_wolf` — Se activa al nacer un enano endogámico.
* `betterdogs:outcross_runt` — Se activa al cruzar un enano endogámico con un lobo sano.
* `betterdogs:cure_inbred` — Se activa al curar un lobo endogámico con manzana dorada.
* `betterdogs:wolf_litter` — Se activa al nacer cachorros pasando el número de crías.
* `betterdogs:put_up_for_adoption` — Se activa al poner un perro en adopción con papel.
* `betterdogs:on_patrol` — Se activa cuando un guardia agresivo vence a un monstruo.
* `betterdogs:self_service` — Se activa cuando un perro se cura comiendo del suelo.

---

*Volver a [[Inicio|es_es-Home]]*
