# Compatibilidad de versiones y política de ciclo de vida

*[[Inicio|es_es-Home]] / Compatibilidad de versiones*

---

## 🗺️ Matriz de compatibilidad de versiones de Minecraft

**Vanilla Outsider: Better Dogs** sigue la ley arquitectónica de **1 Jar 1 Version (Un JAR por versión)**. Se compilan y etiquetan ejecutables específicos para cada versión de lanzamiento de Minecraft:

| Versión de Minecraft | Etiqueta de lanzamiento | Versión de Java | Loom y herramientas | Estado de soporte | Guía de destino |
| :--- | :--- | :---: | :--- | :---: | :--- |
| **MC 1.20.1** | `1.0.70+1.20.1` | Java 17 | Loom 1.10.2 / Mojang Mappings | 🟢 Lanzamiento activo | [[Guía de MC 1.20.1|Minecraft-1.20.1-Guide]] |
| **MC 1.21.1** | `1.0.70+1.21.1` | Java 21 | Loom 1.10.2 / Mojang Mappings | 🟢 Lanzamiento activo | [[Guía de MC 1.21.1|Minecraft-1.21.1-Guide]] |
| **MC 1.21.11** | `1.0.73+1.21.11` | Java 21 | Loom-Remap 1.15-SNAPSHOT | 🟢 Lanzamiento activo | [[Guía de MC 1.21.11|Minecraft-1.21.11-Guide]] |
| **MC 26.1.2** | `4.24.1+26.1.2` | Java 25 | Loom 1.15+ / Gradle 9.3+ | 🟢 Lanzamiento activo | [[Guía de MC 26.1.2|Minecraft-26.1.2-Guide]] |
| **MC 26.2** | `4.24.8+26.2` | Java 25 | Loom 1.15+ / Gradle 9.3+ | 🟢 Objetivo principal | [[Guía de MC 26.2|Minecraft-26.2-Guide]] |
| **MC 26.3** | `4.24.8+26.3` | Java 25 | Loom 1.15+ / Gradle 9.3+ | 🟢 Compilación de instantánea | [[Guía de MC 26.3|Minecraft-26.3-Guide]] |

---

## 📜 Historial de versiones y migración a 26.x

### Orígenes (MC 1.21.11)
**Better Dogs** nació originalmente durante la era Minecraft 1.21.x. Las primeras versiones establecieron el concepto fundamental: otorgar a los lobos de vanilla personalidades únicas (Agresivo, Pacifista, Normal) y escalas de tamaño sin introducir objetos ni entidades ajenas a vanilla.

### La era de modernización 26.x
1. **Protector sin dependencias (Zero-Dependency Guard)**: `ModVersionGuard` se integró a través de DasikLibrary para proteger los servidores contra caídas por discrepancia en el cargador de clases.
2. **Sintaxis moderna de identificadores**: Todos los identificadores migraron a `Identifier.fromNamespaceAndPath("vanilla-outsider-better-dogs", path)`.
3. **Límites de dependencia abiertos**: `fabric.mod.json` utiliza límites inferiores abiertos (`"minecraft": ">=26.2-"`), lo que evita bloqueos rígidos del lanzador.

---

## ⏳ Política de ciclo de vida y desuso

1. **Objetivo principal (MC 26.2)**: Recibe todas las nuevas características, optimizaciones de IA y correcciones inmediatas.
2. **Seguimiento de instantáneas (MC 26.3)**: Sigue los cambios en la API de Mojang para garantizar compatibilidad el día de lanzamiento.
3. **Compilaciones de mantenimiento (MC 26.1.2)**: Recibe correcciones críticas de errores transferidas desde la línea principal.

## 🌍 Compatibilidad con mundos existentes y modificaciones en partida

**Vanilla Outsider: Better Dogs** es 100% compatible con versiones anteriores y completamente seguro de **agregar o eliminar** a mitad de la partida en cualquier mundo existente.

### ¿Qué sucede al agregarlo a mitad de la partida?
* **Cero pérdida de datos**: Los lobos existentes permanecen domesticados con sus dueños. Se preservan sus nombres personalizados, salud, tinte de collar y equipo.
* **Inicialización automática**: La API Fabric Data Attachment inicializa los datos sin reiniciar la entidad ni perder salud.
* **Asignación predeterminada**: Los lobos existentes adoptan la personalidad `NORMAL` y tamaño corporal estándar.
* **Desbloqueo inmediato de características**:
  * **Modo Guardia**: Agacharse + Clic derecho con hueso para asignar puestos de guardia.
  * **Golosinas favoritas**: Curación completa y efectos al alimentarlos con su golosina favorita.
  * **Comandos de cuerno de cabra**: Respuestas tácticas a llamadas de cuerno.
  * **Sistema de adopción**: Agacharse + Clic derecho con papel para transferir a otro jugador.
  * **Desmontar vehículos**: Agacharse + Clic derecho con palo o vara para desmontar de botes o vagonetas.
  * **Cría**: Las nuevas crías adoptan la genética completa y camadas dinámicas (1 a 4 cachorros).

### ¿Qué sucede al eliminarlo a mitad de la partida (desinstalación)?
* **Desinstalación 100% segura**: Eliminar el mod **nunca** dañará mundos ni provocará fallos por registros faltantes.
* **Sin saturación de registros**: No añade tipos de entidades ni bloques personalizados, basándose exclusivamente en el `Wolf` de vanilla y objetos estándar.
* **Reversión a la conducta de vanilla**: Los lobos vuelven perfectamente a la IA básica de vanilla manteniendo sus dueños, nombres y colores.
---

## ❓ Preguntas Frecuentes: Advertencia de Consola en NeoForge

### Aviso: "Identified an attempt to add synced data to a foreign entity"

#### 1. ¿Cómo aparece en los registros?
Al iniciar Better Dogs con NeoForge (MC 1.20.1, 1.21.1 y 1.21.11), la consola muestra:
```text
[modloading-sync-worker/WARN]: Identified an attempt to add synced data to a foreign entity: this is highly discouraged.
Entity class: net.minecraft.world.entity.animal.wolf.Wolf
Mixins into entity class: net.vanillaoutsider.betterdogs.mixin.WolfMixin
Modders should use syncable data attachments instead, as they do not suffer from potential ID mismatches.
```

#### 2. ¿Es esto un error o un fallo del juego?
**No. Este mensaje es 100% inofensivo.**
* Es un aviso informativo de nivel **`WARN`** impreso **una sola vez** al arrancar.
* **No** causa cuelgues, pérdida de rendimiento, desincronización multijugador ni corrupción de partidas guardadas.

#### 3. ¿Por qué aparece esta advertencia?
Better Dogs sincroniza dos estados visuales del lobo:
1. `isSubdued` — Muestra la postura sumisa de juego cuando un lobo adulto es derrotado en un juego por un cachorro.
2. `isSpectatorWagging` — Hace que el lobo mueva la cola al detectar jugadores en modo Espectador.

Better Dogs emplea el sistema estándar de Minecraft **`SynchedEntityData`**, el mismo que usa el juego vanilla para collares, salud y estado sentado. NeoForge aconseja usar su propio sistema Data Attachments al modificar mobs vanilla, emitiendo este aviso.

#### 4. ¿Por qué Better Dogs utiliza el sistema vanilla?
* **Compatibilidad Multi-Loader Universal**: Desarrollado con una base común `:common` para Fabric y NeoForge. Fabric no cuenta con el sistema Data Attachments de NeoForge.
* **Sin librerías puente pesadas**: No requiere dependencias de terceros voluminosas (como Architectury API).
* **Comportamiento idéntico y seguro**: Garantiza el mismo funcionamiento impecable en ambos cargadores con protecciones try-catch.

---
*Volver a [[Inicio|es_es-Home]]*
