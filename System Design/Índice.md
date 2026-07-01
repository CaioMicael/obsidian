# System Design — Índice

Notas organizadas por tópico a partir dos artigos do Medium:
- *"The Complete System Design Guide. From Zero to Production Ready."*
- *"How Senior Engineers Actually Approach System Design (From First Principles)"*
- *"7 System Design Tradeoffs That Decide Your Interview Level"*
- *"Architecture Patterns That Actually Scale in 2025: The Only Three You Truly Need"*
- *"Event-Driven Architecture — Building Loosely Coupled Distributed Systems"*
- *"Stop Reading Theory. These 18 Real Systems Explain 90% of Software Engineering."*
- *"System Design Patterns You Should Master"*
- *"Microservices Patterns — SAGA Pattern"*
- *"System Design — Design a Job Scheduler"*
- *"Rate Limiting System Design: Algorithms, Trade-offs and Best Practices"*
- *"Token, Session, Cookie, JWT, OAuth2 — I can't tell the difference!"*
- *"Kafka vs RabbitMQ — Why One Is 10× Faster and the Other Won't Admit It"*
- *"Event-Driven Architecture: Do's and Don'ts (with C# Examples)"*
- *"How mastering idempotency saved our event-driven system"*
- *"Designing a Payment Gateway System: Multi-Provider Aggregation, Smart Routing & Merchant Onboarding"*
- *"Designing a Debit Card Processing System — PIN Authentication, Bank Integration and Real-Time Balance Checks"*
- *"We Hit 1M Users — Here's What Broke First in Our .NET System"*
- *"The Architecture Layer Senior .NET Developers Remove — But Juniors Keep Defending"*
- *"28 Core System Design Concepts, Explained Through the Failures They Prevent"*

---

## Tópicos

| # | Tópico | O que você aprende |
|---|---|---|
| 01 | [[Tópicos/01 - Fundamentos]] | O que é system design, o que é um sistema, primeiros princípios |
| 02 | [[Tópicos/02 - Escalabilidade]] | Capacity, throughput, latency, vertical vs horizontal scaling, SPOF |
| 03 | [[Tópicos/03 - Load Balancing]] | Round robin, least connections, IP hash, health checks |
| 04 | [[Tópicos/04 - Bancos de Dados]] | SQL vs NoSQL, ACID, reads vs writes |
| 05 | [[Tópicos/05 - Replicação e Sharding]] | Leader-follower, replication lag, shard keys, hot shards, consenso |
| 06 | [[Tópicos/06 - Cache]] | Cache hit/miss, eviction policies, invalidação, TTL, write-through, cache-aside |
| 07 | [[Tópicos/07 - Filas de Mensagens]] | Async processing, decoupling, resilience, fan-out |
| 08 | [[Tópicos/08 - CAP Theorem e Sistemas Distribuídos]] | CAP, consistency vs availability, eventual consistency, idempotência |
| 09 | [[Tópicos/09 - CDN]] | Edge nodes, PoPs, casos de uso, provedores |
| 10 | [[Tópicos/10 - Microsserviços vs Monolito]] | Trade-offs, quando extrair serviços |
| 11 | [[Tópicos/11 - Observabilidade]] | Metrics, logs, traces, golden signals, SLI/SLO/SLA |
| 12 | [[Tópicos/12 - Framework de Design]] | 7 passos, tipos de gargalo, pensamento de primeira princípio |
| 13 | [[Tópicos/13 - Exemplo Prático - URL Shortener]] | Walkthrough completo com análise de trade-offs |
| 14 | [[Tópicos/14 - Trade-offs de Design]] | 7 trade-offs (vertical/horizontal, push/pull, stateful/stateless, long polling/WebSockets, consistência), nivelamento L4–L7 |
| 15 | [[Tópicos/15 - Arquitetura Orientada a Eventos (EDA)]] | Pub/Sub, event bus, Saga, Event Store, quando usar EDA |
| 16 | [[Tópicos/16 - Event Sourcing e CQRS]] | Log imutável, projeções, separação read/write, o combo ES+CQRS |
| 17 | [[Tópicos/17 - Padrões de Resiliência]] | Circuit breaker, database-per-service, polyglot persistence, graceful degradation |
| 18 | [[Tópicos/18 - Estudos de Caso - Sistemas Reais]] | 18 sistemas reais (YouTube, Kafka, Stripe, Uber, Twitter, Spotify...) |
| 19 | [[Tópicos/19 - Saga Pattern]] | Transações distribuídas, choreography vs orchestration, compensação, pivot, forward/backward recovery, outbox, nested sagas |
| 20 | [[Tópicos/20 - Exemplo Prático - Job Scheduler]] | Walkthrough: APIs assíncronas (202), MQ + visibility timeout, CDC, DLQ, scheduler HA, escala a 15k/s |
| 21 | [[Tópicos/21 - Rate Limiting]] | Token/Leaky Bucket, Fixed/Sliding Window (Log e Counter), in-memory vs Redis, headers 429, fail open/closed, adaptive |
| 22 | [[Tópicos/22 - Autenticação e Autorização]] | Cookie, Session, Token, JWT, OAuth2 — o que cada um é, dual-token, quando usar cada combinação |
| 23 | [[Tópicos/23 - Kafka vs RabbitMQ]] | Log append-only vs broker, throughput vs roteamento, replayability, quando escolher cada um |
| 24 | [[Tópicos/24 - Idempotência e Deduplicação]] | At-least-once, chaves determinísticas, `SET NX` no Redis, dedupe dual-layer, chaos testing por replay |
| 25 | [[Tópicos/25 - Exemplo Prático - Payment Gateway]] | Smart routing multi-fator, circuit breaker, adapter, fees, reconciliação, settlement, idempotência |
| 26 | [[Tópicos/26 - Exemplo Prático - Debit Card Processing]] | PIN security, balance check real-time (nunca cachear p/ autorizar), bank adapter (ISO 8583), limites, reversão |
| 27 | [[Tópicos/27 - Escalando .NET para 1M de Usuários]] | Caso real: DB, paginação, cache, jobs, deps externas, logging, auth, deploy, observabilidade, fronteiras |
| 28 | [[Tópicos/28 - Arquitetura Pragmática (camadas que sobram)]] | Pass-through layers, quando uma camada/interface ganha seu lugar, colapsar o meio, DI trap |
| 29 | [[Tópicos/29 - 28 Conceitos Essenciais (Referência)]] | Referência: 28 conceitos pela falha que previnem e seu trade-off, com links para cada tópico |

---

## Conceitos rápidos

**Quero entender X, onde leio?**

| Conceito | Arquivo |
|---|---|
| CAP Theorem | [[Tópicos/08 - CAP Theorem e Sistemas Distribuídos]] |
| Quando usar SQL vs NoSQL | [[Tópicos/04 - Bancos de Dados]] |
| Como o cache funciona por dentro | [[Tópicos/06 - Cache]] |
| Thundering herd | [[Tópicos/06 - Cache]] e [[Tópicos/13 - Exemplo Prático - URL Shortener]] |
| Sharding vs Replicação | [[Tópicos/05 - Replicação e Sharding]] |
| Idempotência | [[Tópicos/08 - CAP Theorem e Sistemas Distribuídos]] |
| Como abordar uma entrevista de system design | [[Tópicos/12 - Framework de Design]] |
| Monolito ou microsserviços? | [[Tópicos/10 - Microsserviços vs Monolito]] |
| O que monitorar em produção | [[Tópicos/11 - Observabilidade]] |
| Monolito modular | [[Tópicos/10 - Microsserviços vs Monolito]] |
| Strong vs Eventual consistency | [[Tópicos/14 - Trade-offs de Design]] e [[Tópicos/08 - CAP Theorem e Sistemas Distribuídos]] |
| Push vs Pull / Long Polling vs WebSockets | [[Tópicos/14 - Trade-offs de Design]] |
| Concurrency vs Parallelism | [[Tópicos/14 - Trade-offs de Design]] |
| Nivelamento de entrevista (L4–L7) | [[Tópicos/14 - Trade-offs de Design]] |
| Pub/Sub | [[Tópicos/15 - Arquitetura Orientada a Eventos (EDA)]] |
| Saga (choreography vs orchestration, compensação) | [[Tópicos/19 - Saga Pattern]] |
| Transações distribuídas / 2PC vs Saga | [[Tópicos/19 - Saga Pattern]] |
| Forward vs Backward recovery / Pivot | [[Tópicos/19 - Saga Pattern]] |
| Transactional Outbox | [[Tópicos/19 - Saga Pattern]] e [[Tópicos/07 - Filas de Mensagens]] |
| Event Sourcing | [[Tópicos/16 - Event Sourcing e CQRS]] |
| CQRS (separar leitura/escrita) | [[Tópicos/16 - Event Sourcing e CQRS]] |
| Circuit Breaker | [[Tópicos/17 - Padrões de Resiliência]] |
| Database per Service / Polyglot Persistence | [[Tópicos/17 - Padrões de Resiliência]] |
| Visibility timeout / At-least-once / CDC | [[Tópicos/07 - Filas de Mensagens]] |
| Job Scheduler / processamento assíncrono em lote | [[Tópicos/20 - Exemplo Prático - Job Scheduler]] |
| Idempotency keys (implementação) | [[Tópicos/08 - CAP Theorem e Sistemas Distribuídos]] e [[Tópicos/24 - Idempotência e Deduplicação]] |
| Deduplicação (SET NX, dedupe store, chaves determinísticas) | [[Tópicos/24 - Idempotência e Deduplicação]] |
| Como sistemas reais funcionam (Netflix, Uber...) | [[Tópicos/18 - Estudos de Caso - Sistemas Reais]] |
| Rate limiting (Token/Leaky Bucket, Sliding Window, 429) | [[Tópicos/21 - Rate Limiting]] |
| Autenticação (JWT vs Session, Cookie, OAuth2) | [[Tópicos/22 - Autenticação e Autorização]] |
| Kafka vs RabbitMQ (qual escolher) | [[Tópicos/23 - Kafka vs RabbitMQ]] |
| EDA na prática (do's & don'ts, pub/sub em C#) | [[Tópicos/15 - Arquitetura Orientada a Eventos (EDA)]] |
| Payment Gateway / smart routing / reconciliação | [[Tópicos/25 - Exemplo Prático - Payment Gateway]] |
| Cartão de débito / PIN / balance check real-time | [[Tópicos/26 - Exemplo Prático - Debit Card Processing]] |
| O que quebra ao escalar (DB, cache, jobs, deploy) | [[Tópicos/27 - Escalando .NET para 1M de Usuários]] |
| Over-engineering / camadas que sobram / quando abstrair | [[Tópicos/28 - Arquitetura Pragmática (camadas que sobram)]] |
| N+1 query problem | [[Tópicos/29 - 28 Conceitos Essenciais (Referência)]] e [[Tópicos/27 - Escalando .NET para 1M de Usuários]] |
| Webhooks (vs polling, assinatura, retry) | [[Tópicos/29 - 28 Conceitos Essenciais (Referência)]] |
| Referência rápida dos 28 conceitos fundamentais | [[Tópicos/29 - 28 Conceitos Essenciais (Referência)]] |
