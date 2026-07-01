# Filas de Mensagens (Message Queues)

Nem toda operação precisa ser completada de forma síncrona dentro do ciclo de vida de um único HTTP request. Algumas operações **podem e devem acontecer de forma assíncrona**:

- Enviar um email
- Processar um upload de vídeo
- Atualizar um modelo de recomendação
- Gerar um relatório em PDF
- Atualizar índices de busca
- Fazer calls para APIs externas

Message queues são o mecanismo que torna isso possível.

---

## O que é uma Message Queue?

Uma **message queue** é um buffer que armazena mensagens (trabalho a ser feito) entre o componente que cria o trabalho e o componente que o executa.

```
Producer                Queue              Consumer
   |                      |                   |
   |-- coloca mensagem --> |                   |
   |   (retorna imediatamente)                |
   |                      | <-- pega mensagem |
   |                      |    (processa)     |
```

- O **producer** coloca uma mensagem na fila e retorna imediatamente
- Um ou mais **consumers** pegam mensagens da fila e as processam independentemente
- O producer não precisa esperar o trabalho terminar

É como um restaurante: o garçom (producer) anota seu pedido e coloca um ticket no balcão da cozinha. O cozinheiro (consumer) pega o ticket e prepara a comida. O garçom não fica parado ao lado do cozinheiro assistindo cada prato ser feito — ele vai atender mais mesas.

---

## Benefícios

### Resilience (Resiliência)
Se um consumer crai, a **mensagem permanece na fila**. Quando um novo consumer sobe, ele pega a mensagem e a processa. Nada é perdido.

### Load Smoothing (Suavização de Carga)
Se você recebe um burst repentino de requests (ex: spike após um lançamento), a **fila absorve o burst**. Os consumers processam no próprio ritmo. O trabalho vai demorar mais para completar, mas nada crasha por sobrecarga repentina.

### Retry Logic
Se um consumer falha ao processar uma mensagem, a **mensagem volta para a fila** e pode ser reprocessada. Você ganha retry automático sem precisar construir isso você mesmo.

### Async UX
O usuário não espera pelo trabalho lento. Você responde: *"Recebemos seu request, vamos te emailar quando estiver pronto."* Usuários surpreendentemente aceitam isso se as expectativas são comunicadas corretamente.

---

## Decoupling

Uma das grandes vantagens é o **desacoplamento** entre producer e consumer:
- **Escalam independentemente**: você pode ter 1 producer e 10 consumers, ou vice-versa
- **Implantam independentemente**: mudanças em um não afetam o outro
- **Falham independentemente**: se o consumer cair, o producer continua funcionando

---

## Ferramentas populares

| Ferramenta | Características |
|---|---|
| **RabbitMQ** | Feature-rich, suporta múltiplos protocolos, ótimo para workloads complexos |
| **Apache Kafka** | Alta throughput, log persistente, ideal para streaming de eventos |
| **AWS SQS** | Managed service, simples, sem servidor para gerenciar |
| **Redis** | Pode ser usado como queue simples, além de caching |

> **RabbitMQ vs Kafka** é a escolha mais comum aqui: RabbitMQ é um *message broker* (roteamento fino, semântica de entrega, comandos); Kafka é uma *streaming platform* (log append-only, throughput, replayability). Comparação completa em [[23 - Kafka vs RabbitMQ]].

---

## Quando NÃO usar

- Quando o resultado é necessário imediatamente para a resposta ao usuário
- Quando a ordem das operações é crítica e complexa de gerenciar
- Quando a latência adicional é inaceitável

---

## Visibility timeout e entrega at-least-once

Em filas como AWS SQS, quando um consumer pega uma mensagem ela fica **invisível** para os outros por um período (o **visibility timeout**) — não é deletada ainda. O consumer só a remove ao terminar o processamento.

- **Distribuição sem locking:** como a mensagem fica invisível, dois workers não pegam o mesmo trabalho — sem contenção, ao contrário do `SELECT FOR UPDATE` no banco.
- **Crash recovery automático:** se o worker crasha, ele nunca deleta nem estende o timeout → a mensagem **reaparece** e outro worker pega.

O trade-off é **entrega at-least-once**: se o worker crasha *depois* de fazer o trabalho mas *antes* de deletar, a mensagem reaparece e o trabalho roda de novo. Por isso o processamento **deve ser idempotente** (veja [[08 - CAP Theorem e Sistemas Distribuídos]]).

---

## CDC: banco como fonte da verdade + fila

Quando o banco precisa ser a fonte da verdade mas os consumers querem pegar trabalho sem fazer poll direto no banco, **dual-write** (escrever no banco *e* na fila) é arriscado — se um tem sucesso e o outro falha, você fica inconsistente.

A solução é **Change Data Capture (CDC)**: o serviço escreve **só no banco**; o CDC lê o write-ahead log e publica as mudanças na fila. Garante consistência (se está no banco, chega na fila) e desacopla os consumers do banco. Exemplo aplicado em [[20 - Exemplo Prático - Job Scheduler]]. Variante transacional no nível da aplicação: o **Transactional Outbox** ([[19 - Saga Pattern]]).

---

## Padrões relacionados

### Dead Letter Queue (DLQ)
Uma fila separada para mensagens que falharam repetidamente. Permite investigar falhas sem bloquear o processamento normal. Padrão comum: retry com **backoff exponencial** por N tentativas, depois move para a DLQ (falhas permanentes vão direto, sem desperdiçar retries).

### Fan-out
Uma mensagem é publicada uma vez e **múltiplos consumers** a recebem (ex: uma notificação de pagamento pode ser processada pelo serviço de email, o serviço de analytics, e o serviço de auditoria simultaneamente).

### Filas por tipo de trabalho
Separar jobs longos dos curtos em filas distintas evita que tarefas demoradas segurem as rápidas atrás delas. Combine com clusters de consumers por grupo para paralelizar (veja [[20 - Exemplo Prático - Job Scheduler]]).

---

## Ver também

- [[02 - Escalabilidade]]
- [[10 - Microsserviços vs Monolito]]
- [[08 - CAP Theorem e Sistemas Distribuídos]]
- [[15 - Arquitetura Orientada a Eventos (EDA)]]
- [[17 - Padrões de Resiliência]]
- [[19 - Saga Pattern]]
- [[20 - Exemplo Prático - Job Scheduler]]
- [[23 - Kafka vs RabbitMQ]]
- [[24 - Idempotência e Deduplicação]]
