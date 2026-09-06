# Montura de perros y transporte en vehículos

*[[Inicio|es_es-Home]] / Montura y vehículos*

---

## 🚣 Resumen de embarque en vehículos

| Parámetro | Especificación |
| :--- | :--- |
| **Herramientas de comando** | Palo (`minecraft:stick`), Vara de blaze (`minecraft:blaze_rod`), Vara de brisa (`minecraft:breeze_rod`) o `#vanilla-outsider-better-dogs:command_items` |
| **Gesto de selección** | Agacharse (Shift) + Clic derecho en el perro con una herramienta |
| **Gesto de embarque** | Agacharse (Shift) + Clic derecho en el vehículo (Bote, Vagoneta, Caballo) o asiento (Escaleras) |
| **Gesto de desmontar** | Agacharse (Shift) + Clic derecho en el perro montado |
| **Objeto de guardia reservado** | Hueso (`minecraft:bone`) — *Reservado estrictamente para el Modo Guardia (`bd_guard_mode`)* |
| **Montura sin restricciones** | `betterdogs:bd_allow_unrestricted_dog_riding` (Predeterminado: `false`) |

---

## 🚗 1. Sistema de embarque de transporte

Ordenar a los perros subir o bajar de vehículos es un proceso de 2 pasos:

1. **Selección**: Agáchate y haz clic derecho en un perro domesticado con una herramienta (`"Selected [Nombre]"`).
2. **Embarque**: Agáchate y haz clic derecho en el vehículo o escalera a menos de 12 bloques (`"[Nombre] commanded to board [Vehículo]"`).
3. **Desmontar**: Agáchate y haz clic derecho con la herramienta en un perro montado (`"[Nombre] dismounted"`).
4. **Ocupación**: Si el vehículo está lleno, se muestra `"That seat is already occupied."`.

> [!IMPORTANT]
> **Salvaguarda de reserva del hueso**: El hueso (`minecraft:bone`) se utiliza estrictamente para alternar el **Modo Guardia** (`bd_guard_mode`), excluyéndose del sistema de vehículos para evitar conflictos.

---

## ⚡ 2. Compatibilidad con Litematica

* Litematica usa el palo (`minecraft:stick`) como su herramienta de selección predeterminada, interceptando los clics derechos del cliente.
* **Solución**: Usa una **Vara de blaze** o **Vara de brisa** como herramienta de comando, las cuales ignoran la intercepción de Litematica.

---

## ⚙️ 3. Regla de montura sin restricciones (`bd_allow_unrestricted_dog_riding`)

Por defecto, los perros solo montan vehículos estándar (Botes, Vagonetas, Caballos, Escaleras). Activar `/gamerule betterdogs:bd_allow_unrestricted_dog_riding true` permite ordenarles montar en cualquier entidad!

---

*Volver a [[Inicio|es_es-Home]] | Ver [[Sistema de adopción|es_es-Adoption-System]]*
