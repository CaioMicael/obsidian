# Framework de Design

Quando você enfrenta um problema de system design — em uma entrevista ou na vida real — uma abordagem estruturada evita que você se perca.

---

## O Framework: 7 Passos

### 1. Clarificar Requisitos

Distingua **requisitos funcionais** (o que o sistema deve fazer) de **não-funcionais** (escala, latência, disponibilidade).

Perguntas essenciais:
- Quantos usuários? Quantos requests por segundo no pico?
- É read-heavy ou write-heavy?
- Qual é a janela aceitável de perda de dados?
- Quais são as SLAs de disponibilidade?

### 2. Estimar Capacidade

Cálculos back-of-envelope ancoram o design na realidade. Estime:
- **Storage:** tamanho do dado × usuários × período de retenção
- **Bandwidth:** QPS × tamanho médio do request
- **Memory:** qual percentagem dos dados é "quente" e pode ser cacheada?

**Exemplo rápido:**
- 10 milhões de usuários
- 100 requests/usuário/dia = 1 bilhão de requests/dia = ~11.500 req/s
- Se cada resposta tem 1KB → ~11.5 MB/s de bandwidth de saída

### 3. Definir o Modelo de Dados

- Quais são as entidades centrais?
- Quais são os padrões de acesso?
- Isso informa diretamente a escolha do banco e o schema.

### 4. Desenhar a Arquitetura de Alto Nível

Comece com os componentes (clients, load balancers, services, databases, caches, queues) e o fluxo de dados entre eles. **Desenhe antes de se aprofundar em qualquer componente.**

```
Client → CDN → Load Balancer → App Servers → Cache → DB
                                    ↓
                              Message Queue → Workers
```

### 5. Deep Dive nos Componentes Críticos

Identifique os componentes sob mais stress e os desenhe cuidadosamente. É aqui que você discute:
- Estratégias de sharding
- Políticas de caching
- Configurações de replicação
- Design de contratos de API

### 6. Endereçar Bottlenecks e Failure Modes

- Qual é o Single Point of Failure?
- O que acontece se o banco primário cai?
- E se o cache está frio após um restart?
- **Design para a falha, não apenas para o happy path.**

### 7. Escalar o Design

Caminhe por como o sistema evolui de 1.000 para 1.000.000 para 100.000.000 usuários. O que quebra primeiro? Como você corrige?

---

## Os Três Tipos de Gargalo

Todo gargalo em um sistema é um problema de compute, storage ou rede:

### Compute (Processamento)
*Problema: trabalho demais para processar*

Soluções:
- Mais servidores
- Algoritmos melhores
- Empurrar trabalho para os clientes (onde possível)
- Deferir trabalho com message queues

### Storage (Armazenamento)
*Problema: dados demais ou reads/writes demais*

Soluções:
- Caching (para reads)
- Read replicas (para escala de reads)
- Sharding (para escala de writes)
- Repensar o modelo de dados

### Network (Rede)
*Problema: dados demais se movendo, muito lentamente, por muitos hops*

Soluções:
- CDN (mover dados para mais perto dos usuários)
- Compressão (reduzir tamanho dos dados)
- Batching de requests (reduzir round-trips)
- Denormalização (uma query busca tudo que você precisa)

---

## O que é Denormalização?

Em um banco normalizado, dados são armazenados sem redundância: informação de usuário em uma tabela, informação de pedido em outra, e você faz um join quando precisa de ambas.

Em um banco denormalizado, você armazena dados redundantes para tornar reads mais rápidos: uma tabela com todos os campos já combinados. Você troca mais storage e writes mais complexos por reads mais simples e rápidos.

---

## Pensamento de Primeira Princípio vs. Pattern Matching

Há uma tentação em entrevistas de system design de tratar sistemas como puzzles com respostas corretas. *"Desenhe um URL shortener. Aqui estão os componentes que você precisa."*

Isso não é design thinking. É **pattern matching**.

Design thinking real começa com perguntas:

- **O que estamos tentando alcançar?** (Quais são os requisitos, e quais importam mais?)
- **O que pode dar errado?** (Onde estão os failure modes? O que acontece quando um componente falha?)
- **Para o que estamos otimizando?** Latência? Throughput? Consistência? Custo? Você não pode ter os quatro.
- **Em qual escala realmente estamos?** Desenhar para um milhão de usuários quando você tem cem é otimização prematura. Construa a coisa mais simples que funciona, depois escale o que realmente se torna um gargalo.

---

## Leituras recomendadas

- **Post-mortems reais:** AWS, Cloudflare, Stripe e outros publicam post-mortems detalhados quando seus sistemas falham. São os documentos mais educativos da área.
- **Google SRE Book** — disponível gratuitamente online
- **Designing Data-Intensive Applications** (Martin Kleppmann) — o livro de referência da área

---

## Ver também

- [[01 - Fundamentos]]
- [[02 - Escalabilidade]]
- [[13 - Exemplo Prático - URL Shortener]]
