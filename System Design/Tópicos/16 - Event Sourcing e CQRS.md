# Event Sourcing e CQRS

Dois padrões desenhados para **trabalhar juntos** (o "power combo"). Event Sourcing dá um log de eventos imutável e append-only como fonte da verdade; CQRS usa esses eventos para construir múltiplos modelos de leitura otimizados.

---

## Event Sourcing

### O problema do CRUD tradicional

Em sistemas CRUD você armazena o **estado atual**. Quando algo muda, você sobrescreve:

```sql
UPDATE accounts SET balance = 70 WHERE id = 1;
```

O saldo anterior de $150 sumiu. O saque de $80? Sumiu. Você tem o estado atual e **nenhum histórico**.

### O que é Event Sourcing

Em vez de armazenar o estado atual, você armazena a **sequência de eventos** que levou a ele. O estado é derivado reproduzindo os eventos:

```
Event 1: AccountOpened    { initial_balance: $100, timestamp: 09:00 }
Event 2: MoneyDeposited   { amount: $50,  timestamp: 10:15 }
Event 3: MoneyWithdrawn   { amount: $80,  timestamp: 11:30 }

Saldo atual = $100 + $50 − $80 = $70
```

O log de eventos é **append-only e imutável** — você nunca deleta ou modifica, só adiciona.

> **Analogia:** seu extrato bancário. O banco não guarda só o saldo atual — guarda toda transação já feita, e o saldo é derivado dela. O **Git** também é event sourcing: cada commit é um evento, e seu working directory é o estado derivado do replay de todos os commits.

### Os quatro superpoderes

1. **Time travel (queries temporais)** — reproduza eventos até um timestamp para saber o estado exato em qualquer momento. Inestimável para debugar incidentes de produção.
2. **Audit logs gratuitos** — o audit log *é* o banco. Todo change é registrado com ator, timestamp e before/after. GDPR, SOC2, HIPAA ficam muito mais simples.
3. **Múltiplas projeções dos mesmos eventos** — o mesmo stream de `OrderPlaced`/`OrderShipped`/`OrderReturned` pode alimentar a página "histórico de pedidos", o dashboard "receita por região", o relatório "taxa de reembolso mensal", a visão "itens enviados hoje". Cada uma é uma *projeção* diferente, otimizada para seu padrão de query.
4. **Debugging e testes mais fáceis** — pegue os eventos de produção que causaram um bug e reproduza-os localmente. Reprodução exata do cenário.

### Os desafios

| Desafio | Solução |
|---|---|
| **Eventual consistency** — projeções atualizadas async | Aceite a janela de stale ou leia do write store para reads críticos |
| **Schema evolution** — eventos são imutáveis, mas evoluem | Estratégias de *upcasting* de eventos antigos para novos schemas |
| **Replay performance** — 10M eventos é lento de reproduzir | **Snapshots** periódicos: reproduza só a partir do último snapshot |
| **Querying é mais difícil** — não há coluna `status`, só eventos | Use projeções (é por isso que pareia com CQRS) |
| **Tooling** — ecossistema menor | EventStoreDB, Axon (Java), Marten (C# em Postgres) |

### Quando usar Event Sourcing

Use quando tiver requisitos fortes de: audit trails, queries temporais, domínios de negócio complexos com máquinas de estado intrincadas, ou múltiplos read models a partir dos mesmos dados. **Não use como default** — o custo de complexidade é real. Evite em CRUD simples sem necessidade de auditoria/replay.

---

## CQRS — Command Query Responsibility Segregation

### A observação central

Em quase todo sistema, **reads superam writes** drasticamente. O Twitter tem centenas de milhões de leituras de timeline por segundo, mas muito menos tweets novos. Usar o mesmo modelo para ler e escrever otimiza para **nenhum dos dois**:

- **Writes** precisam de normalização, consistência, regras de negócio
- **Reads** precisam de denormalização, velocidade, simplicidade

CQRS os separa por completo.

### Os dois lados

**Command Side (escrita)** — um "command" é uma intenção de mudar estado (`PlaceOrder`, `CancelSubscription`):

1. **Command handler** — valida, checa autorização, aplica regras
2. **Domain model** — aplica lógica, garante invariantes
3. **Write store** — normalizado, ACID (tipicamente Postgres)
4. **Emissão de evento** — publica eventos de domínio para o read side consumir

**Query Side (leitura)** — uma "query" é um pedido de dados (`GetOrderHistory`, `GetDashboardMetrics`):

1. **Query handler** — busca no read store
2. **Read store** — denormalizado, pré-computado (Redis, Elasticsearch, DynamoDB, MongoDB)
3. **Retorna instantâneo** — sem joins, sem lógica de negócio

O read store é mantido atualizado **ouvindo os eventos** do write side.

> **Analogia:** um restaurante. O *sistema da cozinha* (command side) lida com toda a complexidade — inventário, receitas, timing. O *quadro do menu* (query side) é uma exibição simples e otimizada do que está disponível. Ninguém pede ao banco da cozinha para gerar um menu bonito — há um sistema separado para isso, atualizado quando a cozinha muda.

### Exemplo concreto

**Write — comando `PlaceOrder`:** valida inventário, aplica cupons, cobra pagamento, escreve em schema normalizado no Postgres (`orders`, `order_items`, `payments`) e publica `OrderPlaced`.

**Read — histórico do cliente:** um event handler ouve `OrderPlaced`/`OrderShipped`/`OrderDelivered` e mantém um documento denormalizado por cliente no MongoDB:

```json
{
  "customerId": "user_123",
  "orders": [{
    "orderId": "ord_789",
    "status": "Delivered",
    "items": [{ "name": "Wireless Headphones", "price": "$99" }],
    "total": "$198"
  }]
}
```

A página "Meus Pedidos" é **uma única leitura de documento** — sem joins, sem SQL complexo, pré-computada e pronta.

### Escala independente

- Reads disparando por uma campanha? Escale o read store horizontalmente — o write store não é afetado.
- Writes precisam de throughput? Adicione write replicas — os read models não são afetados.
- Query lenta? Reconstrua o read model com outra tecnologia sem tocar no write side.

### O trade-off: eventual consistency

O read side é atualizado async via eventos. Há uma janela (ms a segundos) onde o read store está atrás do write store. Para a maioria dos casos isso é aceitável. Quando precisar de *read-your-own-write*, leia direto do write store para aquela query específica, ou use UI otimista.

---

## O combo: Event Sourcing + CQRS

Funcionam juntos por design:

- **Event Sourcing** dá o log imutável e append-only como fonte da verdade.
- **CQRS** usa esses eventos para construir múltiplos read models (projeções) sob medida.

Quer "Receita por categoria, últimos 30 dias"? Construa uma projeção que agrega eventos `OrderPlaced`. Quer "Customer lifetime value"? Outra projeção dos mesmos eventos. Os mesmos eventos, infinitas visões possíveis.

Esse combo está no coração de Domain-Driven Design (DDD) e é usado em sistemas financeiros, healthcare e qualquer domínio onde audit trails e regras complexas importam.

---

## Início pragmático

Você **não precisa de bancos separados** para começar CQRS — tabelas separadas (uma normalizada de escrita, uma denormalizada de leitura) já entregam ~80% do benefício. Comece simples, evolua sob pressão real.

---

## Fontes

- *"System Design Patterns You Should Master"*
- *"Event-Driven Architecture — Building Loosely Coupled Distributed Systems"*
- *"Architecture Patterns That Actually Scale in 2025"*

---

## Ver também

- [[15 - Arquitetura Orientada a Eventos (EDA)]]
- [[17 - Padrões de Resiliência]]
- [[04 - Bancos de Dados]]
- [[08 - CAP Theorem e Sistemas Distribuídos]]
- [[14 - Trade-offs de Design]]
