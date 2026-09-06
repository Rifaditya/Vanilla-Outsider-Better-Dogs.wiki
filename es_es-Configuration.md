# Guía de configuración e integración GUI

*[[Inicio|es_es-Home]] / Configuración y GUI*

---

## ⚙️ Arquitectura de configuración y autoridad del servidor

**Vanilla Outsider: Better Dogs** utiliza un modelo de configuración de dos niveles que garantiza la sincronización total y la autoridad del servidor:

```
┌─────────────────────────────────────────────────────────┐
│                    Archivo de configuración global      │
│                      (config/betterdogs.json)           │
│         Define valores SOLO para NUEVOS mundos      │
└────────────────────────────┬────────────────────────────┘
                             │ (Inicialización al crear mundo)
                             ▼
┌─────────────────────────────────────────────────────────┐
│                     GameRules del mundo activo          │
│                          (betterdogs:bd_*)              │
│     Autoridad del servidor para mundos existentes   │
└─────────────────────────────────────────────────────────┘
```

> [!WARNING]
> **Advertencia sobre la configuración global**: Modificar `config/betterdogs.json` en disco o mediante la GUI del menú principal **solo establece valores para los nuevos mundos que se creen**. Para cambiar ajustes en partidas existentes, use `/gamerule betterdogs:<regla> <valor>`.

---

## 🎨 Integración con GUI de cliente (ModMenu y YACL v3)

**Better Dogs** incluye soporte de GUI opcional mediante **ModMenu** y **YetAnotherConfigLib v3 (YACL)**:

### 1. Integración con ModMenu
Acceda a la configuración directamente desde la lista de ModMenu seleccionando **Vanilla Outsider: Better Dogs** y haciendo clic en **Configurar**.

### 2. Categorías en la GUI de YACL
La interfaz se organiza en categorías claras:

* **Opciones generales**: Mejoras de velocidad, ansiedad por tormentas, protección contra caídas y evasión de creepers.
* **Personalidades de lobos**: Ajustes de salud, velocidad, daño y distancias para Agresivo, Pacifista y Normal.
* **Genética y cría**: Probabilidades de herencia, mutación y curación de endogamia.
* **Territorialidad salvaje**: Tamaños de manada, matrices de disputas y radios de búsqueda.
* **Regalos y recompensas**: Umbrales de interacción y tiempos de recarga de regalos.
* **Visuales y rendimiento**: Densidades de partículas de guardia y partículas de enanos.

---

## 🛡️ Seguridad contra caídas en servidores dedicados

Todos los elementos GUI están protegidos bajo puntos de entrada de cliente. **Better Dogs** se ejecuta en servidores dedicados sin ModMenu ni YACL **sin provocar jamás caídas de carga de clases**.

---

*Volver a [[Inicio|es_es-Home]]*
