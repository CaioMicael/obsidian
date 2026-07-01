# Escalando um Sistema .NET para 1M de Usuários — o que quebrou primeiro

Um estudo de caso concreto: um sistema **ASP.NET Core + EF Core + SQL Server + Redis + workers** que cresceu de um monólito limpo até 1 milhão de usuários. Ele **não falhou de uma vez** — falhou em **camadas**. A cada nível de tráfego, suposições invisíveis viraram avisos e depois incidentes de produção.

> A maior lição: **escala não cria a maioria dos problemas — ela expõe os que já existiam.** Sistemas quebram nas fronteiras entre suposição e realidade.

Complementa os fundamentos de [[02 - Escalabilidade]], [[11 - Observabilidade]] e [[18 - Estudos de Caso - Sistemas Reais]] com o *como* de um sistema real.

---

## 1. O banco foi o primeiro gargalo

Não foi o Kestrel nem o load balancer — foi o **banco**, sob **pressão de leitura** (usuários navegando, não escrevendo). Sintomas: 100ms → 500ms → 1s, CPU do SQL subindo, connection pool saturando, timeouts em pico.

Nenhuma query era obviamente ruim — eram **muitas queries levemente ineficientes**. Correções de **query hygiene** (EF Core):
- `AsNoTracking()` em leituras read-only.
- **Projeção para DTO** em vez de carregar entidades inteiras.
- **Paginação** obrigatória.
- Revisar índices com base em query plans reais (`EXPLAIN`/plano de execução); remover `Include` desnecessários.
- Separar **hot reads** (cachear / mover para read models otimizados).
- Monitorar slow queries, CPU, connection pool.

Conecta com [[04 - Bancos de Dados]], [[15 - Arquitetura Orientada a Eventos (EDA)]] e o **N+1 problem** de [[29 - 28 Conceitos Essenciais (Referência)]].

---

## 2. Falta de paginação machucava tudo

Endpoints de lista retornavam **tudo** — inofensivo com 20 registros, desastre com milhares. Resposta grande afeta o pipeline **inteiro**: mais memória alocada, serialização JSON lenta, banda, parsing no cliente, logs mais pesados.

- **Page-based** para listas normais; **cursor-based** para feeds/streams grandes (o `Skip` fica caro pois o banco ainda escaneia muitas linhas).
- **Page size default + máximo** (`Math.Clamp(pageSize, 1, 100)`).
- Contrato retorna metadados: `hasNextPage`, `pageSize`, `nextCursor`.

> Endpoints ilimitados são risco de produção. Toda lista deve ter limite **desde o dia 1**, mesmo com dataset pequeno hoje.

---

## 3. Cache ajudou, depois criou problemas

Redis derrubou a carga do banco — e trouxe novos bugs (ver [[06 - Cache]]):
- **Invalidação:** dados stale, usuários vendo valores antigos.
- **Chaves inconsistentes:** `product:{id}` vs `products:{id}`; esquecer o **tenant ID** num sistema multi-tenant → vazamento de dados.
- **Cache stampede:** chave popular expira e todos batem no banco de uma vez.
- **Over-caching** sem regra clara.

Correções: **categorias de cache** (ref. estática vive mais; dados de usuário TTL curto; sensível/volátil não cacheia); **cache key builder central e tenant-aware**; **jitter** nos TTLs; lock + memória local para hot keys; métricas de hit/miss/latência.

---

## 4. Background jobs — o gargalo escondido

Mais usuários = mais emails, notificações, relatórios, webhooks. Jobs empilhando, concorrência descontrolada estourando limites de providers, jobs grandes que retentavam do zero, e **não-idempotência** (retry mandava email duplicado).

Correções: **filas separadas** por criticidade (pagamento > analytics), **limitar concorrência** por tipo, **quebrar jobs grandes** em chunks, retry explícito, **checagem de idempotência** (checar se o email já foi enviado / o message ID já foi tratado). Dashboards de fila, tempo, retries, saúde do worker.

> Background **não** significa sem-importância. São workflows de produção — merecem o mesmo cuidado das APIs. Veja [[07 - Filas de Mensagens]], [[24 - Idempotência e Deduplicação]] e [[20 - Exemplo Prático - Job Scheduler]].

---

## 5. Serviços externos derrubavam o sistema todo

Providers de email, pagamento, analytics: confiáveis "na maioria das vezes" não basta em escala. Problemas: **latência** em pico, **propagação de falha** (analytics não-crítico derrubando request de usuário), **retry storms**, **timeouts ausentes** (consumindo thread/connection pool).

Correções: **classificar** calls (crítico no request path, resto para background); **timeout em todo HttpClient**; **retry com backoff exponencial**; **circuit breaker** ([[17 - Padrões de Resiliência]]); **fallback** (recomendação falha → itens populares; email falha → registro completa e retenta depois); **typed `HttpClient` via `IHttpClientFactory`**.

---

## 6. Logging ficou caro e barulhento

Log volume explodiu: **custo** de storage/ingestão, **performance** (serializar objetos grandes em hot paths), **signal-to-noise** ruim em incidentes, e risco de logar **dados sensíveis** (tokens, PII).

Correções: padrões de logging (structured, payloads pequenos), debug desligado em produção, **redação** de campos sensíveis, não logar request body por default, **correlation IDs**, **sampling** de logs de alto volume, migrar contagem/duração para **métricas** em vez de logs.

> Logs não são grátis: custam dinheiro, storage, atenção e às vezes performance. Bom logging é **intencional**. Base para [[11 - Observabilidade]].

---

## 7. Auth virou hot path

Todo request protegido faz validação de token, transformação de claims, checagem de permissão/role/tenant — às vezes com **lookup no banco por request**. Problemas: checks caros, **claims grandes** (cookies enormes reenviados sempre), permissões **stale** ao cachear, lógica de autorização espalhada.

Correções: **centralizar políticas** em `AuthorizationHandler`; cachear permissões com **TTL curto**; **permission versioning** (muda a versão → invalida cache); reduzir claims ao essencial; separar **autenticação** (quem é) de **autorização** (o que pode). Conecta com [[22 - Autenticação e Autorização]].

---

## 8. Deploy virou mais arriscado que o código

Em escala, um deploy ruim curto afeta milhares. Problemas: **startup lento** (tráfego concentra em menos instâncias), **migrations** que travam tabelas grandes, **incompatibilidade** entre versão antiga e nova em rolling deploy, mudanças de config arriscadas.

Correções: **zero-downtime**; **health checks** precisos (**liveness** vs **readiness**); separar migration do deploy; **expand-and-contract** (adiciona coluna → deploya código que usa → remove coluna antiga depois); backfills grandes em background; **feature flags** (soltar código sem ativar feature; desligar sem rollback).

---

## 9. Observabilidade não era boa o suficiente

Viam **sintomas, não causas**. Faltava **correlação** entre sistemas (request → mensagem → worker → provider → banco) e **métricas de negócio** (quantos pedidos travados, pagamentos retentando).

Correções: três camadas — **logs** estruturados com correlation ID, **métricas** (duração, erro, fila, cache hit, latência de dependência), **traces** distribuídos. **Alertas por impacto no usuário** (fila longa *+* mensagem velha = usuários esperando), dashboards por **jornada** (registro, checkout, pagamento).

> Você não escala o que não consegue ver. Aprofunda [[11 - Observabilidade]].

---

## 10. Arquitetura precisava de fronteiras antes de mais servidores

Adicionar servidores não conserta **arquitetura confusa** — às vezes piora (mais conexões, mais cache traffic, mais workers). O problema era **acoplamento**: Orders sabia demais sobre Payments, Reporting consultava tabelas operacionais direto.

Correção: **fronteiras**, não microsserviços imediatos. Primeiro **limpar o monólito** (módulos claros: Orders, Payments, Notifications, Reporting), reduzir acesso cross-module ao banco, **contratos entre módulos**, alguma comunicação por eventos. Reporting e Notifications foram separados logicamente primeiro (padrões de leitura diferentes / naturalmente assíncrono). Ecoa [[10 - Microsserviços vs Monolito]] e [[28 - Arquitetura Pragmática (camadas que sobram)]].

> Antes de microsserviços, adicione **fronteiras**. Antes de servidores, remova **acoplamento**. Antes de complexidade, entenda o **domínio**.

---

## A lição

Escalar não é um grande rewrite — é uma **série de decisões de engenharia práticas feitas antes do sistema estar sob pressão**. Prepare cedo: pagine antes de precisar, meça queries antes que doam, cacheie intencionalmente, projete jobs como workflows, coloque timeouts, estruture logs, monitore métricas de negócio, use feature flags, defina fronteiras de módulo. O framework (.NET) aguenta grandes sistemas — mas não salva você de queries ineficientes, fronteiras obscuras, retries inseguros ou deploy ruim.

---

## Fontes

- *"We Hit 1M Users — Here's What Broke First in Our .NET System"*

---

## Ver também

- [[02 - Escalabilidade]]
- [[06 - Cache]]
- [[11 - Observabilidade]]
- [[07 - Filas de Mensagens]]
- [[24 - Idempotência e Deduplicação]]
- [[22 - Autenticação e Autorização]]
- [[28 - Arquitetura Pragmática (camadas que sobram)]]
- [[10 - Microsserviços vs Monolito]]
- [[18 - Estudos de Caso - Sistemas Reais]]
