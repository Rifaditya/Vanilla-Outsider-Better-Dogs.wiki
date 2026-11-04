# Guia de HUD e diagnósticos

*[[Início|pt_br-Home]] / HUD e diagnósticos*

---

## 🔍 Integração de HUD com Jade (WTHIT)

**Vanilla Outsider: Better Dogs** incorpora um plugin para **Jade (WTHIT)** (`BetterDogsJadePlugin`) que exibe diagnósticos ao olhar para um lobo:

```
┌──────────────────────────────────────────────┐
│  Lobo [Agressivo]                           │
│  Vida: ❤❤❤❤❤❤❤❤❤❤ (20/20)               │
│  Petisco favorito: Costeleta de porco assada             │
│  Status: Em guarda (Posto: 12, 64, -145)      │
└──────────────────────────────────────────────┘
```

### Componente do HUD

| Componente do HUD | Chave de localização | Descrição |
| :--- | :--- | :--- |
| **Distintivo de traço** | `config.jade.plugin_vanilla-outsider-better-dogs.wolf_info` | Exibe a personalidade ativa (Normal, Agressivo, Pacifista). |
| **Aviso de consanguinidade** | `betterdogs.jade.inbred` | Exibe aviso caso o lobo sofra de penalidades genéticas. |
| **Petisco favorito** | `betterdogs.jade.treat` | Exibe o item descoberto como petisco favorito do lobo. |
| **Barra dinâmica de vida** | `config.jade.plugin_vanilla-outsider-better-dogs.wolf_health` | Renderiza barra de vida exata calculando bônus de personalidade. |

---

## ✨ Partículas visuais e densidades de alarme

### 1. Partículas de alarme de guarda (`guardParticleDensity`)
Lobos em guarda emitem partículas de alarme discretas:
* **Modos**: `off`, `low`, `medium` (padrão), `high`.
* **Configuração**: Definido na GUI ou em `config/betterdogs.json`.

### 2. Partículas de raquítico (`bd_show_runt_particles`)
* **Comportamento**: Se ativo (`/gamerule betterdogs:bd_show_runt_particles true`), emitem partículas de carne podre.

---

## 🛠️ Vara de depuração e administração

Com depuração ativa (`/gamerule betterdogs:bd_debugging true`), administradores ganham atalhos:

### Atalhos da vara de depuração (Debug Stick)
* **Ciclo de personalidade**: Clique direito com o Debug Stick alterna a personalidade (`NORMAL` -> `AGGRESSIVE` -> `PACIFIST`).
* **Ciclo de tamanho**: Shift + Clique direito com o Debug Stick alterna a escala de renderização física.
---

## 📋 Diagnósticos de Console e Aviso do NeoForge

* Veja a explicação completa sobre o aviso seguro do console NeoForge em [[Compatibilidade de Versões|pt_br-Version-Compatibility]].

---
*Voltar para [[Início|pt_br-Home]]*
