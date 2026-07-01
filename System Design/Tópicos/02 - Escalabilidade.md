# Escalabilidade

## Conceitos base

### Capacity (Capacidade)
**Capacity** é a quantidade de trabalho que seu sistema consegue processar em um dado período antes que algo ruim aconteça.

Cada request pede ao hardware que faça trabalho físico real:
- O processador executa instruções
- O disco gira para encontrar dados
- A placa de rede envia e recebe bytes

Cada componente tem um teto físico. Quando requests chegam mais rápido do que a máquina consegue processar, o trabalho começa a se acumular.

### Throughput
**Throughput** é quanto trabalho é feito por unidade de tempo. Se seu servidor processa 500 requests por segundo, esse é o throughput. Pense numa estrada: throughput é quantos carros passam por um ponto por hora.

### Latency
**Latency** é o tempo entre "eu pedi algo" e "eu recebi de volta".

Latência importa porque humanos têm pouca tolerância para espera. Pesquisas do Google mostram que usuários começam a abandonar páginas que demoram mais de 3 segundos para carregar.

### Queuing
Quando uma máquina atinge sua capacidade, o OS segura os requests recebidos em uma pequena área de espera enquanto o servidor se recupera. Mas essa área de espera também tem limites. Uma vez cheia, novos requests começam a ser rejeitados.

**Queuing** = "Não consigo processar isso agora, vou esperar."

---

## Vertical Scaling (Scale Up)

Significa tornar **uma máquina maior** — mais CPUs, mais RAM, disco mais rápido.

**Vantagens:**
- Simples de implementar
- Sem mudanças de código
- Sem nova complexidade

**Desvantagens:**
- Tem um teto: o servidor mais poderoso que o dinheiro compra eventualmente será insuficiente
- Introduz um **Single Point of Failure (SPOF)**

### O que é SPOF?
Um Single Point of Failure é qualquer componente cujo falha derrubaria todo o sistema. Se seu app inteiro roda em um servidor e esse servidor pegar fogo (isso já aconteceu), seu app fica fora do ar. Sem backup, sem fallback, zero disponibilidade até o hardware ser consertado.

---

## Horizontal Scaling (Scale Out)

Significa rodar **múltiplas máquinas** e distribuir o trabalho entre elas. Em vez de um servidor grande, você tem dez menores. Cada um processa uma fração da carga.

**Vantagens:**
- Teoricamente ilimitado — você pode continuar adicionando máquinas
- Resolve o problema do SPOF: se uma máquina morrer, as outras continuam

**Desvantagens:**
- Introduz uma classe completamente nova de problemas — distribuídos e muito mais difíceis

Quando você passa de uma máquina para várias, você introduziu um canal de comunicação não-confiável (a rede) que é ordens de magnitude mais lento e muito menos previsível do que o que você tinha antes.

---

## Stateless Servers

Para aproveitar o horizontal scaling, os servidores precisam ser **stateless**.

**O que significa stateless?** Um servidor stateless não lembra nada sobre requests anteriores. Cada request contém todas as informações necessárias para processá-lo. O servidor processa, retorna a resposta, e esquece tudo.

Se os servidores são stateless, qualquer request pode ir para qualquer servidor — você ganha flexibilidade total na distribuição de carga.

Mas sua aplicação ainda precisa de state. Onde ele vai? Para um lugar compartilhado que todos os servidores podem acessar: o **banco de dados**.

**O problema de sessão (Stickiness):** Se o state fica em um servidor específico, todo request daquele usuário precisa ir para aquele servidor. Isso se chama *session affinity* e é um pesadelo para horizontal scaling.

---

## Ver também

- [[03 - Load Balancing]]
- [[04 - Bancos de Dados]]
- [[08 - CAP Theorem e Sistemas Distribuídos]]
