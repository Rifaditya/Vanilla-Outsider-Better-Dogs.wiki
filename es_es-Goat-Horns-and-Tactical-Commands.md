# Cuernos de cabra y órdenes tácticas de manada

*[[Inicio|es_es-Home]] / Cuernos de cabra y táctica*

---

## 📯 Resumen de comandos con cuerno de cabra

| Parámetro | Especificación |
| :--- | :--- |
| **Objeto utilizado** | Cuerno de cabra vanilla (`minecraft:goat_horn`) |
| **Alcance efectivo de órdenes** | **64 bloques** (`bd_horn_command_range`) |
| **Tiempo límite de ruta** | **400 ticks** (20 segundos) (`bd_horn_pathing_timeout`) |
| **Duración del cambio táctico** | **600 ticks** (30 segundos) (`bd_horn_override_duration`) |
| **Entidades afectadas** | Lobos domesticados del jugador dentro del rango |

---

## 🎵 1. Tipos de cuerno y órdenes tácticas

Hacer sonar un cuerno de cabra emite órdenes a todos los lobos en un radio de 64 bloques:

| Tipo de cuerno | Orden táctica | Efecto en la conducta |
| :--- | :--- | :--- |
| **Cuerno de meditación (Ponder)** | **Establecer puestos de guardia** | Ordena a los lobos cercanos entrar en Modo Guardia en su posición actual. |
| **Cuerno de canto (Sing)** | **Anulación táctica** | Ordena a los lobos agresivos adoptar reglas pacifistas durante 30 segundos (`bd_horn_override_duration`). |
| **Cuerno de llamada (Seek / Call)** | **Retirar la manada** | Llama de vuelta a los lobos que persiguen enemigos hacia la posición del jugador. |

---

## ⏱️ 2. Tiempos límite de ruta y anulación

* **Límite de navegación**: Los lobos intentan alcanzar el sonido durante un máximo de **400 ticks (20s)** (`bd_horn_pathing_timeout`), deteniéndose si hay lava o precipicios.
* **Duración táctica**: La regla pacifista temporal dura **600 ticks (30s)** (`bd_horn_override_duration`) antes de volver a su personalidad nativa.

---

*Volver a [[Inicio|es_es-Home]] | Ver [[Modo Guardia y patrullas de centinelas|es_es-Guard-Mode-and-Sentinels]]*
