# Modo de Guarda e patrulhas de sentinelas

*[[Início|pt_br-Home]] / Modo de Guarda e Sentinelas*

---

## 🛡️ Resumo do sistema de guarda

| Característica | Especificação |
| :--- | :--- |
| **Gatilho de ativação** | Agachar (Shift) + Clique com botão direito com um **Osso** (`minecraft:bone`) no lobo domesticado |
| **Estado necessário** | Lobo domesticado pertencente ao jogador |
| **Raio de patrulha agressivo** | **12 blocos** (`bd_guard_patrol_range_aggressive`) |
| **Raio de patrulha normal** | **0 blocos** (Posto fixo estacionário) (`bd_guard_patrol_range_normal`) |
| **Raio de patrulha pacifista** | **3 blocos** (`bd_guard_patrol_range_pacifist`) |
| **Bônus especial pacifista** | Aura de Regeneração I e Resistência I para o dono em até 3 blocos (`bd_pacifist_guard_buffs`) |
| **Indicadores de partículas** | Partículas de alarme de guarda (`off`, `low`, `medium`, `high`) |
| **Progressos associados** | **Em guarda! (On Guard!)** & **Uma alcatéia de guardiões (A Pack of Guardians)** |

---

## 📐 1. Raios de patrulha e IA de sentinela

Quando o Modo de Guarda é ativado, a posição atual do lobo é gravada como seu **Posto de âncora de guarda** `(guard_x, guard_y, guard_z)`. A IA do lobo alterna do acompanhamento para o patrulhamento:

```
        Patrulha Agressiva (12 Blocos)
      ┌─────────────────────────────────────┐
      │   . . . . . . . . . . . . . . . .   │
      │   . . . . . . . . . . . . . . . .   │
      │   . . . . . ┌─────────┐ . . . . .   │
      │   . . . . . │ Pacifista (3 Bl)│ . . . . .   │
      │   . . . . . │  [POSTO]│ . . . . .   │
      │   . . . . . └─────────┘ . . . . .   │
      │   . . . . . . . . . . . . . . . .   │
      └─────────────────────────────────────┘
```

### Mecânicas de patrulha por personalidade
1. **Guarda Agressivo**: Patrulha em um raio de 12 blocos. Ataca qualquer monstro hostil que invada a área. Abater um inimigo desbloqueia **Em patrulha (On Patrol)**.
2. **Guarda Normal**: Fica rigorosamente no posto (0 blocos de movimento livre). Defende a posição contra ameaças que se aproximam.
3. **Guarda Pacifista**: Anda em até 3 blocos do posto. A cada segundo (20 ticks), emite uma aura de **Regeneração I** e **Resistência I** para o dono.

---

## 🔀 2. Comandos de estado e ativação

* **Ativação manual**: Agachar + Clique direito com um osso.
* **Ativação por chifre de cabra**: Tocar um **Chifre de reflexão (Ponder Horn)** em até 64 blocos comanda todos os lobos que o seguem a assumir Modo de Guarda no local.
* **Desativação**: Agachar e clicar novamente com um osso encerra o Modo de Guarda e faz o lobo voltar a segui-lo.

---

*Voltar para [[Início|pt_br-Home]] | Ver [[Personalidades dos lobos e IA de combate|pt_br-Wolf-Personalities]]*
