# Kafka vs RabbitMQ

Não é só um debate de ferramentas — é uma **decisão arquitetural** que afeta throughput, latência e resiliência. Kafka *parece* 10x mais rápido em produção; RabbitMQ ainda prospera em sistemas críticos. Nenhum dos dois está mentindo.

> A verdade desconfortável: a maioria dos times não escolhe o messaging system porque ele é objetivamente melhor — escolhe porque alguém já usou antes, ou um blog convenceu, ou "funcionava bem o suficiente" até o tráfego dobrar silenciosamente.

---

## Por que o problema aparece tarde demais

No começo tudo parece bem: poucos milhares de msgs/s, poucos consumers, carga previsível. RabbitMQ é elegante e intuitivo — exchanges roteiam limpo, acks dão conforto, latência baixa.

Aí o tráfego cresce, consumers se multiplicam, retries aumentam — e o broker passa a fazer **mais coordenação do que entrega**. Cada ack, decisão de roteamento e garantia de fila custa CPU e memória. O throughput para de escalar linearmente e o tuning vira um loop infinito de trade-offs. Kafka costuma entrar na conversa **depois que algo quebra**.

---

## A diferença de arquitetura (onde nasce o gap de velocidade)

### Kafka — log append-only
Kafka **não se comporta como uma fila convencional**. Mensagens são tratadas como um **log imutável, append-only** que consumers leem no próprio ritmo. Em vez de exigir ack por entrega, consumers apenas **rastreiam offsets**; producers escrevem **sequencialmente em disco** — algo que SOs modernos otimizam muito bem.

```
Producer → Partição Kafka (log append-only) → Offset do Consumer
                      ↓
              I/O sequencial em disco
```

Ganha em throughput por: **escrita sequencial em disco**, **zero-copy**, **batching**. Mensagens são escritas uma vez e lidas muitas. Consumer groups escalam horizontalmente com quase **zero coordenação no broker**.

### RabbitMQ — broker de mensagens
Faz **gerenciamento de mensagens em tempo real**: mensagem vai de exchange → fila → consumer, muitas vezes esperando em memória, exigindo confirmação, precisando ser re-enfileirada.

```
Producer → Exchange → Fila → Ack do Consumer
                  ↑
        estado em memória + roteamento
```

Ganha em **flexibilidade de roteamento** e **semântica de entrega** (exchanges, bindings, acks dão controle fino) — mas cada camada adiciona overhead.

> Kafka parece mais rápido porque faz **menos trabalho por mensagem**, não porque é magicamente otimizado.

---

## Números que batem com sistemas reais

Em pipelines de event streams / audit logs / analytics:

```
RabbitMQ sob carga sustentada:  ~80k msgs/s
Kafka com partições + batching:  ~800k msgs/s
```

Sobre **latência**: RabbitMQ costuma ter menor latência de **mensagem única em baixo volume**; Kafka mantém latência **previsível conforme o volume cresce**. Essa consistência é o que os times sentem como "10x mais rápido", mesmo com os números brutos em debate.

---

## Como escolher (com honestidade arquitetural)

| Escolha **Kafka** quando… | Escolha **RabbitMQ** quando… |
|---|---|
| Throughput domina o problema | Orquestração de workflow importa mais |
| Precisa de **replayability** (reler o log) | Processamento de **comandos** |
| Escala e event streaming | Semântica de entrega estrita é sagrada |
| Audit logs, analytics pipelines | Roteamento complexo (exchanges/bindings) |

- **Kafka é uma streaming platform primeiro.**
- **RabbitMQ é um message broker primeiro.**

O maior erro dos times é **forçar uma ferramenta a se comportar como a outra** — respeitar essa fronteira economiza meses de dor de tuning.

> Kafka abraça a realidade de que sistemas falham e consumers ficam para trás. RabbitMQ abraça a realidade de que mensagens importam e a semântica de entrega é sagrada. Siga a arquitetura, não o hype.

Ambos aparecem como ferramentas de fila em [[07 - Filas de Mensagens]] e como event bus em [[15 - Arquitetura Orientada a Eventos (EDA)]]. A escolha AP/latência ecoa o trade-off de [[08 - CAP Theorem e Sistemas Distribuídos]].

---

## Fontes

- *"Kafka vs RabbitMQ — Why One Is 10× Faster and the Other Won't Admit It"*

---

## Ver também

- [[07 - Filas de Mensagens]]
- [[15 - Arquitetura Orientada a Eventos (EDA)]]
- [[24 - Idempotência e Deduplicação]]
- [[08 - CAP Theorem e Sistemas Distribuídos]]
- [[18 - Estudos de Caso - Sistemas Reais]]
