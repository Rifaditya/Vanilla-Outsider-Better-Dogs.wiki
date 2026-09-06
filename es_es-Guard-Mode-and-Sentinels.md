# Modo Guardia y patrullas de centinelas

*[[Inicio|es_es-Home]] / Modo Guardia y Centinelas*

---

## 🛡️ Resumen del sistema de guardia

| Parámetro | Especificación |
| :--- | :--- |
| **Activación** | Agacharse (Shift) + Clic derecho con un **Hueso** (`minecraft:bone`) en un lobo domesticado |
| **Estado requerido** | Lobo domesticado perteneciente al jugador |
| **Radio de patrulla agresivo** | **12 bloques** (`bd_guard_patrol_range_aggressive`) |
| **Radio de patrulla normal** | **0 bloques** (Puesto estacionario) (`bd_guard_patrol_range_normal`) |
| **Radio de patrulla pacifista** | **3 bloques** (`bd_guard_patrol_range_pacifist`) |
| **Efecto especial pacifista** | Aura de Regeneración I y Resistencia I al dueño a menos de 3 bloques (`bd_pacifist_guard_buffs`) |
| **Indicadores de partículas** | Partículas de alarma de guardia (`off`, `low`, `medium`, `high`) |
| **Progresos asociados** | **¡En guardia! (On Guard!)** y **Una manada de guardianes (A Pack of Guardians)** |

---

## 📐 1. Radios de patrulla e IA de centinela

Al activar el Modo Guardia, la posición actual del lobo se guarda como su **Puesto de anclaje de guardia** `(guard_x, guard_y, guard_z)`. Su IA cambia del seguimiento al patrullaje:

```
        Patrulla Agresiva (12 Bloques)
      ┌─────────────────────────────────────┐
      │   . . . . . . . . . . . . . . . .   │
      │   . . . . . . . . . . . . . . . .   │
      │   . . . . . ┌─────────┐ . . . . .   │
      │   . . . . . │ Pacifista (3 Bl)│ . . . . .   │
      │   . . . . . │  [POSTE]│ . . . . .   │
      │   . . . . . └─────────┘ . . . . .   │
      │   . . . . . . . . . . . . . . . .   │
      └─────────────────────────────────────┘
```

### Mecánicas de patrulla según personalidad
1. **Guardia Agresivo**: Patrulla en un radio de 12 bloques. Ataca a cualquier monstruo hostil que entre al área. Derrotar a un enemigo otorga el progreso **De patrulla (On Patrol)**.
2. **Guardia Normal**: Permanece fijo en el puesto (0 bloques de merodeo). Defiende la posición frente a amenazas cercanas.
3. **Guardia Pacifista**: Merodea a 3 bloques del puesto. Cada segundo (20 ticks) emite un aura relajante que otorga **Regeneración I** y **Resistencia I** a su dueño.

---

## 🔀 2. Comandos de estado y activación

* **Activación manual**: Agacharse + Clic derecho con un hueso.
* **Activación con cuerno de cabra**: Tocar un **Cuerno de meditación (Ponder Horn)** a menos de 64 bloques ordena a los lobos que te siguen entrar en Modo Guardia en su ubicación actual.
* **Desactivación**: Agacharse y hacer clic derecho nuevamente con un hueso devuelve al lobo a su estado normal de seguimiento.

---

*Volver a [[Inicio|es_es-Home]] | Ver [[Personalidades de lobos e IA de combate|es_es-Wolf-Personalities]]*
