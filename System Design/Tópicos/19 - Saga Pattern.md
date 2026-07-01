# Saga Pattern

Num monolito, você ganha **ACID de graça**: um banco, uma transação, se algo falha tudo dá rollback. Microsserviços quebram essa garantia. Ao criar um pedido você precisa coordenar **Order**, **Inventory**, **Payment** e **Shipping** — cada um com seu próprio banco. Não existe um transaction manager global cobrindo os quatro. Se Payment tem sucesso mas Inventory falha, você cobrou o cliente por algo que não pode entregar.

Esse é o **problema da transação distribuída**, e a **Saga** é a resposta moderna a ele.

---

## Por que não usar 2-Phase Commit (2PC)?

A resposta tradicional era o **Two-Phase Commit**: um coordenador pergunta a todos os participantes se podem "preparar" e, só quando todos confirmam, manda todos commitarem. Na prática o 2PC tem problemas sérios:

- **Bloqueia recursos** durante a fase de preparação (locks segurados)
- Exige **todos os serviços disponíveis simultaneamente**
- A **falha do coordenador** pode travar o sistema inteiro
- Vai contra a **autonomia** que microsserviços prometem

A Saga aceita que a consistência será **eventual** e projeta o sistema explicitamente em torno disso. Comparação na seção [Saga vs 2PC](#saga-vs-2pc).

---

## O que é uma Saga?

Uma Saga é uma **sequência de transações locais**. Cada passo executa uma transação local no banco de um único serviço. Em vez de uma grande operação atômica, você quebra a transação de negócio em passos menores que podem ter sucesso ou falhar independentemente.

A adição crítica são as **transações compensatórias**. Todo passo deve ter uma ação compensatória correspondente — um jeito de desfazer o que fez se algo mais adiante falhar. Se o passo 4 falha, a saga roda as compensações dos passos 3, 2 e 1 **em ordem reversa**, voltando o sistema a um estado consistente.

> **Compensação não é rollback.** Você não des-cobra um cartão revertendo uma linha do banco — você emite um **estorno**. A compensação é uma nova operação, que avança para frente e logicamente cancela a anterior. Ela deixa rastro, aparece em audit log, pode disparar seus próprios efeitos colaterais.

---

## Choreography vs Orchestration

A decisão arquitetural mais consequente da Saga: como os serviços são coordenados.

### Choreography (coreografia)

**Sem controlador central.** Serviços comunicam exclusivamente por eventos. Cada serviço sabe quais eventos escutar, faz sua transação local e publica um novo evento que o próximo serviço da cadeia consome.

Happy path de um pedido de e-commerce:

1. **Order** cria pedido pendente e publica `ORDER_CREATED`
2. **Inventory** escuta `ORDER_CREATED`, reserva estoque, publica `INVENTORY_RESERVED`
3. **Payment** escuta `INVENTORY_RESERVED`, cobra o cliente, publica `PAYMENT_PROCESSED`
4. **Shipping** escuta `PAYMENT_PROCESSED`, agenda entrega, publica `SHIPMENT_SCHEDULED`
5. **Order** escuta `SHIPMENT_SCHEDULED` e marca o pedido como confirmado

Se o pagamento é recusado, Payment publica `PAYMENT_FAILED` em vez de `PAYMENT_PROCESSED`. Inventory escuta isso e libera o estoque; Order marca o pedido como cancelado. **Cada serviço precisa tratar tanto o evento de sucesso quanto o de falha** do passo anterior.

| Prós | Contras |
|---|---|
| Acoplamento fraco (serviços só conhecem eventos) | Lógica de negócio espalhada por vários serviços |
| Alta disponibilidade (sem coordenador único) | Difícil de debugar (correlacionar logs por correlation ID) |
| Encaixa em sistemas event-driven (Kafka/RabbitMQ) | Risco de dependências cíclicas |
| Fácil adicionar participantes (basta assinar) | Difícil de testar (sobe a infra de eventos inteira) |

### Orchestration (orquestração)

Um **serviço dedicado** — o Saga Orchestrator — é responsável pelo workflow inteiro. Ele envia **comandos** a cada participante e espera respostas. É a única entidade que conhece a sequência completa. Os participantes não sabem nada da saga nem uns dos outros — apenas respondem a comandos.

O orchestrator é uma **máquina de estados**. A qualquer momento ele sabe: em que passo a saga está, qual foi o resultado de cada passo, quais compensações rodar se algo der errado. Persistir essa máquina de estados num banco torna a saga **resumível após um crash** — isso é o que dá confiabilidade.

| Prós | Contras |
|---|---|
| Visibilidade centralizada (workflow num lugar só) | Orchestrator vira **God object** se mal projetado |
| Gestão explícita de estado (consulte onde a saga está) | Acoplamento dos participantes ao protocolo de comandos |
| Debugging mais fácil (um lugar pra olhar) | Single point of failure (precisa ser HA) |
| Controle fino de timeout/retry por passo | Mais infra (deploy, escala, monitor do orchestrator) |
| Participantes mais simples (só respondem comandos) | |

> Muitos sistemas reais usam **os dois**: choreography para eventos de domínio, orchestration para sagas de processo de negócio.

---

## Os três tipos de transação numa Saga

| Tipo | Descrição |
|---|---|
| **Compensatable** | Passos que podem ser desfeitos via compensação. Todos antes do ponto de falha precisam ter compensação definida |
| **Pivot** | O "ponto sem volta". Uma vez commitado, a saga segue até o fim. Se falha, compensa tudo antes dele |
| **Retriable** | Passos depois do pivot, garantidos a eventualmente ter sucesso. Não precisam de compensação — a saga vai retentando |

Exemplo: depois que o pagamento é processado (pivot), agendar a entrega deve sempre ter sucesso eventualmente (com retries suficientes).

---

## Forward Recovery vs Backward Recovery

Quando um passo falha, há uma escolha fundamental: ir para trás ou para frente. A maioria dos engenheiros assume "compensa e dá rollback" — e isso está errado para uma classe grande de falhas.

- **Backward recovery** — compensa todos os passos anteriores e termina a saga em estado falho. Correto quando a falha é **final e intencional**: pagamento recusado, flag de fraude, item genuinamente fora de estoque.
- **Forward recovery** — retenta o passo falho até ter sucesso. Correto quando a falha é **transiente**: outage breve do serviço-alvo, partição que se resolve, rate limit que passa. Você já passou do pivot — não dá pra estornar só porque o Email Service ficou 30s fora.

**Árvore de decisão na falha:**

1. O passo é depois do pivot? → **Forward recovery obrigatório** (compensar desfaria ação financeira/legal já commitada)
2. Falha transiente (network, timeout, 503)? → **Retry com backoff exponencial e jitter**
3. Falha permanente (regra de negócio, 4xx, validação)? → **Compensa para trás**
4. Efeito colateral que não pode ser desfeito (email enviado, webhook disparado)? → **Forward recovery only** — projete como retriable-idempotente

Forward recovery e idempotência são acoplados: se o Email Service dá timeout e você não sabe se o email foi enviado, você precisa retentar — e o serviço precisa detectar a duplicata e suprimir o segundo envio.

---

## Idempotência — requisito inegociável

Sagas retentam passos. O broker pode entregar a mesma mensagem mais de uma vez. A rede dá timeout e o caller retenta. Por isso **todo passo da saga precisa ser idempotente** — processar o mesmo comando duas vezes produz o mesmo resultado que processá-lo uma vez.

A implementação padrão é uma **idempotency key**:

```
ANTES de processar: check idempotency_log WHERE saga_id = ? AND step = ?
SE encontrado: retorna resultado cacheado
SE não: processa transação, depois INSERT no idempotency_log
```

Sem idempotência, uma tempestade de retries cobra o cliente várias vezes, reserva estoque em duplicata, agenda envios duplicados. Não é teórico — é um incidente de produção esperando para acontecer. (Veja [[08 - CAP Theorem e Sistemas Distribuídos]].)

---

## A falta de isolamento — o problema mais sutil

Numa transação ACID, **isolation** significa que sua transação não vê o estado intermediário de outra concorrente. Com sagas essa garantia **não existe** — cada passo commita independentemente, então outra saga ou leitura externa pode observar o estado "no meio do caminho" (**dirty read** ao nível da saga).

A Saga troca **isolamento** por disponibilidade e escalabilidade. Você precisa projetar para esse trade-off explicitamente. Contramedidas:

| Contramedida | Como funciona |
|---|---|
| **Semantic lock** | Marca registros com flag "locked"/"pending" enquanto a saga processa. Outras sagas que encontram um registro travado esperam ou falham rápido. Lock liberado ao completar/compensar |
| **Pessimistic view** | Sempre reporta o estado mais conservador (`available - todas_as_reservas_pendentes`), mesmo que reservas possam ser liberadas |
| **Re-read before commit** | No passo pivot, relê o estado. Se mudou desde o início da saga, aborta e reinicia |

### Lost Update

Duas sagas leem o mesmo dado, ambas modificam com base na leitura, uma sobrescreve a outra:

- Estoque do Produto X = 10. Saga A lê 10, planeja reservar 6. Saga B lê 10, planeja reservar 8.
- A escreve `stock = 4`. B escreve `stock = 2`. Realidade: 14 unidades reservadas, só existiam 10.

Contramedida: **optimistic locking** — a linha carrega um `version`; o update inclui `WHERE version = ?`. Se a versão mudou desde a leitura, a escrita falha e a saga relê e retenta.

### Dirty Write

Mais raro e mais severo: duas sagas sobrescrevem o estado intermediário **não commitado** uma da outra. A compensação da Saga A não acha sua reserva para liberar — o dado foi sobrescrito. Contramedida: **semantic lock** com timeout (para lidar com sagas STUCK que nunca liberam).

---

## A máquina de estados e o estado STUCK

A saga sempre existe num estado bem definido. Isso a torna durável: se o orchestrator crasha e reinicia, ele lê o último estado persistido e resume.

O estado mais perigoso é **STUCK** — acontece quando a **própria compensação falha** (ex: Inventory está fora quando a saga tenta liberar estoque). Não pode ser resolvido automaticamente. O sistema precisa:

1. Mandar a falha para uma **Dead Letter Queue (DLQ)** para investigação
2. **Alertar** um engenheiro de plantão
3. Prover **tooling** para replay manual ou force-complete de passos individuais

> Construir bom tooling em torno de sagas travadas costuma ser deixado de lado — e é o que te mata às 2h da manhã. (DLQ em [[07 - Filas de Mensagens]].)

---

## Padrões de implementação

### Transactional Outbox (choreography)

Quando um serviço precisa publicar um evento como parte da sua transação local, ele escreve o evento numa tabela `outbox` **na mesma transação** que atualiza os dados de negócio. Um processo relay separado lê da outbox e publica no Kafka. Isso garante que o evento é publicado **se e somente se** a transação local teve sucesso.

> Sem outbox há um gap: o commit no banco tem sucesso mas o publish no Kafka falha — a saga trava silenciosamente, sem evento publicado.

### Correlation ID

Cada instância de saga ganha um ID único que flui por todo evento e comando da cadeia. Todo serviço carimba esse ID nos eventos de saída. É a sua salvação para rastrear uma saga ponta a ponta no stack de observabilidade.

### Frameworks de orquestração

| Framework | Característica |
|---|---|
| **Temporal** | Plataforma de execução durável. Você escreve a saga como função normal com `await`; o Temporal persiste cada passo e re-executa a função pelo histórico gravado quando o worker reinicia |
| **Axon** | Framework Java específico para sagas. Anota métodos com `@SagaEventHandler`, `@StartSaga`/`@EndSaga`. O framework cuida de persistência, roteamento e compensação |
| **AWS Step Functions** | Serviço gerenciado para workflows longos. Você define estados/transições num state machine JSON; cuida de retries, timeouts e execução paralela |

---

## Backpressure em choreography

O modo de falha escondido da choreography — não aparece em design review, aparece às 3h durante uma flash sale.

Em choreography, cada serviço publica eventos tão rápido quanto completa sua transação local. **Não há coordenador para regular o ritmo.** Quando um consumer downstream é mais lento que o producer upstream, eventos se acumulam no broker. O perigoso: **o sistema parece saudável do ponto de vista do producer** — pedidos sendo aceitos, eventos publicados — mas Inventory/Payment/Shipping processam um backlog de horas. O **consumer lag** do Kafka é seu alerta antecipado.

**Quatro mitigações:** escalar consumers (mais réplicas + mais partições), rate-limit nos producers (Order rejeita com 503 quando o lag passa um limite), circuit breaker no consumer, priority queues (premium vs standard em tópicos separados).

> Esse problema **não existe na orchestration** do mesmo jeito: o orchestrator manda um comando e espera a resposta antes do próximo — o ritmo é natural. Uma vantagem operacional subestimada da orquestração em escala.

---

## Saga vs Process Manager

Termos frequentemente confundidos, o que causa over-engineering real.

| | **Saga** | **Process Manager** |
|---|---|---|
| É | Participante de domínio | Mecanismo puro de roteamento |
| Possui dados? | Sim, escreve no banco, entende o negócio | Não possui dado de domínio nem registro |
| Compensa? | Sim — tem contexto para desfazer | Não pode compensar nada |
| Faz | "Order existe, está nesse estado, 'cancelar' significa X" | "Quando evento A chega, manda comando B pro serviço C" |

**Regra prática:** se a coisa precisa cancelar, estornar ou reverter operações → é uma saga. Se só sequencia operações fire-and-forget sem undo → é um process manager. Em e-commerce, **colocar o pedido** é saga (cancela, estorna, libera estoque); **comunicação pós-compra** (email de confirmação, atualizar CRM, pedir review em 7 dias) é process manager — não há nada a compensar se um email foi enviado.

---

## Nested Sagas (sub-sagas)

Conforme o sistema escala, sagas compõem. Uma saga pai pode disparar várias sagas filhas — sequencial ou paralelamente — e esperar os resultados. Exemplo canônico: **pedido de marketplace** com itens de três vendedores diferentes; cada fulfillment é uma saga própria.

- **A saga pai não commita até todas as filhas reportarem.** Se Vendor B falha, o pai compensa as filhas Vendor A e C que já tiveram sucesso
- **Compensações das filhas são disparadas pelo pai**, não automaticamente — o pai manda comando de compensação e espera todas confirmarem antes de se marcar COMPENSATED
- **Falhas das filhas sobem como resultado, não efeito colateral** — a filha reporta sucesso/falha; o pai decide
- **Fulfillment parcial é alternativa válida** ao rollback total (seguir com A e C, remover B do carrinho) — modele como estado separado na máquina de estados do pai

---

## Anti-patterns a evitar

1. **Banco compartilhado entre passos** — perde a soberania de dados que torna microsserviços significativos. Cada passo só acessa o banco do próprio serviço; cross-service vai pela API
2. **Sagas longas sem timeout** — todo passo precisa de timeout; sagas que esperam indefinidamente acumulam e consomem recursos
3. **Sagas finas demais** — read-modify-write num único serviço não precisa de saga; use transação local. Sagas são para **transações de negócio cross-service**
4. **Sem observabilidade** — uma saga que falha em silêncio é um pesadelo
5. **Saga para tudo** — sagas aceitam eventual consistency; se você precisa de atomicidade real (ex: dupla-entrada contábil), projete em torno de co-locação (mesmo banco/serviço)

---

## Observabilidade

Toda saga deve ser observável — é o que te avisa antes do cliente ligar.

- **Logging estruturado** (JSON) — logue cada transição com saga ID, passo, resultado, timestamp
- **Distributed tracing** (OpenTelemetry) — um span por passo; o trace mostra a timeline inteira
- **Métricas:** `saga_started_total`, `saga_completed_total`, `saga_compensated_total`, `saga_stuck_total` (gauge — **alerte imediatamente**), `saga_step_duration_seconds`, `saga_total_duration_seconds`
- **DLQ depth** — profundidade não-zero significa inconsistência de dados se acumulando

Taxa alta de compensação = problema sistêmico. Veja [[11 - Observabilidade]].

---

## Saga vs 2PC

| | **2PC** | **Saga** |
|---|---|---|
| Consistência | Forte (atômica) | Eventual |
| Isolamento | Sim | Não (precisa de semantic locks) |
| Locks | Segura recursos na fase prepare | Sem locks distribuídos |
| Disponibilidade | Baixa (todos precisam estar de pé) | Alta |
| Falha do coordenador | Trava o sistema | N/A (choreography) ou orchestrator HA |
| Encaixe em microsserviços | Ruim (acoplamento, co-locação) | Bom |

2PC foi projetado para bancos co-locados onde locks são baratos e falhas de rede raras. No mundo cloud-native, com serviços independentes e a expectativa de falhas parciais, 2PC é um passivo.

---

## Quando usar (e não usar)

**Use sagas quando:**
- A transação cobre **dois ou mais microsserviços**, cada um dono do seu banco
- A operação é **longa** (mais que poucos ms) — segurar locks causaria contenção
- Você consegue definir uma **compensação significativa** para cada passo
- O domínio tolera **eventual consistency** (uma janela breve de estado intermediário)

**Não use quando:**
- Todos os dados vivem **num único banco** → use transação local
- Você precisa de **isolamento estrito** (ninguém pode ver estado intermediário)
- A compensação é **impossível ou pouco clara**
- O workflow tem **menos de dois serviços**

> A Saga não torna transações distribuídas fáceis — nada torna. Mas as torna **honestas**: explícitas sobre seus modos de falha, sobre seu modelo de consistência e sobre o que custa obter resiliência entre fronteiras de serviço.

---

## Fontes

- *"Microservices Patterns — SAGA Pattern"*

---

## Ver também

- [[15 - Arquitetura Orientada a Eventos (EDA)]]
- [[17 - Padrões de Resiliência]]
- [[16 - Event Sourcing e CQRS]]
- [[07 - Filas de Mensagens]]
- [[08 - CAP Theorem e Sistemas Distribuídos]]
- [[10 - Microsserviços vs Monolito]]
- [[20 - Exemplo Prático - Job Scheduler]]
