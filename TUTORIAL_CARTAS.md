# 🃏 Tutorial: Guerra dos Microsserviços

## 📖 Visão Geral

**Guerra dos Microsserviços** é um jogo de cartas tático onde você defende um sistema distribuído contra ataques clássicos de engenharia de sistemas. Seu objetivo é sobreviver a 12 rodadas de caos crescente usando padrões arquiteturais inteligentes.

### Objetivo do Jogo
- **Duração**: 12 rodadas
- **Uptime inicial**: 55
- **Uptime mínimo para vencer**: 15 (não deixe cair abaixo!)
- **Dificuldade**: ⭐⭐⭐⭐ (Intermediária)
- **Público**: Arquitetos e SREs que entendem microsserviços

---

## 🎮 Conceitos Fundamentais

### Os 3 Tipos de Recursos

```
┌─────────────────────────────────────────────────────┐
│                  SEUS RECURSOS                      │
├─────────────────────────────────────────────────────┤
│ 💚 UPTIME (Saúde do Sistema)                        │
│    • Começa com 55                                   │
│    • Decresce quando leva dano                      │
│    • Se cair abaixo de 15: você perde               │
│                                                     │
│ ⚡ ENERGIA (Ações por Rodada)                       │
│    • Recebe 4 por rodada                            │
│    • Cada carta custa energia para jogar            │
│    • Energia não usada é perdida (não acumula)     │
│                                                     │
│ 💰 ORÇAMENTO (Investimento em Infraestrutura)      │
│    • Começa com 55                                  │
│    • Componentes custam manutenção (upkeep)        │
│    • Se acabar o orçamento, componentes desligam   │
└─────────────────────────────────────────────────────┘
```

### Os 2 Tipos de Cartas

#### 🔧 COMPONENTES (Ficam na infraestrutura)
- **Permanecem em jogo** após serem instalados
- Mitigam dano **todas as rodadas**
- Custam **manutenção (upkeep)** do orçamento
- Ocupam espaço na infraestrutura (máx 5)
- Exemplo: `API Gateway`, `Service Mesh`, `CQRS`

```
┌─────────────────────────────┐
│      API Gateway   🚪        │
│  Componente | Custo: 2       │
├─────────────────────────────┤
│ Upkeep: 1 (por rodada)      │
│                             │
│ "Porta única: autenticação, │
│  roteamento e limites."     │
│                             │
│ Efeito: Mitiga 3 de dano    │
│         (Security, Load)     │
└─────────────────────────────┘
```

#### ⚡ AÇÕES (Uso único por rodada)
- **Valem só na rodada** em que são jogadas
- Mitigam dano uma única vez
- Não custam manutenção (orçamento)
- Custam energia
- Exemplo: `Circuit Breaker`, `Saga orquestrada`

```
┌─────────────────────────────┐
│    Circuit Breaker   ⚡      │
│    Ação | Custo: 1          │
├─────────────────────────────┤
│ "Para de chamar quem está   │
│  caindo e responde com      │
│  fallback."                  │
│                             │
│ Efeito: Mitiga 4 de dano    │
│         (Failure, Latency)   │
└─────────────────────────────┘
```

---

## 🎯 As 5 Tags de Ameaça

Cada ameaça tem uma ou mais tags. Suas cartas mitiga dano de tags específicas:

| Tag | Icon | Exemplo de Ameaça | Cartas Efetivas |
|-----|------|-------------------|-----------------|
| **Load** | 📊 | N+1 entre serviços, Pico de requisições | API Gateway, CQRS, Bulkhead |
| **Latency** | 🐢 | Cascata de timeouts, Monolito distribuído | Service Mesh, CQRS, Circuit Breaker |
| **Failure** | 💥 | Falhas em cascata, Evento perdido | Service Mesh, Bulkhead, Retry com backoff |
| **Security** | 🔒 | Token vazado, Movimento lateral | API Gateway, Service Mesh, Rotacionar segredos |
| **Data** | 📦 | Pedido duplicado, Saga órfã, Contrato quebrado | Outbox, Event Bus, Idempotency key |

**Qualquer tag** (`any`): A observabilidade mitiga um pouco contra tudo!

---

## 🎪 Dinâmica de Uma Rodada

### Passo 1: Oponente Revela uma Ameaça

O oponente escolhe uma ameaça para sua rodada. Quanto mais avança o jogo, maior o dano.

```
┌──────────────────────────────────────────┐
│  AMEAÇA REVELADA (Rodada 7)              │
│                                          │
│  Saga Órfã 👻                           │
│  Tags: [Data]                           │
│  Dano Base: 11                          │
│  + Escalação (rodada 7): +7             │
│  ─────────────────────────────────      │
│  DANO TOTAL: 18                         │
│                                          │
│  "Metade dos pedidos ficou presa em     │
│   'pagamento pendente'."                │
└──────────────────────────────────────────┘
```

> ⚠️ **Escalação**: O dano cresce a cada rodada!
> - Rodada 1: dano base
> - Rodada 2: dano base + 1
> - Rodada 3: dano base + 2
> - ... e assim vai!

### Passo 2: Você Monta uma Defesa

Você tem 4 pontos de energia. Gaste-os jogando cartas para **reduzir o dano**:

```
SUAS AÇÕES DISPONÍVEIS:
┌────────────────────────┐
│ Na mão:                │
│ • Saga orquestrada (2) │
│ • Circuit Breaker (1)  │
│ • Retry com backoff(1) │
│ • Strangler Fig (2)    │
│                        │
│ Energia: 4             │
└────────────────────────┘

ESTRATÉGIA:
┌────────────────────────┐
│ Saga orquestrada: 5    │  (mitiga Data)
│ + Retry com backoff: 3 │  (mitiga Failure)
│ ──────────────────────  │
│ Total mitigado: 8      │  (reduz de 18 para 10)
└────────────────────────┘
```

### Passo 3: Componentes na Infraestrutura Mitigam Automaticamente

Todos os seus componentes instalados mitigam **automaticamente**:

```
SUA INFRAESTRUTURA:
┌────────────────────────────────┐
│ 🚪 API Gateway                 │
│    Mitiga: 3 (Security, Load) │
│                               │
│ 📚 CQRS + read model          │
│    Mitiga: 3 (Latency, Load) │
│                               │
│ 📤 Transactional Outbox       │
│    Mitiga: 3 (Data)          │ ← ÓTIMO! Tag da ameaça
│                               │
│ Total: 9                      │
└────────────────────────────────┘

RESULTADO FINAL:
Ameaça: 18
- Mitigation de ações: 8
- Mitigation de componentes: 9
───────────────────────────
Dano que passa: 1

Uptime: 55 - 1 = 54 ✅
```

### Passo 4: Sequelas (Aftershock)

Algumas ameaças deixam cicatrizes na próxima rodada:

```
┌──────────────────────────────────┐
│ AMEAÇA: Token vazado no log 🕵️  │
│                                  │
│ Dano: 9                          │
│ Aftershock: Menos 1 carta       │
│                                  │
│ Resultado: Próxima rodada você  │
│ compra 1 carta a menos.         │
└──────────────────────────────────┘
```

Tipos de sequelas:
- 💔 **Menos energia**: Próxima rodada começa com menos pontos
- 📉 **Menos cartas**: Próxima rodada compra menos cartas
- 💰 **Perde orçamento**: Redução permanente no orçamento

### Passo 5: Você Compra Cartas

Sua mão vai para 5 cartas no final da rodada. As cartas que você joga são repostas.

---

## 🚀 Sinergia: O Segredo da Vitória

Algumas cartas ficam **mais fortes** quando combinadas com outras:

```
┌─────────────────────────────────────────┐
│ 📤 Transactional Outbox (Componente)    │
│    Mitiga: 3 (Data)                     │
│                                         │
│ + 🔁 Saga orquestrada (Ação)           │
│    Normalmente: Mitiga 5 (Data)        │
│    COM Outbox: Mitiga 5 + 3 = 8!      │
│                                         │
│ "Compensa os passos que falharam.     │
│  Muito mais forte com Outbox instalado"│
└─────────────────────────────────────────┘
```

**Outras sinergia potentes:**
- `API Gateway` + `Service Mesh` = Segurança de ponta a ponta (+3 extra contra Security)
- `Outbox` + `Barramento de eventos` = Consistência eventual confiável (+3 extra contra Data)

---

## 📋 Deck de Cartas (O que você pode jogar)

### Componentes Principais

| Carta | Icon | Custo | Upkeep | Força | Tags |
|-------|------|-------|--------|-------|------|
| API Gateway | 🚪 | 2 | 1 | 3 | Security, Load |
| Service Mesh | 🕸️ | 3 | 2 | 2 + Synergy | Latency, Failure |
| Outbox | 📤 | 2 | 1 | 3 + Synergy | Data |
| Event Bus | 📨 | 3 | 2 | 2 + Synergy | Load, Failure |
| CQRS | 📚 | 3 | 2 | 3 | Latency, Load |
| Bulkhead | 🚢 | 2 | 1 | 3 | Failure |
| Observability | 🔭 | 2 | 2 | 1 + Draw | Any |

### Ações Rápidas (Sem Manutenção)

| Carta | Icon | Custo | Força | Tags |
|-------|------|-------|-------|------|
| Saga orquestrada | 🔁 | 2 | 5 + Synergy | Data |
| Circuit Breaker | ⚡ | 1 | 4 | Failure, Latency |
| Idempotency Key | 🔑 | 1 | 4 | Data |
| Retry com Backoff | 🔄 | 1 | 3 | Failure, Load |
| Rotacionar Segredos | 🔐 | 1 | 5 | Security |
| Contract Tests | 📜 | 1 | 3 + Draw | Data, Failure |
| Strangler Fig | 🌿 | 2 | 2 + Heal 6 | Any |
| Tech Debt Day | 🧹 | 0 | Draw 2 | - |
| Platform Team | 🛠️ | 0 | +2 Energy | - |
| Rightsizing | 📉 | 1 | +8 Budget | - |

---

## 🎯 12 Ameaças Progressivas

O oponente adaptativo escolhe as piores cartas contra você. Aqui está a lista de ameaças (em ordem de complexidade):

```
RODADAS 1-2 (Básicas)
─────────────────────
👯 Pedido cobrado duas vezes (Data) — 8 dano
🧱 Monolito distribuído (Latency, Failure) — 8 dano

RODADAS 2-4 (Intermediárias)
──────────────────────────
🕳️ Evento perdido (Data, Failure) — 9 dano
🐢 N+1 entre serviços (Latency, Load) — 9 dano
🕵️ Token vazado no log (Security) — 9 dano ⚡
🌊 Cascata de timeouts (Failure, Latency) — 9 dano ⚡

RODADAS 4-7 (Estratégicas)
──────────────────────────
💔 Contrato quebrado (Data, Failure) — 10 dano
⛈️ Tempestade de retries (Load, Failure) — 10 dano ⚡

RODADAS 6+ (Críticas)
────────────────────
🐍 Movimento lateral (Security, Failure) — 11 dano ⚡
👻 Saga órfã (Data) — 11 dano
🔥 Black Friday dos serviços (Load, Latency, Data) — 12 dano ⚡
📋 Auditoria de segurança (Security, Data) — 12 dano

⚡ = Deixa sequela (Aftershock)
```

---

## 🏆 Estratégias de Vitória

### Estratégia 1: Defesa em Profundidade
Instale múltiplos componentes que cobrem as mesmas tags:

```
Ameaça: Cascata de timeouts (Failure + Latency)

Defesa:
  • Service Mesh: -2 (Latency, Failure)
  • Bulkhead: -3 (Failure)
  • Circuit Breaker (ação): -4 (Failure, Latency)
  ─────────────────────
  Total reduzido: -9 ✅ (praticamente neutralizado!)
```

### Estratégia 2: Sinergia Preparada
Planeje componentes que se reforçam:

```
Rodada 3: Instale Outbox (Data) + Barramento de eventos
Resultado: Ambos mitigam Data, e sinergizam juntos!

Quando ameaça Data aparecer:
  • Outbox: -3
  • Event Bus: -2
  • Event Bus Synergy: -3 (por causa do Outbox)
  ─────────────────────
  Total: -8 contra Data
```

### Estratégia 3: Tech Debt & Platform Team
Use cartas de custo 0 para:
- **Dia da Dívida Técnica** (🧹): Compra 2 cartas extras (ideal para buscar componentes)
- **Time de Plataforma** (🛠️): Ganha +2 de energia (permite jogar mais!)

### Estratégia 4: Healing & Budget Recovery
Quando o uptime cai:
- **Strangler Fig** (🌿): Recupera 6 de uptime
- **Rightsizing** (📉): Devolve 8 de orçamento

---

## 💡 Exemplo de Partida (Rodadas 1-3)

### Rodada 1: Começo

```
┌─────────────────────────────────────────────┐
│ STATUS INICIAL                              │
│ • Uptime: 55                               │
│ • Energia: 4                               │
│ • Orçamento: 55                            │
│ • Mão: [API Gateway, Service Mesh, Bulkhead,
│         Circuit Breaker, Saga]             │
└─────────────────────────────────────────────┘

AMEAÇA: Pedido cobrado duas vezes 👯
Dano: 8 (Data tag)

AÇÃO:
Você joga Saga orquestrada (custo 2 energia)
Saga mitiga: -5 (Data)

Dano final: 8 - 5 = 3
Uptime: 55 - 3 = 52

COMPRA: 1 carta da mão
Mão agora: [API Gateway, Service Mesh, Bulkhead,
           Circuit Breaker, (nova carta)]
```

**Screenshot da Primeira Ameaça no Jogo:**

![Primeira Ameaça - Pedido Cobrado Duas Vezes](file:///vscode-chat-response-resource://7673636f64652d636861742d73657373696f6e3a2f2f6c6f63616c2f4d32497a5a6a686b4e3245744d6d49354d6930304e474d794c57497a4d6a41744e47597a5a6a49345a575669596a5177/tool/toolu_01M1ZsC1sKkenMJazJNppfLo/0/file.jpe)

Na imagem você pode ver:
- **Título do jogo**: "Guerra dos Microsserviços"
- **Tipo de oponente**: "adaptativo (explora a fraqueza...)"
- **Nome da ameaça**: "Pedido cobrado duas vezes" com emoji 👯
- **Descrição**: "O retry do cliente criou um segundo pagamento"
- **Barra vermelha**: Mostra o dano que vai passar se você não mitigar
- **Barra verde**: Seu uptime (saúde do sistema)
- **Barra amarela**: Seu orçamento
- **Botão**: "Encerrar rodada" para confirmar suas ações

### Rodada 2: Instalação

```
┌─────────────────────────────────────────────┐
│ STATUS ATUAL                                │
│ • Uptime: 52                               │
│ • Energia: 4                               │
│ • Orçamento: 55                            │
│ • Mão: [API Gateway, Service Mesh, Bulkhead,
│         Outbox, (carta nova)]              │
│ • Infraestrutura: (vazia)                  │
└─────────────────────────────────────────────┘

AMEAÇA: Monolito distribuído 🧱
Dano: 8 + 1 (escalação) = 9 (Latency + Failure)

ESTRATÉGIA:
Você instala Service Mesh (custo 3 energia)
Service Mesh fica na infraestrutura!
Mitiga: -2 (Latency, Failure)

Joga Circuit Breaker (custo 1 energia)
Mitiga: -4 (Failure, Latency)

Total mitigado: -6
Dano final: 9 - 6 = 3
Uptime: 52 - 3 = 49

CUSTO ORÇAMENTÁRIO:
Service Mesh upkeep: -2/rodada
Orçamento agora: 55 - 2 = 53
```

### Rodada 3: Sinergia

```
┌─────────────────────────────────────────────┐
│ STATUS ATUAL                                │
│ • Uptime: 49                               │
│ • Energia: 4                               │
│ • Orçamento: 53 - 2 (upkeep) = 51          │
│ • Mão: [API Gateway, Bulkhead, Outbox,
│         Retry com backoff, (carta nova)]   │
│ • Infraestrutura: Service Mesh (🕸️)       │
└─────────────────────────────────────────────┘

AMEAÇA: Evento perdido 🕳️
Dano: 9 + 2 (escalação) = 11 (Data + Failure)

ESTRATÉGIA INTELIGENTE:
Instala Outbox (custo 2 energia)
Outbox fica na infraestrutura!
Mitiga: -3 (Data)

Service Mesh (já instalado):
Mitiga: -2 (Failure)

Joga Retry com backoff (custo 1 energia)
Mitiga: -3 (Failure, Load)

Total mitigado: 3 + 2 + 3 = -8
Dano final: 11 - 8 = 3
Uptime: 49 - 3 = 46

CUSTO ORÇAMENTÁRIO:
Outbox upkeep: -1/rodada
Service Mesh upkeep: -2/rodada
Orçamento: 51 - 1 - 2 = 48

INFRAESTRUTURA AGORA:
🕸️ Service Mesh
📤 Outbox
```

---

## ⚠️ Armadilhas Comuns

| Erro | Por quê é Problema | Solução |
|------|-------------------|---------|
| Deixar energia não usada | Energia não acumula! | Sempre jogue algo |
| Instalar componentes demais | Orçamento acaba rápido | Foque em 3-4 estratégicos |
| Ignorar tags de ameaça | Mitigação fraca contra ataques | Escolha cartas que cobrem as tags |
| Não usar sinergia | Desperdício de potencial | Combine Outbox+Saga, API Gateway+Service Mesh |
| Deixar uptime cair demais cedo | Healing fica caro depois | Mantenha acima de 30 nas rodadas iniciais |

---

## 🎓 Personas: Quem te Passa as Missões

Diferentes personas vêm com vieses de ameaças:

| Persona | Bias | Ameaças que Favorecem |
|---------|------|----------------------|
| **Arquiteta Purista** | Quer padrões certos | Security, Failure, Data |
| **PM Caótico** | Tira Features sem avisar | Load, Data, Latency |
| **SRE Paranóico** | Vê falhas em tudo | Security, Failure |
| **CTO Econômico** | Poupa no infraestrutura | Data (pedidos duplicados) |

---

## 🗺️ Visão Diagrama

A qualquer momento da partida, use o botão **🗺️ Diagrama** no topo (ou **Alt+D**) para trocar a mesa pela arquitetura viva do seu sistema. Volte para a mesa com **🃏 Mesa**; nada se perde, é a mesma partida.

- **Mão à esquerda**: as cartas da mão ficam no painel lateral. Clique para selecionar e use **Jogar**/**Descartar**, ou dê duplo clique para jogar direto.
- **Diagrama ao centro**: o sistema começa com Clientes → App → Banco. Cada componente jogado vira um nó na sua camada (Borda, Aplicação, Mensageria, Dados) e se liga ao resto automaticamente. Padrões como Multi-AZ e Bulkhead não criam nós novos: viram selos e réplicas (×N) no nó que reforçam. Personas entram na faixa **Equipe** e apontam para as camadas que apoiam.
- **Ameaças**: cada ameaça ativa marca em vermelho as camadas que atinge. Passe o mouse no chip da ameaça para destacar os nós.
- **Animar**: com o botão ligado, o tráfego flui pelas setas e cada jogada tem sua animação (deploy, entrada na equipe, ataque, dano, escudo, cura, rollback, desligamento). A preferência fica salva, e ela vem desligada se o sistema pede movimento reduzido.
- **Linha do tempo**: os botões **R1, R2…** mostram a infraestrutura no fim de cada rodada (as jogadas ficam desabilitadas enquanto você revê o passado). **Reproduzir** passa por todas as rodadas até **Agora**.
- **Baixar**: exporta o momento exibido em **Mermaid (.mmd)**, **SVG** ou **PNG**, ou copia o Mermaid para a área de transferência.

---

## 🎮 Começar a Jogar

### Próximos Passos

1. **Abra o jogo** → Navegue para a área "Cartas"
2. **Selecione** → "Guerra dos Microsserviços"
3. **Estude o briefing** → Leia a história e objetivos
4. **Comece a Rodada 1** → O oponente revelará a primeira ameaça
5. **Defend** → Use sua energia para jogar cartas (ações) ou instalar componentes
6. **Repita** → Até vencer (uptime ≥ 15 ao final da rodada 12) ou perder

### Dicas Finais

✅ **Faça**: Começar pequeno (ações baratas), depois escalar para componentes  
✅ **Faça**: Planejar 2-3 rodadas à frente baseado no padrão de ameaças  
✅ **Faça**: Proteger Data tags agressivamente (perdê-los custa caro)  
✅ **Faça**: Usar componentes de custo 0 para gerar recursos extras  

❌ **Evite**: Gastar tudo em componentes caros já na rodada 1  
❌ **Evite**: Deixar uptime cair abaixo de 20 (é muito arriscado depois)  
❌ **Evite**: Ignorar sinergia entre cartas  

---

**Boa sorte, arquiteto! Que seus microsserviços sejam resilientes e seu orçamento abundante! 🚀**
