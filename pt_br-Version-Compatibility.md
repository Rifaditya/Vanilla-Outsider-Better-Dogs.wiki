# Compatibilidade de versões e política de ciclo de vida

*[[Início|pt_br-Home]] / Compatibilidade de versões*

---

## 🗺️ Matriz de compatibilidade de versões do Minecraft

**Vanilla Outsider: Better Dogs** segue a lei arquitetônica de **1 Jar 1 Version (Um JAR por versão)**. Binários dedicados são compilados e marcados especificamente para cada versão do Minecraft:

| Versão do Minecraft | Tag da versão do mod | Versão do Java | Loom e ferramentas de build | Status de suporte | Guia de destino |
| :--- | :--- | :---: | :--- | :---: | :--- |
| **MC 1.20.1** | `1.0.70+1.20.1` | Java 17 | Loom 1.10.2 / Mojang Mappings | 🟢 Versão ativa | [[Guia do MC 1.20.1|Minecraft-1.20.1-Guide]] |
| **MC 1.21.1** | `1.0.70+1.21.1` | Java 21 | Loom 1.10.2 / Mojang Mappings | 🟢 Versão ativa | [[Guia do MC 1.21.1|Minecraft-1.21.1-Guide]] |
| **MC 1.21.11** | `1.0.73+1.21.11` | Java 21 | Loom-Remap 1.15-SNAPSHOT | 🟢 Versão ativa | [[Guia do MC 1.21.11|Minecraft-1.21.11-Guide]] |
| **MC 26.1.2** | `4.24.1+26.1.2` | Java 25 | Loom 1.15+ / Gradle 9.3+ | 🟢 Versão ativa | [[Guia do MC 26.1.2|Minecraft-26.1.2-Guide]] |
| **MC 26.2** | `4.24.8+26.2` | Java 25 | Loom 1.15+ / Gradle 9.3+ | 🟢 Alvo primário | [[Guia do MC 26.2|Minecraft-26.2-Guide]] |
| **MC 26.3** | `4.24.8+26.3` | Java 25 | Loom 1.15+ / Gradle 9.3+ | 🟢 Compilação de snapshot | [[Guia do MC 26.3|Minecraft-26.3-Guide]] |

---

## 📜 Histórico de versões e migração para 26.x

### Origens (MC 1.21.11)
**Better Dogs** nasceu originalmente na era do Minecraft 1.21.x. As primeiras versões estabeleceram o conceito central: dar aos lobos vanilla personalidades únicas (Agressivo, Pacifista, Normal) e escala física sem introduzir itens ou entidades estranhas ao vanilla.

### A era de modernização 26.x
1. **Guarda de Zero Dependência (Zero-Dependency Guard)**: `ModVersionGuard` foi integrado via DasikLibrary para proteger servidores contra falhas de incompatibilidade no carregador de classes.
2. **Sintaxe moderna de identificadores**: Todos os identificadores migraram para `Identifier.fromNamespaceAndPath("vanilla-outsider-better-dogs", path)`.
3. **Limites de dependência abertos**: O `fabric.mod.json` usa limites inferiores abertos (`"minecraft": ">=26.2-"`), evitando bloqueios rígidos no inicializador.

---

## ⏳ Política de suporte e descontinuação

1. **Alvo primário (MC 26.2)**: Recebe todos os novos recursos, otimizações de IA e correções instantâneas de erros.
2. **Acompanhamento de snapshots (MC 26.3)**: Acompanha alterações na API do Mojang para garantir prontidão no dia do lançamento oficial.
3. **Versões de manutenção (MC 26.1.2)**: Recebe correções críticas de erros e patches de segurança da linha principal.

## 🌍 Compatibilidade com mundos existentes e integração no jogo

**Vanilla Outsider: Better Dogs** é 100% retrocompatível e totalmente seguro para **adicionar ou remover** no meio de uma partida em arquivos de save existentes.

### O que acontece ao adicionar no meio do jogo?
* **Zero perda de dados**: Os lobos existentes permanecem domesticados aos seus respectivos donos. Seus nomes, saúde, coleiras e equipamentos são preservados.
* **Inicialização automática de dados**: Assim que os lobos carregam no mundo, a API Fabric Data Attachment inicializa os registros sem redefinição de entidade.
* **Personalidade padrão**: Lobos preexistentes assumem o traço `NORMAL` e a escala corporal padrão.
* **Desbloqueio imediato de recursos**:
  * **Modo de Guarda**: Agachar + Clique com botão direito com osso para definir postos de sentinela.
  * **Petiscos favoritos**: Cura completa e bônus ao alimentar com petiscos favoritos.
  * **Comandos de chifre de cabra**: Respostas táticas às chamadas de chifre.
  * **Sistema de adoção**: Agachar + Clique direito com papel para doar o cão a outro jogador.
  * **Desembarque**: Agachar + Clique direito com graveto ou vara para desembarcar de barcos e carrinhos.
  * **Reprodução**: Filhotes nascem com o sistema completo de genética e ninhadas dinâmicas (1 a 4 filhotes).

### O que acontece ao remover no meio do jogo (desinstalação)?
* **Desinstalação 100% segura**: Remover o mod **nunca** corromperá seus saves nem causará erros de registros ausentes.
* **Sem poluição de registros**: Não introduz entidades ou blocos personalizados, utilizando apenas o `Wolf` vanilla e itens padrão.
* **Retorno ao comportamento vanilla**: Os lobos retornam sem falhas à IA básica do vanilla, mantendo donos, nomes e coleiras intactos.
---

## ❓ Perguntas Frequentes: Aviso de Console do NeoForge

### Mensagem: "Identified an attempt to add synced data to a foreign entity"

#### 1. Como aparece nos registros da inicialização?
Ao carregar o Better Dogs com o NeoForge (MC 1.20.1, 1.21.1 e 1.21.11), o console exibe:
```text
[modloading-sync-worker/WARN]: Identified an attempt to add synced data to a foreign entity: this is highly discouraged.
Entity class: net.minecraft.world.entity.animal.wolf.Wolf
Mixins into entity class: net.vanillaoutsider.betterdogs.mixin.WolfMixin
Modders should use syncable data attachments instead, as they do not suffer from potential ID mismatches.
```

#### 2. Isso é um erro ou travamento?
**Não. Esse aviso é 100% inofensivo.**
* É uma notificação consultiva de nível **`WARN`** impressa **apenas uma vez** durante o carregamento do jogo.
* **Não** causa travamentos, quedas de FPS, desincronização em servidores ou perda de dados em mundos salvos.

#### 3. Por que esse aviso é exibido?
O Better Dogs sincroniza dois estados visuais dos cães:
1. `isSubdued` — Exibe a postura de submissão na brincadeira quando um lobo adulto é derrotado por um filhote.
2. `isSpectatorWagging` — Faz o cão abanar o rabo ao perceber jogadores invisíveis no modo Espectador.

O Better Dogs usa o mecanismo nativo oficial do Minecraft **`SynchedEntityData`** — o mesmo sistema que o Minecraft vanilla usa para sincronizar cor da coleira, postura sentada e vida. O NeoForge sugere o uso de seu recurso proprietário Data Attachments e emite este aviso consultivo.

#### 4. Por que o Better Dogs usa o SynchedEntityData vanilla?
* **Arquitetura Multi-Loader Unificada**: Desenvolvido a partir de um módulo comum `:common` para Fabric e NeoForge. O Fabric não possui o Data Attachments do NeoForge.
* **Zero Dependências Pesadas de Terceiros**: Não necessita de bibliotecas ponte complexas (como Architectury API).
* **Desempenho Idêntico e Seguro**: Garante estabilidade uniforme em ambos os loaders com tratamento seguro de exceções try-catch.

---
*Voltar para [[Início|pt_br-Home]]*
