# Chifres de cabra e comandos táticos de alcatéia

*[[Início|pt_br-Home]] / Chifres de cabra e tática*

---

## 📯 Resumo do sistema de comando por chifre

| Parâmetro | Especificação |
| :--- | :--- |
| **Item utilizado** | Chifre de cabra vanilla (`minecraft:goat_horn`) |
| **Alcance efetivo de comando** | **64 blocos** (`bd_horn_command_range`) |
| **Limite de tempo de rota** | **400 ticks** (20 segundos) (`bd_horn_pathing_timeout`) |
| **Duração da substituição tática** | **600 ticks** (30 segundos) (`bd_horn_override_duration`) |
| **Entidades afetadas** | Lobos domesticados do jogador dentro do alcance |

---

## 🎵 1. Tipos de chifre e ordens táticas

Tocar um chifre de cabra transmite ordens táticas aos lobos em um raio de 64 blocos:

| Tipo de chifre | Ordem tática | Efeito no comportamento |
| :--- | :--- | :--- |
| **Chifre de reflexão (Ponder)** | **Fixar postos de guarda** | Ordena a todos os lobos entrar no Modo de Guarda no local onde estão. |
| **Chifre de canto (Sing)** | **Cautela tática** | Ordena aos lobos agressivos adotarem regras pacifistas por 30 segundos (`bd_horn_override_duration`). |
| **Chifre de chamado (Seek / Call)** | **Recolher a alcatéia** | Chama os lobos em perseguição de volta para perto do jogador. |

---

## ⏱️ 2. Limites de rota e duração

* **Limite de rota**: Lobos tentam alcançar o chamado por até **400 ticks (20s)** (`bd_horn_pathing_timeout`), parando se houver lava ou quedas.
* **Duração tática**: O modo temporário dura **600 ticks (30s)** (`bd_horn_override_duration`) antes de retornar à personalidade normal.

---

*Voltar para [[Início|pt_br-Home]] | Ver [[Modo de Guarda e patrulhas de sentinelas|pt_br-Guard-Mode-and-Sentinels]]*
