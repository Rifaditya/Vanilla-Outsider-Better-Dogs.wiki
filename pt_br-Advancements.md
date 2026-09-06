# Guia de progressos e conquistas

*[[Início|pt_br-Home]] / Progressos*

---

## 🏆 Árvore de progressos de Agropecuária

**Vanilla Outsider: Better Dogs** adiciona 13 progressos na aba Agropecuária (Husbandry):

```
[Raiz de Agropecuária]
  └── On Guard!
        ├── A Pack of Guardians
        └── On Patrol
  └── A Pack of Personalities
  └── Keep it in the family
        ├── Fresh Blood
        └── A Fresh Start
  └── Double Trouble
        ├── Triple Threat
        │     └── Puppy Rain
        └── Litter Legend
  └── Looking for a Home
  └── Self-Service
```

---

## 📜 Tabela completa de progressos

| Título | Moldura | Ícone | Requisitos e critérios | Progresso pai |
| :--- | :---: | :---: | :--- | :--- |
| **Em guarda! (On Guard!)** | Tarefa (Task) | `minecraft:bone` | Coloque um lobo no Modo de Guarda pela primeira vez com um osso agachado. | Raiz |
| **Uma alcatéia de guardiões (A Pack of Guardians)** | Meta (Goal) | `minecraft:iron_sword` | Coloque em guarda ao menos um lobo de **cada personalidade**. | Em guarda! |
| **Em patrulha (On Patrol)** | Meta (Goal) | `minecraft:shield` | Faça seu cão de guarda agressivo derrotar um monstro em sua patrulha. | Em guarda! |
| **Uma alcatéia de personalidades (A Pack of Personalities)** | Meta (Goal) | `minecraft:wolf_spawn_egg` | Domestique pelo menos um lobo de **cada personalidade**. | Raiz |
| **Tudo em família (Keep it in the family)** | Tarefa (Task) | `minecraft:rotten_flesh` | Cruze lobos aparentados e gere um filhote raquítico consanguíneo. | Raiz |
| **Sangue novo (Fresh Blood)** | Meta (Goal) | `minecraft:bone` | Cruze um raquítico com um lobo saudável para recuperar a linhagem. | Tudo em família |
| **Um Novo Começo (A Fresh Start)** | Desafio (Challenge) | `minecraft:golden_apple` | Cure um cão raquítico com maçã dourada. Recompensa: 100 XP. | Tudo em família |
| **Dose dupla (Double Trouble)** | Tarefa (Task) | `minecraft:wolf_spawn_egg` | Cruze dois lobos e obtenha uma ninhada de **2 filhotes**. | Raiz |
| **Ameaça tripla (Triple Threat)** | Meta (Goal) | `minecraft:wolf_spawn_egg` | Cruze dois lobos e obtenha uma ninhada de **3 filhotes**. | Dose dupla |
| **Chuva de filhotes (Puppy Rain)** | Desafio (Challenge) | `minecraft:wolf_spawn_egg` | Cruze dois lobos e atinja a ninhada máxima de **4 filhotes**. Recompensa: 100 XP. | Ameaça tripla |
| **Lenda da ninhada (Litter Legend)** | Desafio (Challenge) | `minecraft:experience_bottle` | Obtenha ninhadas de 2, 3 e 4 filhotes pelo menos uma vez. Recompensa: 250 XP. | Dose dupla |
| **Em busca de um lar (Looking for a Home)** | Tarefa (Task) | `minecraft:paper` | Disponibilize um cão para adoção usando papel agachado. | Raiz |
| **Self-service (Self-Service)** | Tarefa (Task) | `minecraft:cooked_beef` | Deixe um cão ferido se curar comendo carne do chão. | Raiz |

---

## 🛠️ Critérios técnicos

Criadores de datapacks podem usar estes gatilhos:

* `betterdogs:tame_wolf_personality` — Disparado ao domesticar um lobo.
* `betterdogs:guard_wolf_personality` — Disparado ao ativar Modo de Guarda.
* `betterdogs:inbred_wolf` — Disparado ao nascer um raquítico.
* `betterdogs:outcross_runt` — Disparado na cruza de recuperação.
* `betterdogs:cure_inbred` — Disparado ao curar com maçã dourada.
* `betterdogs:wolf_litter` — Disparado ao nascer filhotes com parâmetro de contagem.
* `betterdogs:put_up_for_adoption` — Disparado ao iniciar adoção.
* `betterdogs:on_patrol` — Disparado ao derrotar monstro em patrulha.
* `betterdogs:self_service` — Disparado ao se curar comendo do chão.

---

*Voltar para [[Início|pt_br-Home]]*
