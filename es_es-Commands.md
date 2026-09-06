# Referencia de la suite de comandos Brigadier

*[[Inicio|es_es-Home]] / Comandos*

---

## 💻 Suite de comandos Brigadier y sintaxis

Los administradores del servidor (Nivel de permiso 2 / `LEVEL_GAMEMASTERS`) pueden gestionar reglas y probar escenarios con comandos nativos:

### 1. Administración dinámica de GameRules (`/gamerule`)
Las opciones del servidor se pueden actualizar dinámicamente en cualquier momento mediante `/gamerule`:

```
/gamerule betterdogs:bd_friendly_fire_protection false
/gamerule betterdogs:bd_wolf_min_scale_percent 80
/gamerule betterdogs:bd_debugging true
```

### 2. Árbol de comandos de depuración integrado (`/betterdogs`)

El árbol `/betterdogs` ofrece herramientas avanzadas de depuración de IA. Los subcomandos requieren activar `/gamerule betterdogs:bd_debugging true`:

```
/betterdogs debug personality <targets> <type>
/betterdogs debug action <targets> <actionType> [secondaryTarget]
/betterdogs debug territory
```

* **`/betterdogs debug personality <targets> <normal|aggressive|pacifist>`**: Fuerza dinámicamente el rasgo de personalidad de los lobos seleccionados.
* **`/betterdogs debug action <targets> <actionType> [secondaryTarget]`**: Obliga a los lobos seleccionados a realizar acciones sociales inmediatas (`howl`, `zoomies`, `beg`, `fetch`).
* **`/betterdogs debug territory`**: Genera un escenario de disputa territorial entre manadas salvajes alrededor del jugador.

---

*Volver a [[Inicio|es_es-Home]] | Ver [[Referencia de GameRules con espacio de nombres|es_es-GameRules]]*
