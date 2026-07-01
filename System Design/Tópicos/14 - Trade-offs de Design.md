# Trade-offs de Design

System design **não é sobre saber a resposta certa** — é sobre saber qual trade-off fazer e por quê. Entrevistadores de empresas top não testam memorização; eles observam se você consegue raciocinar sobre forças que competem entre si, sob pressão.

> *"System design is not about knowing the right answer. It's about knowing which tradeoff to make, and why."*

Cada trade-off abaixo é uma **lente** — aplicada no momento certo de uma discussão de design, ela sinaliza a profundidade de pensamento que separa um engenheiro sênior de um arquiteto.

---

## 1. Vertical vs Horizontal Scaling

| | Vertical (scale up) | Horizontal (scale out) |
|---|---|---|
| **O que é** | Mais poder numa máquina (CPU, RAM, disco) | Mais máquinas distribuindo a carga |
| **Prós** | Simples, sem mudança de código, sem latência de rede | Escala virtualmente ilimitada, tolerante a falhas |
| **Contras** | Teto rígido, SPOF | Exige app stateless, load balancer, gestão de sessão |
| **Quando** | Produtos em estágio inicial, BDs sob carga moderada, sistemas legados | Alta disponibilidade, picos de tráfego, sobreviver a falhas de nó |

A maioria dos sistemas em escala termina horizontal — mas muitos **começam vertical** porque é mais rápido de entregar. Detalhes em [[02 - Escalabilidade]].

---

## 2. Concurrency vs Parallelism

- **Concorrência** é lidar com múltiplas tarefas ao mesmo tempo — não necessariamente executá-las simultaneamente. Um thread alternando contexto enquanto espera I/O.
- **Paralelismo** é executar múltiplas tarefas no exato mesmo instante, usando múltiplos núcleos de CPU.

| | Concorrência | Paralelismo |
|---|---|---|
| **Ideal para** | Tarefas I/O-bound (rede, BD, disco) | Tarefas CPU-bound (processamento, ML) |
| **Memória** | Baixo overhead (modelo async) | Maior consumo |
| **Risco** | Não ajuda em CPU-bound | Race conditions com estado compartilhado |

Use **concorrência** para web servers, API gateways, qualquer coisa esperando rede ou disco. Use **paralelismo** para processamento de imagem, data crunching, inferência de ML — computação que satura um núcleo.

---

## 3. Push vs Pull

- **Push:** o servidor envia dados aos clientes assim que estão disponíveis.
- **Pull:** clientes perguntam periodicamente ao servidor por novos dados.

| | Push | Pull |
|---|---|---|
| **Prós** | Baixa latência, eficiente com eventos frequentes | Simples de implementar e debugar, cliente controla o ritmo |
| **Contras** | Servidor gerencia conexões e rastreia subscribers, backpressure difícil | Desperdício quando updates são raros (polling), latência = intervalo |
| **Quando** | Notificações real-time, dashboards ao vivo, chat | Batch jobs, sync periódico, atraso aceitável |

Muitos sistemas maduros **combinam os dois**: consumers do Kafka fazem *pull* das mensagens, mas o sistema faz *push* dos eventos para dentro do Kafka. Veja [[15 - Arquitetura Orientada a Eventos (EDA)]].

---

## 4. Stateful vs Stateless

- **Stateless:** não guarda dados de sessão entre requests. Cada request carrega todo o contexto (ex: JWT). Qualquer servidor atende qualquer request.
- **Stateful:** lembra interações anteriores. A sessão fica num servidor específico (sticky sessions).

| | Stateless | Stateful |
|---|---|---|
| **Prós** | Escala horizontal trivial, fácil de reiniciar sem perda | Contexto rico, lookups rápidos, fácil revogar acesso |
| **Contras** | Tokens podem ficar grandes, difícil invalidar server-side | Sticky routing complica o LB, falha de nó perde a sessão |

Default para **stateless** em REST APIs e microsserviços. Use **stateful** para contexto de sessão complexo, estado de multiplayer real-time, ou sequências de transações financeiras. Se precisar de stateful, **externalize o estado** para Redis/cache distribuído — assim os nós continuam intercambiáveis. Mais em [[02 - Escalabilidade]].

---

## 5. Long Polling vs WebSockets

- **Long Polling:** baseado em HTTP. O cliente envia um request, o servidor segura a conexão aberta até haver dados, responde, e o cliente imediatamente reconecta.
- **WebSockets:** conexão TCP persistente, full-duplex (bidirecional).

| | Long Polling | WebSockets |
|---|---|---|
| **Prós** | Funciona em qualquer lugar com HTTP, fallback simples | Real-time verdadeiro, baixo overhead após handshake |
| **Contras** | Maior latência por mensagem, churn de conexão | Gestão de conexões persistentes em escala, LB precisa de sticky/pubsub |
| **Quando** | Infra de WebSocket indisponível, fallback gracioso | Chat, jogos multiplayer, trading ao vivo, edição colaborativa |

A maioria dos sistemas modernos pareia **WebSockets com um message broker** (ex: Redis Pub/Sub) para fazer fan-out de mensagens entre várias instâncias de servidor.

---

## 6. Strong vs Eventual Consistency

- **Strong consistency:** após um write, qualquer read de qualquer nó retorna o valor atualizado.
- **Eventual consistency:** permite divergência temporária; todos os nós convergem, mas não imediatamente.

Isso conecta diretamente ao **CAP theorem**: durante uma partição de rede você deve escolher entre Consistência ou Disponibilidade.

| | Strong | Eventual |
|---|---|---|
| **Prós** | Comportamento previsível, sem reads obsoletos | Alta disponibilidade, baixa latência |
| **Contras** | Maior latência (coordenação), menor disponibilidade em partições | App precisa lidar com conflitos e dados obsoletos |
| **Quando** | Saldos bancários, reserva de assentos, baixa de inventário | Feeds sociais, visualização de perfil, contadores de analytics |

> O DynamoDB usa **eventual por padrão**, mas oferece reads fortemente consistentes a custo extra — essa flexibilidade é algo que entrevistadores adoram discutir.

Aprofunde em [[08 - CAP Theorem e Sistemas Distribuídos]].

---

## O mindset de entrevista

O sinal real que entrevistadores buscam não é se você escolhe vertical ou horizontal, push ou pull. É se você consegue **articular as forças** puxando em cada direção e fazer uma escolha defensável dadas as constraints.

Framework prático:

1. Quais os requisitos de escala? (usuários, RPS, volume de dados)
2. Quais os requisitos de latência?
3. O que quebra se o sistema ficar temporariamente inconsistente?
4. Qual o custo da falha vs o custo da complexidade?
5. O que o time tem capacidade de operar?

**Nivelamento por senioridade:**

| Nível | Comportamento |
|---|---|
| **L4** | Escolhe uma abordagem e a implementa |
| **L5** | Consegue comparar duas opções |
| **L6** | Proativamente levanta trade-offs que o entrevistador ainda não perguntou |
| **L7** | Enquadra o design inteiro em torno de risco de negócio e constraints organizacionais antes de tocar na arquitetura |

---

## Fontes

- *"7 System Design Tradeoffs That Decide Your Interview Level"*

---

## Ver também

- [[02 - Escalabilidade]]
- [[08 - CAP Theorem e Sistemas Distribuídos]]
- [[12 - Framework de Design]]
- [[15 - Arquitetura Orientada a Eventos (EDA)]]
