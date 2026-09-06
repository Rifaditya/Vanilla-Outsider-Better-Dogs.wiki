# Guia de configuração e integração com GUI

*[[Início|pt_br-Home]] / Configuração e GUI*

---

## ⚙️ Arquitetura de configuração e autoridade do servidor

**Vanilla Outsider: Better Dogs** adota um modelo de configuração em duas camadas com total autoridade do servidor:

```
┌─────────────────────────────────────────────────────────┐
│                    Arquivo de configuração global       │
│                      (config/betterdogs.json)           │
│     Define valores padrão APENAS para NOVOS mundos  │
└────────────────────────────┬────────────────────────────┘
                             │ (Inicialização na criação do mundo)
                             ▼
┌─────────────────────────────────────────────────────────┐
│                      GameRules do mundo ativo           │
│                          (betterdogs:bd_*)              │
│   Autoridade dinâmica do servidor para mundos existentes│
└─────────────────────────────────────────────────────────┘
```

> [!WARNING]
> **Aviso sobre a configuração global**: Alterar `config/betterdogs.json` no disco ou pela GUI do menu principal **só afeta novos mundos criados a partir de então**. Para mundos existentes, configure via `/gamerule betterdogs:<regra> <valor>`.

---

## 🎨 Integração com GUI do cliente (ModMenu e YACL v3)

**Better Dogs** oferece suporte a interface gráfica através do **ModMenu** e **YetAnotherConfigLib v3 (YACL)**:

### 1. Integração com ModMenu
Abra a tela de configuração pelo ModMenu selecionando **Vanilla Outsider: Better Dogs** e clicando em **Configurar**.

### 2. Categorias na GUI do YACL
A interface está organizada em categorias intuitivas:

* **Opções gerais**: Bônus de velocidade, ansiedade em tempestades, proteção de penhascos e fuga de creepers.
* **Personalidades dos lobos**: Vida, corrida, dano e distância para Agressivo, Pacifista e Normal.
* **Genética e reprodução**: Chances de herança, mutações e cura de consanguinidade.
* **Territorialidade selvagem**: Tamanhos de alcatéia, matriz de disputas e raios de busca.
* **Presentes e recompensas**: Limites de interação e tempos de recarga de presentes matinais.
* **Visual e desempenho**: Densidade de partículas de guarda e partículas de raquíticos.

---

## 🛡️ Segurança e isolamento contra quedas em servidores

Todos os elementos gráficos estão protegidos sob pontos de entrada exclusivos de cliente. Better Dogs roda em servidores dedicados sem ModMenu/YACL **sem nenhum risco de falhas de carregamento**.

---

*Voltar para [[Início|pt_br-Home]]*
