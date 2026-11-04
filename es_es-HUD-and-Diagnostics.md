# Guía de HUD y diagnósticos

*[[Inicio|es_es-Home]] / HUD y diagnósticos*

---

## 🔍 Integración con la interfaz de Jade (WTHIT)

**Vanilla Outsider: Better Dogs** incluye un plugin nativo para **Jade (WTHIT)** (`BetterDogsJadePlugin`) que muestra diagnósticos en vivo al mirar a un lobo:

```
┌──────────────────────────────────────────────┐
│  Lobo [Agresivo]                           │
│  Salud: ❤❤❤❤❤❤❤❤❤❤ (20/20)               │
│  Golosina favorita: Chuleta de cerdo cocinada             │
│  Estado: En guardia (Puesto: 12, 64, -145)      │
└──────────────────────────────────────────────┘
```

### Componente de HUD

| Componente de HUD | Clave de localización | Descripción |
| :--- | :--- | :--- |
| **Insignia de personalidad** | `config.jade.plugin_vanilla-outsider-better-dogs.wolf_info` | Muestra el rasgo activo (Normal, Agresivo, Pacifista). |
| **Aviso de endogamia** | `betterdogs.jade.inbred` | Muestra una insignia de advertencia si sufre penalizaciones de endogamia. |
| **Golosina favorita** | `betterdogs.jade.treat` | Muestra la golosina favorita descubierta para el lobo. |
| **Barra de salud dinámica** | `config.jade.plugin_vanilla-outsider-better-dogs.wolf_health` | Renderiza la barra de salud exacta considerando bonificaciones de HP. |

---

## ✨ Partículas visuales y densidades de alarma

### 1. Partículas de guardia (`guardParticleDensity`)
Los lobos en guardia emiten sutiles partículas de alarma:
* **Modos**: `off`, `low`, `medium` (predeterminado), `high`.
* **Configuración**: En el menú de configuración GUI o en `config/betterdogs.json`.

### 2. Partículas de endogamia (`bd_show_runt_particles`)
* **Comportamiento**: Si está activado (`/gamerule betterdogs:bd_show_runt_particles true`), emiten partículas de carne podrida.

---

## 🛠️ Palo de depuración y administración

Con la depuración activa (`/gamerule betterdogs:bd_debugging true`), los administradores disponen de atajos:

### Atajos con el palo de depuración (Debug Stick)
* **Alternar personalidad**: Clic derecho con el palo de depuración alterna la personalidad (`NORMAL` -> `AGGRESSIVE` -> `PACIFIST`).
* **Alternar escala**: Shift + Clic derecho con el palo de depuración alterna la escala de renderizado físico.
---

## 📋 Diagnósticos de Consola y Aviso de NeoForge

* Consulte [[Compatibilidad de Versiones|es_es-Version-Compatibility]] para ver la explicación completa sobre el aviso seguro de NeoForge.

---
*Volver a [[Inicio|es_es-Home]]*
