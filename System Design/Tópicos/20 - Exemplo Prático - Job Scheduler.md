# Exemplo Prático: Job Scheduler

Um **Job Scheduler** é um padrão fundamental de arquitetura distribuída: processar trabalho pesado e previsível — uma **task** — de forma **assíncrona**, separado das requests diretas do cliente. Essencial para processos longos: computações em lote, geração de relatórios, operações complexas de banco. O resultado volta ao cliente via poll de API ou atualização no banco.

Como no [[13 - Exemplo Prático - URL Shortener]], começamos simples e deixamos cada requisito não-funcional forçar a evolução da arquitetura.

---

## 1. Requisitos

**Funcionais:**
- Executar um job imediatamente ou de forma recorrente
- Checar o status do job

**Não-funcionais:**
- Alta disponibilidade (SLA 99,99%)
- Submissão consistente — o cliente espera **read-after-write consistency**
- Tolerante a falhas — jobs falhos são retentados e depois vão para uma **DLQ**
- Baixa latência de processamento ≤ 5s (assumindo job rápido)
- Escalável a **15.000 jobs/segundo**

**Fora de escopo (deliberadamente):** rate limiting, autenticação/autorização dos clientes, cancelamento de jobs.

---

## 2. As APIs (comece pela ponta de uso)

### Submissão: `POST /api/v1/jobs`

```json
POST /api/v1/jobs
{
  "taskId": "task123",        // lógica/código predefinido a executar
  "schedule": "0 9 * * *",    // opcional: CRON. Se omitido, roda imediatamente
  "parameters": { "param1": "value1" }
}
```

Como é um processo assíncrono que entrega o trabalho a uma fila em background, a API retorna **`202 Accepted`** (não `201 Created`). O `201` é reservado para recursos **prontos para uso imediato** na resposta; `202` diz "request aceito, processamento ainda não concluído".

```json
202 Accepted
{ "id": "job1234" }
```

### Status: `GET /api/v1/jobs/{jobId}`

```json
{
  "id": "job1234",
  "status": "PENDING",   // PENDING, RUNNING, COMPLETE, FAILED
  "createdAt": "2025-12-05T10:00:00Z",
  "startedAt": "...", "finishedAt": "...",
  "retriesAttempted": 0,
  "finalResult": { },     // se COMPLETE
  "errorMessage": "..."   // se FAILED
}
```

---

## 3. Entidades centrais

| Entidade | Descrição |
|---|---|
| **Task** | Conjunto predefinido de lógica (`TaskId` PK, `TaskClass`) |
| **Job** | A definição do job submetido |
| **JobExecution** | Uma instância/execução do job |
| **User** | Quem submete |

> Evite definir schema detalhado nesta fase — leva a discussão de campos e índices que trava o avanço no high-level design. Apresente primeiro o quadro arquitetural completo.

---

## 4. Design inicial (a solução simples)

Separamos **Job** (definição) de **JobExecution** (instância). Para manter simples, tentamos deixar o **Worker** cuidar do scheduling, eliminando um serviço Scheduler dedicado.

**Fluxo:**
1. Usuário submete via API
2. A API faz uma transação no banco: adiciona linha em `Job` e, olhando o cron (ou não), uma linha em `JobExecution` em `PENDING`
3. Quando um worker faz poll de jobs `PENDING`, lê o job, marca `RUNNING` e — na mesma transação — insere a próxima execução em `JobExecution`
4. Worker atualiza o banco quando o job termina ou falha

**Banco: PostgreSQL** — pelos requisitos de consistência e transações entre tabelas, é encaixe natural. Índices: PK em `jobId` na tabela Job; em JobExecution, PK no `id`, índice BTREE em `jobId`, e índice BTREE composto em (`startTime`, `status`) — assumindo worker fazendo poll de todos os `PENDING` desde certo tempo.

---

## 5. Deep dive: rodando contra os requisitos não-funcionais

### Observação 1: Alta disponibilidade

Redundância em cada camada: LB, API Gateway, serviços, bancos. Duas réplicas do primário permitem **failover** se o master cai. Um cluster de workers faz poll por trabalho; os nós enviam **heartbeats** a um serviço gerenciador de cluster que sobe novos workers para retomar/dividir a carga. Esse serviço é HA, com nó ativo escolhido por **leader election**. (Veja [[02 - Escalabilidade]], [[05 - Replicação e Sharding]].)

### Observação 2: Consistência (read-after-write)

O Job service escreve no primário e o status é **sempre lido do primário** → garante read-after-write. As réplicas mantêm o estado para promoção em failover. Servir reads das réplicas seria possível se o replication lag fosse pequeno, mas ler do primário significa que o read traffic **não escala horizontalmente** — para um scheduler, onde checagens de status são raras comparadas ao volume de submissão/execução, é um trade-off aceitável.

### Observação 3: Tolerância a falhas — o problema do polling no banco

Dois modos de falha distintos: **crash de worker** e **falha de execução**.

**Crash de worker.** Um worker pega um job, marca `RUNNING`, e crasha no meio. O job fica preso em `RUNNING` sem worker ativo. Abordagens ingênuas e suas limitações:

- *Transação longa segurando o lock:* um crash dá rollback no status. Não escala — bancos têm limite de transações concorrentes, e locks longos degradam performance
- *Rastrear `worker_id` no registro:* ao subir, o worker procura jobs de workers mortos. Caro — todo worker precisa conhecer os nós inativos e fazer query contra eles

Ambas brigam com o problema fundamental: **o banco não foi feito para coordenação de trabalho distribuído.** Pior, para evitar dois workers pegando o mesmo job, cada um usa `SELECT FOR UPDATE`, travando linhas — isso cria **contenção** e vira gargalo conforme o número de workers cresce.

**Solução: Message Queue.**

1. *Distribuição de trabalho:* workers puxam mensagens independentemente. Uma mensagem fica invisível para outros workers até o **visibility timeout** expirar ou o worker deletá-la. Sem contenção, sem locking.
2. *Recuperação de crash:* se o worker crasha, ele nunca estende o visibility timeout nem deleta a mensagem → ela **reaparece** e outro worker pega.

Trade-off: entrega **at-least-once** — um job pode executar mais de uma vez (worker crasha após executar, antes de deletar). Logo, **jobs devem ser idempotentes** ou ter dedupe. (Veja [[07 - Filas de Mensagens]], [[08 - CAP Theorem e Sistemas Distribuídos]].)

**Falha de execução.** Erros transientes (timeout de rede, indisponibilidade temporária) → worker retenta com **backoff exponencial**. Após N tentativas (ex: 3), o job vai para a **DLQ** para inspeção/alerta. Falhas permanentes (input inválido, recurso ausente) → DLQ imediata, sem desperdiçar retries.

### Observação 4: Consistência durável — CDC em vez de dual-write

O banco deve ser a fonte da verdade, mas os workers precisam pegar jobs sem fazer poll direto no banco. Como conectar os dois?

- **Dual-write** (Job service escreve no banco *e* na fila) é problemático: se o banco tem sucesso mas a fila falha, o job é registrado mas nunca executa; o inverso significa job que executa sem registro. Qualquer inconsistência é inaceitável.
- **Change Data Capture (CDC):** o Job service escreve **só no banco**. O CDC monitora o **write-ahead log** do Postgres e publica as mudanças de `JobExecution` na fila. Workers consomem da fila, executam e escrevem o status de volta no banco.

Vantagens do CDC:
- **Garante consistência** — se está no banco, chega na fila
- **Desacopla** os workers do banco para pickup
- Aproveita o **visibility timeout** da fila para recuperação de crash

Trade-off: ~100ms de latência adicional entre submissão e pickup — bem dentro do requisito de ≤5s. *Nota: o CDC captura só os novos inserts de `JobExecution` (PENDING); atualizações de status dos workers vão direto ao banco e não são re-enfileiradas, evitando loops de feedback.*

### Observação 5: Latência ≤ 5s

Latência ponta a ponta = **write rápido na API + lag do CDC (~100ms) + tempo de trânsito na MQ + tempo de pickup do worker**. Como o write é rápido e as operações de fila são de baixa latência, fica bem dentro dos 5s, limitado primariamente pelo insert inicial.

### Observação 6: Escalar a 15.000 jobs/s

Se cada job leva ~1 min, precisamos de capacidade concorrente alta (teoricamente 15.000 × 60 nós em qualquer segundo). Como conseguir tantos nós é caro, **containerize os workers** e adicione conforme necessário. Estratégias:

- **Particionar a tabela Job por `jobType`** ajuda reads e writes (sharding se passar de 15k/s, mas não deve ser necessário agora)
- **Uma fila por grupo de job types** + cluster de workers por grupo → paraleliza
- **Jobs longos numa fila separada** → os curtos são processados muito mais eficientemente sem ficar atrás dos longos

### Observação 7: Idempotência em dois pontos

| Ponto | Mecanismo |
|---|---|
| **Submissão via API** | Cliente fornece uma **idempotency key** (hash dos argumentos). O servidor usa um **Idempotency Key Store (Redis)** guardando a key por ~1 min para barrar duplicatas de retries do cliente |
| **Leitura/escrita na MQ** | A **PK do banco** rejeita duplicatas |

---

## 6. Schedule: deixe o worker ou um Scheduler dedicado?

Inicialmente o worker, ao pegar o job, olhava o cron e inseria a próxima `JobExecution` na mesma transação que atualiza o status. Problemas: lookup extra do schedule (mitigável por denormalização), e pode submeter um job futuro que **conflita com uma execução ainda em andamento** (mitigável checando se há outra rodando antes de iniciar a futura).

A evolução final é um **Scheduler service HA** dedicado:

1. Nova tabela **JobSchedule** (`jobId`, `nextRuntime`) com índice BTREE em `nextRuntime` (indexar o cron string em si não ajuda)
2. Para job recorrente, a API insere em `Job` e `JobSchedule`; para job imediato, insere direto em `JobExecution` (ficando visível ao CDC)
3. O Scheduler faz poll da `JobSchedule` e adiciona o próximo runtime à `JobExecution`, deixando o CDC publicá-lo na fila

> **Design final:** para sustentar 15k/s, o Job Service faz um write **mínimo só na tabela Job**. A decisão de inserir em `JobSchedule` (recorrente) ou `JobExecution` (imediato) é delegada a um **worker assíncrono que consome o stream do CDC**, eliminando a carga transacional de alta latência da API.

---

## 7. Arquitetura final

```
Cliente ──POST /jobs──> ┌──────────────┐
                        │ Load Balancer │
                        └──────┬───────┘
                        ┌──────┴───────┐
                        │ API Gateway   │
                        └──────┬───────┘
                        ┌──────┴───────┐
                        │ Job Service   │ ── write mínimo ──┐
                        └──────────────┘                    ▼
                                              ┌──────────────────────┐
        GET /jobs/{id} ──(lê do primário)───> │ PostgreSQL (Primary)  │
                                              │  Job / JobExecution    │
                                              │  JobSchedule           │
                                              └───┬───────────┬────────┘
                          replicação ────────────┘           │ WAL
                          ┌──────────────┐                   ▼
                          │ Replica ×2    │           ┌─────────────┐
                          └──────────────┘           │     CDC      │
                                                      └──────┬──────┘
        ┌── Scheduler (HA, leader election) ───────────────┤ (poll JobSchedule
        │     poll nextRuntime → JobExecution               │  → JobExecution)
        │                                                   ▼
        │                                         ┌──────────────────┐
        │                                         │  Message Queue(s) │ ── DLQ
        │                                         │  (por grupo/tipo) │
        │                                         └─────────┬────────┘
        │                                          ┌────────┴────────┐
        │                                          ▼        ▼        ▼
        │                                     [Worker] [Worker] [Worker]  (containers)
        └───────── heartbeats ◄──── Cluster Manager ◄──────┘  └─ escreve status no Primary
```

---

## A lição

O job scheduler "simples" tocou em: **assíncrono (202 Accepted)**, message queue com **visibility timeout** para distribuição e crash recovery, **at-least-once → idempotência**, **CDC** para evitar dual-write mantendo o banco como fonte da verdade, **DLQ** com backoff, **leader election** para HA do scheduler, e **particionamento por tipo** para escala.

> O trade-off central, como sempre: aceitar uma pequena **latência assíncrona** (o lag do CDC) em troca de ganhos enormes em **escalabilidade de escrita** e **alta disponibilidade**.

---

## Fontes

- *"System Design — Design a Job Scheduler"*

---

## Ver também

- [[07 - Filas de Mensagens]]
- [[13 - Exemplo Prático - URL Shortener]]
- [[08 - CAP Theorem e Sistemas Distribuídos]]
- [[05 - Replicação e Sharding]]
- [[12 - Framework de Design]]
- [[11 - Observabilidade]]
- [[19 - Saga Pattern]]
