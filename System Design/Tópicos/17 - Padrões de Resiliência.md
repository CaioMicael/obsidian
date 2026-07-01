# Padrões de Resiliência

Em sistemas distribuídos, serviços chamam outros serviços. Quando um deles começa a falhar ou responder devagar, algo terrível pode acontecer: a **falha em cascata**. Estes padrões evitam que uma falha local derrube o sistema inteiro.

---

## Circuit Breaker

### O problema: falhas em cascata

A sequência da catástrofe, sem circuit breaker:

1. Payment Service começa a dar timeout (talvez um problema de BD)
2. Orders Service chama Payment — a call trava por 30s esperando o timeout
3. Mais requests chegam no Orders — todos travam esperando Payment
4. O thread pool do Orders se esgota com requests pendurados
5. API Gateway chama Orders — sem threads disponíveis, também trava
6. O thread pool do Gateway se esgota
7. **Sistema inteiro fora do ar** por causa de uma query lenta no Payments

> **Analogia:** o disjuntor do quadro elétrico de casa. Quando há um curto, ele desarma e corta a energia daquele circuito — em vez de deixar a casa inteira pegar fogo. Você perde um cômodo, não tudo.

### Os três estados

| Estado | Comportamento |
|---|---|
| **CLOSED** (normal) | Todos os requests passam. O breaker monitora a taxa de falhas em background |
| **OPEN** (desarmado) | Threshold de falha excedido. O breaker **para de encaminhar** requests e retorna imediatamente um erro/cache/fallback — sem timeouts, *fail fast*. Isso previne a cascata |
| **HALF-OPEN** (testando) | Após um timeout (ex: 30s), permite **uma** request de prova. Sucesso → volta a CLOSED. Falha → volta a OPEN |

### Graceful degradation: a abordagem Netflix

A Netflix criou a lib **Hystrix** para implementar isso. Toda call serviço-a-serviço era envolvida num command com circuit breaker e fallback:

- Recommendations degradou? Mostra lista estática "Populares".
- Reviews caiu? Esconde a seção de reviews.
- Ratings indisponível? Mostra o filme sem nota.

> **Funcionalidade parcial é quase sempre melhor que outage total.** Circuit breakers são o que tornam graceful degradation possível.

### Configurando thresholds

- **Muito sensível:** desarma em picos normais, causando outages auto-infligidos.
- **Muito tolerante:** não desarma rápido o suficiente e a cascata acontece mesmo assim.

Pontos de partida comuns:

- Taxa de erro: 50% de falha numa janela de 10s
- Volume mínimo: pelo menos 20 requests na janela (evita desarmar com 1/2 falhas)
- Duração OPEN: 5–30s antes de tentar HALF-OPEN
- Probes em HALF-OPEN: 1–5 requests antes de decidir resetar

**Implementações:** Resilience4j (Java), Polly (.NET), go-breaker (Go), pybreaker (Python). Em Kubernetes, service meshes como Istio fornecem circuit breaking na infra.

---

## Database Per Service

Em microsserviços, cada serviço **deve possuir seus dados exclusivamente**. Sem compartilhar bancos. Sem joins cross-service. Isso é inegociável para obter a independência que microsserviços prometem.

### Por que bancos compartilhados são veneno

| Acoplamento | Problema |
|---|---|
| **Schema** | Orders precisa de coluna na tabela `users`? Tem que coordenar com o time de User |
| **Performance** | Uma query longa consome o connection pool e trava todos os serviços |
| **Deployment** | Não dá pra mudar o schema de User sem arriscar quebrar Orders |
| **Tecnologia** | Preso à tecnologia que todos concordaram no início |

### O superpoder: Polyglot Persistence

Quando cada serviço tem seu banco, cada um escolhe a tecnologia certa:

- **User** → PostgreSQL (ACID para dados sensíveis)
- **Catálogo** → Elasticsearch (full-text, filtros facetados)
- **Carrinho** → Redis (rápido, TTL de sessão)
- **Histórico de pedidos** → MongoDB (documento flexível)
- **Analytics** → Redshift / BigQuery (colunar para agregações)

### Resolvendo dados cross-service

| Técnica | Como funciona |
|---|---|
| **API Composition** | Orders chama a API de User para nomes, mescla em memória. Simples, mas adiciona latência e acopla disponibilidade |
| **Read Models / Projections** | View denormalizada que cruza domínios, atualizada async via eventos (padrão [[16 - Event Sourcing e CQRS]]) |
| **Event-driven sync** | User publica `UserNameUpdated`; Orders assina e atualiza sua cópia local |
| **Saga** | Transações multi-etapa com compensações, em vez de 2-phase commit (veja [[19 - Saga Pattern]]) |

### E as transações?

Transações single-database são simples (`BEGIN, ..., COMMIT`). Cross-service são difíceis — é a maior crítica a esse padrão, e é válida. A resposta: projete cada operação para ser **atômica dentro de um serviço** e use **eventual consistency** entre serviços. Exige repensar processos de negócio, mas é o trade-off correto para sistemas independentemente escaláveis.

---

## Padrões de apoio (recap)

| Padrão | Para quê | Onde |
|---|---|---|
| **Retry** | Reprocessar mensagens que falharam | [[07 - Filas de Mensagens]] |
| **Dead Letter Queue** | Isolar mensagens que falham repetidamente | [[07 - Filas de Mensagens]] |
| **Idempotência** | Tornar retries seguros (sem efeitos duplicados) | [[08 - CAP Theorem e Sistemas Distribuídos]] |
| **Circuit Breaker** | Cortar cascata em calls síncronas | este tópico |
| **Saga** | Consistência em transações distribuídas | [[19 - Saga Pattern]] |
| **Transactional Outbox** | Publicar evento e commitar no banco atomicamente | [[19 - Saga Pattern]] |

---

## Quando usar cada um

| Padrão | Use quando | Evite quando |
|---|---|---|
| **Circuit breaker** | Qualquer call síncrona serviço-a-serviço | Calls in-process internas |
| **DB per service** | Você já está fazendo microsserviços | Você está num monolito (banco compartilhado é ok ali) |

---

## Fontes

- *"System Design Patterns You Should Master"*
- *"Microservices Patterns — SAGA Pattern"*

---

## Ver também

- [[10 - Microsserviços vs Monolito]]
- [[15 - Arquitetura Orientada a Eventos (EDA)]]
- [[19 - Saga Pattern]]
- [[16 - Event Sourcing e CQRS]]
- [[07 - Filas de Mensagens]]
- [[11 - Observabilidade]]
- [[25 - Exemplo Prático - Payment Gateway]]
- [[26 - Exemplo Prático - Debit Card Processing]]
- [[21 - Rate Limiting]]
