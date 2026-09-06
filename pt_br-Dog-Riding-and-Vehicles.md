# Montaria de cães e transporte de veículos

*[[Início|pt_br-Home]] / Montaria e veículos*

---

## 🚣 Resumo de embarque em veículos

| Parâmetro | Especificação |
| :--- | :--- |
| **Ferramentas de comando** | Graveto (`minecraft:stick`), Vara de blaze (`minecraft:blaze_rod`), Vara de brisa (`minecraft:breeze_rod`) |
| **Gesto de seleção** | Agachar (Shift) + Clique direito no cão com ferramenta |
| **Gesto de embarque** | Agachar (Shift) + Clique direito no veículo alvo (Barco, Carrinho, Cavalo) ou assento (Escadas) |
| **Gesto de desembarque** | Agachar (Shift) + Clique direito no cão embarcado |
| **Item reservado para guarda** | Osso (`minecraft:bone`) — *Reservado estritamente para o Modo de Guarda (`bd_guard_mode`)* |
| **Montaria irrestrita** | `betterdogs:bd_allow_unrestricted_dog_riding` (Padrão: `false`) |

---

## 🚗 1. Sistema de embarque de transporte

Comandar cães para embarcar ou desembarcar de veículos envolve 2 etapas:

1. **Seleção**: Agache e clique com o botão direito no cão usando a ferramenta (`"Selected [Nome]"`).
2. **Embarque**: Agache e clique no veículo ou escada a até 12 blocos (`"[Nome] commanded to board [Veículo]"`).
3. **Desembarque**: Agache e clique no cão embarcado com a ferramenta (`"[Nome] dismounted"`).
4. **Verificação de vaga**: Se estiver lotado, exibe `"That seat is already occupied."`.

> [!IMPORTANT]
> **Salvaguarda de reserva do osso**: O osso (`minecraft:bone`) é usado estritamente para alternar o **Modo de Guarda** (`bd_guard_mode`), sendo excluído das ações de veículos.

---

## ⚡ 2. Aviso de compatibilidade com o Litematica

* O Litematica usa o graveto (`minecraft:stick`) como ferramenta padrão e intercepta o clique direito no cliente.
* **Solução**: Use uma **Vara de blaze** ou **Vara de brisa** como ferramenta de comando para contornar o Litematica sem problemas!

---

## ⚙️ 3. Regra de montaria irrestrita (`bd_allow_unrestricted_dog_riding`)

Por padrão, cães embarcam em barcos, carrinhos, cavalos e escadas. Ativar `/gamerule betterdogs:bd_allow_unrestricted_dog_riding true` permite montá-los em qualquer criatura!

---

*Voltar para [[Início|pt_br-Home]] | Ver [[Sistema de adoção|pt_br-Adoption-System]]*
