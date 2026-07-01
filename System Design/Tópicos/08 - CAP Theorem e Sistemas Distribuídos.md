# CAP Theorem e Sistemas Distribuídos

## O que é um Sistema Distribuído?

Um **sistema distribuído** é qualquer sistema que roda em múltiplos computadores conectados por uma rede. Sistemas distribuídos permitem escala e redundância que uma única máquina não consegue fornecer, mas trocam esse benefício pela complexidade que vem com redes não-confiáveis.

> *"A distributed system is one in which the failure of a computer you didn't even know existed can render your own computer unusable."* — Leslie Lamport

---

## A Rede: completamente diferente da memória

Quando você tem uma máquina, os componentes se comunicam pela **memória**. Acesso à memória leva nanossegundos. Há quase zero chance de uma leitura de memória falhar no meio.

Quando você tem múltiplas máquinas, elas precisam se comunicar pela **rede**. E a rede é uma besta completamente diferente:

| | Memória | Rede (mesmo datacenter) |
|---|---|---|
| Latência típica | ~100 nanosegundos | ~0.5 milissegundos |
| Diferença | 1x | **5.000x mais lento** |
| Pode falhar? | Raramente | Sim, frequentemente |
| Previsível? | Sim | Não |

**O que é um network hop?** Um hop é uma perna da jornada que um pacote de dados faz ao se mover de uma máquina para outra. Cada vez que um pacote passa por um dispositivo de roteamento (switch ou router), é um hop. Mais hops = mais latência.

---

## Network Partition

**O que é uma partição de rede?** Imagine seus dez servidores divididos em dois grupos por uma falha de rede. Os servidores do grupo A podem se comunicar entre si, mas não com o grupo B, e vice-versa. Nenhum grupo crashou — ambos estão saudáveis. Mas eles não conseguem se comunicar.

Isso é uma partição. É um dos modos de falha mais interessantes em sistemas distribuídos porque **não parece uma falha do lado de fora** — as máquinas estão rodando — mas o sistema está quebrado de forma sutil.

---

## O CAP Theorem

Formulado por Eric Brewer em 2000 e formalmente provado por Gilbert e Lynch em 2002.

**Um sistema distribuído pode garantir simultaneamente no máximo dois de três propriedades:**

### C — Consistency (Consistência)
Todo read retorna o write mais recente, ou um erro. Todo usuário vê os mesmos dados. Sem leituras stale, sem contradições.

### A — Availability (Disponibilidade)
Todo request recebe uma resposta (não um erro). O sistema está sempre respondendo, mesmo que a resposta possa estar levemente desatualizada.

### P — Partition Tolerance (Tolerância a Partição)
O sistema continua funcionando mesmo quando partes da rede falham e máquinas não conseguem se comunicar.

---

## A escolha real: C vs A

**Você não escolhe se tem Partition Tolerance.** Redes particionam. Não é uma questão de *se*, é uma questão de *quando*. Então na prática, todo sistema distribuído *deve* ser tolerante a partições.

Isso significa que a escolha real é entre **Consistency e Availability quando uma partição acontece**.

### O dilema bancário

Imagine um banco. Um cliente tem R$100. Ele saca R$80 de um ATM em São Paulo exatamente ao mesmo tempo que sua esposa saca R$80 de um ATM em Lisboa. A rede entre eles acabou de cair.

- **Opção A (CP):** Rejeite uma das transações. Uma delas recebe "desculpe, não consigo processar agora". A conta nunca fica negativa. Dados corretos, mas serviço está "fora do ar" da perspectiva do usuário.
- **Opção B (AP):** Permita ambas. Ambas as pessoas recebem seu dinheiro. O serviço fica no ar. Mas agora a conta está em R$-60. Os dados estão errados.

**Não existe Opção C** onde ambas as transações têm sucesso E o saldo está correto E o serviço fica no ar. A rede está fora. Você é forçado a escolher.

---

## Implicação prática

| Tipo | Garante | Sacrifica | Exemplo de uso |
|---|---|---|---|
| **CP** | Consistência | Disponibilidade | Banco, transações financeiras |
| **AP** | Disponibilidade | Consistência | Feed de social media, contadores de likes |

A escolha do banco de dados é frequentemente uma declaração sobre onde você se posiciona nesse trade-off.

---

## Eventual Consistency

A maioria dos sistemas reais não faz uma escolha binária. Eles **deslizam em um espectro**, escolhendo consistência para algumas operações e disponibilidade para outras.

**O que é Eventual Consistency?** Significa que se você parar de escrever em um sistema distribuído e esperar tempo suficiente, todas as réplicas vão convergir para o mesmo valor. Elas não vão concordar imediatamente. Mas eventualmente vão.

- Seu contador de likes no Twitter pode estar errado por um segundo. Ninguém é prejudicado.
- Para uma transação financeira, não é aceitável.

---

## Falhas de Rede: os 4 cenários

Quando você faz uma network call em um sistema distribuído, há **quatro** coisas que podem acontecer, não duas:

1. **Sucesso:** Request enviado, servidor recebe, processa, resposta retorna com sucesso
2. **Perda no envio:** Request enviado mas nunca chega (packet loss, cabo cortado)
3. **Perda na resposta:** Request chega, servidor processa, mas a resposta nunca volta (servidor crasha após processar, rede cai no caminho de volta)
4. **Timeout:** Request chega, servidor começa a processar, mas demora tanto que você desiste de esperar

**O caso mais tricky é o 3.** O servidor processou seu request. O trabalho aconteceu. Mas você nunca recebeu confirmação. Você não sabe se aconteceu ou não. A operação está em **estado desconhecido**.

---

## Timeout

Um **timeout** é quando você decide parar de esperar por uma resposta após certo tempo. Timeouts são necessários porque sem eles, você poderia esperar para sempre.

Mas criam um dilema: quando seu request dá timeout, você **não sabe** se o servidor recebeu e processou, ou se nunca chegou. Agir em qualquer das suposições pode estar errado.

---

## Idempotency

**O que é idempotência?** Uma operação é idempotente se fazê-la múltiplas vezes tem o mesmo efeito que fazê-la uma vez.

- Adicionar 1 a um número: **NÃO é idempotente** (fazer duas vezes dá resultado diferente)
- Setar um número para 5: **É idempotente** (fazer cem vezes, ainda termina com 5)

Se suas operações são idempotentes, você pode **retentá-las com segurança** sem se preocupar com double-processing.

**Exemplo prático:** O usuário clica em "pagar" e você não tem certeza se o pagamento foi processado, então tenta de novo. Se o primeiro pagamento foi processado e você retentar, você precisa garantir que o cliente não seja cobrado duas vezes.

**Solução:** Idempotency keys — um ID único em cada tentativa de pagamento. Se você ver o mesmo ID duas vezes, retorna a mesma resposta de antes sem cobrar novamente.

**Implementação típica:** antes de processar, consultar um store (ex: `idempotency_log` keyed por `saga_id`+`step`, ou um **Redis** com TTL curto para requests de API); se a key já existe, retornar o resultado cacheado sem reprocessar; senão, processar e gravar a key. Em filas, a **PK do banco** pode rejeitar duplicatas naturalmente.

Idempotência é o que torna seguras práticas de retry de toda a stack: entrega **at-least-once** em filas ([[07 - Filas de Mensagens]]), retries de passos numa **Saga** ([[19 - Saga Pattern]]) e re-submissões de jobs ([[20 - Exemplo Prático - Job Scheduler]]).

> **Aprofundamento** (chaves determinísticas, `SET NX` no Redis como gatekeeper, dedupe dual-layer, chaos testing por replay): [[24 - Idempotência e Deduplicação]].

---

## O Problema dos Dois Generais

Dois generais do exército tentam coordenar um ataque enviando mensageiros pelo território inimigo. O mensageiro pode ser capturado. Nenhum general pode saber se o outro recebeu sua mensagem. Então nenhum pode saber se deve atacar simultaneamente.

O problema **não tem solução perfeita** — e nem tem o equivalente em sistemas distribuídos. A idempotência é a prática de engenharia que nos deixa raciocinar sobre isso de forma mais segura.

---

## Ver também

- [[02 - Escalabilidade]]
- [[04 - Bancos de Dados]]
- [[05 - Replicação e Sharding]]
- [[07 - Filas de Mensagens]]
- [[14 - Trade-offs de Design]]
- [[16 - Event Sourcing e CQRS]]
- [[19 - Saga Pattern]]
- [[20 - Exemplo Prático - Job Scheduler]]
- [[24 - Idempotência e Deduplicação]]
- [[26 - Exemplo Prático - Debit Card Processing]]
