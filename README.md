# 📚 Tutoriais do Jogo de Cartas: Guerra dos Microsserviços

Bem-vindo! Criei **dois documentos completos** para você entender as regras e jogabilidade:

## 📄 Documentos Criados

### 1. **TUTORIAL_CARTAS.md** (Markdown Técnico)
- **Localização:** `c:\Users\F4PJG0R\projects\personal\templates\game\TUTORIAL_CARTAS.md`
- **Conteúdo:**
  - Visão geral do jogo
  - Conceitos fundamentais (Uptime, Energia, Orçamento)
  - Tipos de cartas (Componentes vs Ações)
  - Dinâmica de rodadas
  - Sinergia entre cartas
  - Deck de cartas disponíveis
  - 12 ameaças progressivas
  - Estratégias de vitória
  - Armadilhas comuns
  - Exemplo prático de 3 rodadas

### 2. **TUTORIAL_VISUAL.html** (Interface Interativa)
- **Localização:** `c:\Users\F4PJG0R\projects\personal\templates\game\TUTORIAL_VISUAL.html`
- **Conteúdo:** 
  - Layout moderno com tema escuro (azul/índigo)
  - Explicações visuais com diagramas
  - Tabelas de cartas e ameaças
  - Barras de recursos animadas (Uptime, Energia, Orçamento)
  - Cards destacados para componentes e ações
  - Seções de estratégia
  - Dicas e avisos em destaque
- **Como abrir:** Abra em qualquer navegador (Chrome, Firefox, Edge)

---

## 🎮 O que é "Guerra dos Microsserviços"?

Um **jogo de cartas tático** onde você:

1. **Defende um sistema distribuído** contra 12 ameaças progressivas
2. **Usa padrões arquiteturais** como cartas para mitigar dano
3. **Gerencia 3 recursos:** Uptime (saúde), Energia (ações), Orçamento (manutenção)
4. **Explora sinergia** entre cartas que se reforçam
5. **Vence mantendo uptime ≥ 15** até o final das 12 rodadas

---

## 🎯 Recursos Principais do Jogo

```
┌─────────────────────────────────────────────┐
│              SEUS 3 RECURSOS                │
├─────────────────────────────────────────────┤
│ 💚 UPTIME (55 → precisa ≥ 15)              │
│    Cai com cada dano não mitigado           │
│                                             │
│ ⚡ ENERGIA (4 por rodada)                   │
│    Gasta ao jogar cartas (não acumula!)     │
│                                             │
│ 💰 ORÇAMENTO (55)                           │
│    Paga upkeep de componentes/rodada        │
└─────────────────────────────────────────────┘
```

---

## 🃏 As Duas Categorias de Cartas

### 🔧 COMPONENTES (Ficam na infraestrutura)
- Custam energia UMA VEZ para instalar
- Custam orçamento TODA RODADA (upkeep)
- Mitigam dano automaticamente TODA RODADA
- Máximo 5 na infraestrutura
- Exemplos: API Gateway, Service Mesh, CQRS, Outbox

### ⚡ AÇÕES (Uso único)
- Custam energia para jogar
- Não custam orçamento
- Mitiga dano APENAS NA RODADA que jogou
- Descartadas após uso
- Exemplos: Circuit Breaker, Saga, Retry com backoff

---

## 🎪 Dinâmica de Uma Rodada (5 Passos)

```
1️⃣  OPONENTE REVELA AMEAÇA
    └─ Com dano base + escalação (aumenta a cada rodada)

2️⃣  VOCÊ JOGA CARTAS (gastar energia)
    └─ Ações mitigam na rodada
    └─ Componentes se instalam na infraestrutura

3️⃣  COMPONENTES MITIGAM AUTOMATICAMENTE
    └─ Sem custo extra (já foi pago no install)

4️⃣  CALCULA DANO FINAL
    └─ Dano total - mitigação das ações - mitigação dos componentes

5️⃣  COMPRA NOVAS CARTAS
    └─ Mão volta para 5 cartas (reabastece o que jogou)
```

---

## 🔗 Sinergia: O Segredo! 🚀

Algumas cartas ficam **MUITO mais fortes** quando combinadas:

| Combo | Efeito |
|-------|--------|
| **Outbox + Saga** | Saga normal: -5 dano. Com Outbox: -5 + extra -3 = -8! |
| **API Gateway + Service Mesh** | Service Mesh + extra -3 Security (conexão de ponta a ponta) |
| **Outbox + Event Bus** | Ambas mitigam Data e se reforçam (consistência eventual confiável) |

---

## 📊 As 5 Tags de Ameaça

Cada ameaça tem 1-3 tags. Jogue cartas que cobrem essas tags!

| Tag | Tipo de Ameaça | Melhores Defesas |
|-----|---|---|
| 📊 **Load** | Pico de requisições | API Gateway, CQRS, Bulkhead |
| 🐢 **Latency** | Lentidão | Service Mesh, CQRS, Circuit Breaker |
| 💥 **Failure** | Falhas em cascata | Service Mesh, Bulkhead, Retry |
| 🔒 **Security** | Brechas de segurança | API Gateway, Rotacionar segredos |
| 📦 **Data** | Problemas de dados | Outbox, Event Bus, Idempotency Key |

---

## 🏆 3 Estratégias Essenciais

### 1️⃣ Defesa em Profundidade
Instale múltiplos componentes contra as mesmas tags:
- Service Mesh (-2) + Bulkhead (-3) + Circuit Breaker (-4) = -9 contra Failure
- Quando Falha aparecer, você está protegido!

### 2️⃣ Sinergia Preparada
Planeje instalar componentes que se reforçam:
- Rodada 3: Instale Outbox + Event Bus juntos
- Eles mitigam melhor juntos e se sinergizam!

### 3️⃣ Gestão de Recursos
- Use cartas de custo 0 (Dia da Dívida Técnica, Platform Team) para gerar recursos extras
- Healing (Strangler Fig) quando uptime cai demais
- Rightsizing para recuperar orçamento

---

## ⚠️ Erros Comuns (Evite!)

❌ **Deixar energia não usada** — Acumula? NÃO! Use-a toda rodada  
❌ **Muitos componentes caros** — Orçamento acaba rápido  
❌ **Ignorar tags de ameaça** — Jogue sempre cartas alinhadas  
❌ **Não explorar sinergia** — Desperdício de potencial  
❌ **Deixar uptime cair demais cedo** — Healing fica caro depois  

---

## 🚀 Como Começar a Jogar

1. Abra o jogo → Clique em **"Cartas"** no menu
2. Procure **"Guerra dos Microsserviços"**
3. Clique **"Jogar"**
4. Leia o briefing (a história)
5. **Rodada 1** aparecerá automaticamente
6. Clique nas cartas para jogá-las
7. Clique **"Encerrar rodada"** quando terminar

---

## 📖 Próximas Etapas

- **Leia o tutorial markdown** (`TUTORIAL_CARTAS.md`) para detalhes técnicos
- **Abra o tutorial HTML** (`TUTORIAL_VISUAL.html`) no navegador para visualização interativa
- **Jogue algumas rodadas** e veja na prática como funcionam os conceitos
- **Observe as sinergias** e teste combinações de cartas

---

## 🎓 Personas do Jogo

Cada persona tem um viés de ameaças:

| Persona | Bias | Ameaças Que Gosta |
|---------|------|-------------------|
| **Arquiteta Purista** | Quer padrões certos | Security, Failure, Data |
| **PM Caótico** | Tira features sem avisar | Load, Data, Latency |
| **SRE Paranóico** | Vê falhas em tudo | Security, Failure |
| **CTO Econômico** | Poupa na infraestrutura | Data (pedidos duplicados) |

---

**Boa sorte, arquiteto! Que seus microsserviços sejam resilientes! 🚀**

Para dúvidas, consulte os tutoriais ou jogue algumas rodadas para entender na prática!
