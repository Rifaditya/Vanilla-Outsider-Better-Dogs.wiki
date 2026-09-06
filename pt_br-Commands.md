# Referência da suíte de comandos Brigadier

*[[Início|pt_br-Home]] / Comandos*

---

## 💻 Suíte de comandos e sintaxe Brigadier

Administradores de servidor (Nível de permissão 2 / `LEVEL_GAMEMASTERS`) podem administrar regras e executar testes via comandos nativos:

### 1. Administração dinâmica de GameRules (`/gamerule`)
Opções do servidor podem ser atualizadas a qualquer momento usando o comando nativo `/gamerule`:

```
/gamerule betterdogs:bd_friendly_fire_protection false
/gamerule betterdogs:bd_wolf_min_scale_percent 80
/gamerule betterdogs:bd_debugging true
```

### 2. Árvore de comandos de depuração integrada (`/betterdogs`)

A árvore `/betterdogs` fornece ferramentas de teste de IA. Subcomandos são liberados por `/gamerule betterdogs:bd_debugging true`:

```
/betterdogs debug personality <targets> <type>
/betterdogs debug action <targets> <actionType> [secondaryTarget]
/betterdogs debug territory
```

* **`/betterdogs debug personality <targets> <normal|aggressive|pacifist>`**: Força dinamicamente o traço de personalidade dos lobos selecionados.
* **`/betterdogs debug action <targets> <actionType> [secondaryTarget]`**: Força lobos selecionados a executar ações sociais imediatas (`howl`, `zoomies`, `beg`, `fetch`).
* **`/betterdogs debug territory`**: Gera um cenário de disputa territorial entre alcatéias ao redor do jogador.

---

*Voltar para [[Início|pt_br-Home]] | Ver [[Referência de GameRules com espaço de nomes|pt_br-GameRules]]*
