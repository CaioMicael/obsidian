# 28 Conceitos Essenciais (Referência)

Nota de **referência rápida**: 28 conceitos fundamentais, cada um enquadrado pela **falha que ele previne** e pelo **trade-off** que introduz. Nada em sistemas distribuídos é grátis — toda técnica que compra performance, disponibilidade ou escala cobra em algum lugar.

> **Tese central:** a maioria dos outages vem de **pular um conceito básico**, não de faltar uma técnica esperta. Saber *quando* um conceito se aplica importa mais que saber *que* ele existe. A habilidade real é **diagnóstica**: identificar qual conceito o problema pede — e resistir a um mecanismo complexo antes de esgotar um simples (sharding antes de indexar, GraphQL sem necessidade, rewrite orientado a mensagens antes de perfilar).

Esta nota rastreia um request do cliente até o storage. Cada linha aponta para a nota que aprofunda.

---

## Parte I — Enviando o request

| # | Conceito | Falha que previne / papel | Trade-off | Aprofunda em |
|---|---|---|---|---|
| 1 | **Client-Server** | Assimetria de responsabilidade: cliente inicia e espera; servidor sempre disponível | — | [[01 - Fundamentos]] |
| 2 | **IP Addresses** | Endereço para alcançar o servidor (IPv4 esgotado → IPv6) | Apps nunca devem acoplar a IPs | [[08 - CAP Theorem e Sistemas Distribuídos]] |
| 3 | **DNS** | Indireção nome→IP repointável; diretório distribuído e hierárquico | **Propagação/TTL**: mudanças demoram a alcançar todos os resolvers (baixe o TTL *antes* de mudar) | [[09 - CDN]] |
| 4 | **Reverse Proxy** | Ponto de entrada único e endurecido (TLS termination, roteamento, cache, WAF, LB) | Componente extra na borda | [[03 - Load Balancing]] |
| 5 | **Latency** | Tempo request→resposta; distância física impõe piso (~2/3 da luz na fibra) | Não se conserta com código mais rápido — só aproximando o trabalho do usuário | [[14 - Trade-offs de Design]] |
| 6 | **HTTP/HTTPS** | Protocolo stateless request-response; TLS dá cifra, integridade, autenticação | HTTP/1.1→/2→/3 (QUIC) reduzem round-trips | [[01 - Fundamentos]] |
| 7 | **APIs** | Contrato/abstração: input definido → output definido, independente da implementação | Dor de integração quando a promessa quebra | [[01 - Fundamentos]] |
| 8 | **REST** | Recurso-orientado, stateless, verbos HTTP; uniforme e cacheável | **Over/under-fetching** (granularidade fixa) | [[01 - Fundamentos]] |
| 9 | **GraphQL** | Cliente pede exatamente os campos; colapsa múltiplos round-trips | Cache mais difícil, complexidade no servidor, controle de custo (depth limits) | [[14 - Trade-offs de Design]] |

---

## Parte II — Armazenando os dados

| # | Conceito | Falha que previne / papel | Trade-off | Aprofunda em |
|---|---|---|---|---|
| 10 | **Databases** | Durabilidade, consistência, concorrência, query eficiente | Componente **mais resistente a mudança** (é o estado do negócio) | [[04 - Bancos de Dados]] |
| 11 | **SQL vs NoSQL** | SQL: ACID, relações; NoSQL: escala/flexibilidade sacrificando regras | Escolha por padrão de acesso, não por lealdade a um lado | [[04 - Bancos de Dados]] |

---

## Parte III — Escalando o sistema

| # | Conceito | Falha que previne / papel | Trade-off | Aprofunda em |
|---|---|---|---|---|
| 12 | **Vertical Scaling** | Aumentar a máquina; simples, sem mudança de arquitetura | Teto de hardware, custo não-linear, **SPOF** | [[02 - Escalabilidade]] |
| 13 | **Horizontal Scaling** | Adicionar máquinas; remove o teto, melhora disponibilidade | Traz LB, estado externalizado, replicação/CAP; exige stateless | [[02 - Escalabilidade]] |
| 14 | **Load Balancers** | "Qual servidor atende?" + **health checking** (transforma potencial em disponibilidade real) | **Session affinity** como correção é frágil — externalize o estado | [[03 - Load Balancing]] |
| 15 | **Database Indexing** | Evita full table scan (B-tree, busca logarítmica) | Escritas mais lentas, storage maior; FK sem índice é erro clássico | [[04 - Bancos de Dados]] |
| 16 | **N+1 Query** | 1 query + N queries no loop → centenas em produção | Invisível em dev; **eager loading** resolve; use asserções de contagem | [[04 - Bancos de Dados]] · [[27 - Escalando .NET para 1M de Usuários]] |
| 17 | **Caching** | Guarda resultado caro em storage rápido (cache-aside + TTL) | **Invalidação** (2 cópias), **thundering herd** — jitter + coalescing | [[06 - Cache]] |
| 18 | **Replication** | Primary-replica: escala de leitura + disponibilidade (promove réplica) | **Replication lag** → read-your-writes routing | [[05 - Replicação e Sharding]] |
| 19 | **Sharding** | Particiona por linhas (shard key); remove teto de tamanho | Cross-shard joins caros, rebalanceamento difícil, **hotspots**; só após esgotar índice/cache/replicação | [[05 - Replicação e Sharding]] |
| 20 | **Vertical Partitioning** | Particiona por **colunas**; separa hot/cold, menos I/O | Bom para tabelas largas que acumulam campos | [[05 - Replicação e Sharding]] |
| 21 | **Denormalization** | Duplicação controlada para evitar joins em read paths quentes | Escritas mais lentas/arriscadas (atualizar em vários lugares) | [[04 - Bancos de Dados]] · [[16 - Event Sourcing e CQRS]] |

---

## Parte IV — Mantendo o sistema distribuído honesto

| # | Conceito | Falha que previne / papel | Trade-off | Aprofunda em |
|---|---|---|---|---|
| 22 | **CAP Theorem** | Sob partição, escolha C **ou** A. CP rejeita (consistência); AP responde (disponibilidade + eventual consistency) | Todo sistema distribuído já fez essa escolha, articulada ou não | [[08 - CAP Theorem e Sistemas Distribuídos]] |
| 23 | **Blob Storage** | Arquivos grandes fora do banco (S3/buckets); banco guarda só metadata + URL | Anti-pattern: conteúdo de arquivo em coluna do banco | [[09 - CDN]] |
| 24 | **CDN** | Edge servers cacheiam perto do usuário → mata latência de distância | Melhor para assets estáticos; ganho grande, custo baixo (config) | [[09 - CDN]] |
| 25 | **WebSockets** | Conexão persistente **bidirecional** para real-time (vs polling desperdiçador) | Conexões consomem recursos e complicam escala horizontal (backplane) | [[14 - Trade-offs de Design]] |
| 26 | **Webhooks** | Provider avisa o consumer quando o evento ocorre (vs polling) | Exige **autenticar** (assinatura) + tolerar **duplicatas** (retry) | [[24 - Idempotência e Deduplicação]] |
| 27 | **Idempotency** | Duplicatas são **esperadas**; operação repetida = mesmo efeito (idempotency key) | Disciplina: aplicar em **todo** ponto de mudança de estado sob retry | [[24 - Idempotência e Deduplicação]] |
| 28 | **Rate Limiting** | Impede um ator mal-comportado (às vezes seu próprio bug) de virar downtime; 429 | Algoritmos trocam precisão por simplicidade (Fixed/Sliding/Token Bucket) | [[21 - Rate Limiting]] |

---

## Como os conceitos se encaixam

Um request precisa:
1. **Chegar ao servidor certo** — resolvido por **DNS**, filtrado pelo **reverse proxy**, distribuído pelo **load balancer**.
2. **Ser servido eficientemente** — respondido do **cache** quando possível, acelerado por **índices**, assets via **CDN**.
3. **Ter os dados armazenados adequadamente** — relacional ou não por padrão de acesso, **replicado** para escala de leitura, **sharded** só quando o tamanho exige.
4. **Permanecer correto entre máquinas** — aceitando o trade-off do **CAP**, tornando operações **idempotentes**, aplicando **rate limiting**.
5. **Suportar comunicação real-time** onde necessário — via **WebSockets** e **webhooks**.

> Cada conceito é uma resposta diferente à mesma pergunta recorrente: **o que quebra quando este sistema cresce?** Nenhum é difícil isolado — a habilidade é escolher o certo e resistir ao complexo antes de esgotar o simples.

---

## Fontes

- *"28 Core System Design Concepts, Explained Through the Failures They Prevent"*

---

## Ver também

- [[12 - Framework de Design]]
- [[14 - Trade-offs de Design]]
- [[18 - Estudos de Caso - Sistemas Reais]]
- [[21 - Rate Limiting]]
- [[24 - Idempotência e Deduplicação]]
