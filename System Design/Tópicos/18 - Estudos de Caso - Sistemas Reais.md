# Estudos de Caso — Sistemas Reais

A melhor forma de internalizar system design não é decorar teoria — é **fazer engenharia reversa de produtos reais** que você usa todo dia. Conceitos abstratos como sharding, caching e load balancing deixam de ser construções teóricas e viram soluções concretas para problemas que empresas já resolveram.

> *"Stop reading textbooks. Study the systems you use every day."*

Dezoito estudos de caso que explicam ~90% do que você encontra em produção.

---

## Infraestrutura central

### URL Shortener
Ensina hash functions, tratamento de colisão e indexação de banco. Você descobre por que **Base62** produz URLs mais curtas que hexadecimal, e que um simples key-value store basta para bilhões de URLs quando bem indexado. Em escala, gerar códigos únicos entre servidores distribuídos exige **Snowflake IDs** ou coordenação via ZooKeeper — introdução a geração de ID distribuído. Walkthrough completo em [[13 - Exemplo Prático - URL Shortener]].

### Amazon S3
Object storage parece simples até considerar **durabilidade**: S3 promete 99,999999999% (onze noves). Como? Replicação entre múltiplas AZs, checksums para detectar corrupção e verificação contínua em background. S3 ensinou a indústria sobre trade-offs de eventual consistency — versões antigas retornavam dados obsoletos após writes; a moderna oferece strong read-after-write consistency.

---

## Sistemas de alta escala

### YouTube e MySQL
Escalou para 2,49 bilhões de usuários **mantendo MySQL**, desafiando a sabedoria de que NoSQL é obrigatório nessa escala. O segredo: sharding agressivo por video ID e caching extensivo. Metadados batem no cache primeiro, depois nos bancos shardeados; os arquivos de vídeo ficam em object storage distribuído. Prova que bancos relacionais escalam se você particiona de forma inteligente. Veja [[05 - Replicação e Sharding]].

### Meta's Serverless Functions
11,5 milhões de chamadas de função por segundo exigem repensar o **cold start**: containers pré-aquecidos, virtualização leve e scheduling esperto que roteia para instâncias já quentes. Lição: execução stateless e os trade-offs entre isolamento, startup time e eficiência de recursos.

---

## Real-time e mensageria

### Kafka
Revolucionou mensageria tratando **logs como cidadãos de primeira classe**. Em vez de deletar mensagens após consumo, retém por períodos configuráveis; consumers rastreiam seu próprio offset independentemente. Essa inversão habilita replay, múltiplos consumers independentes e exactly-once. Veja [[07 - Filas de Mensagens]] e [[15 - Arquitetura Orientada a Eventos (EDA)]].

### Slack
Chat real-time em escala exige WebSocket para entrega instantânea, persistência para histórico e detecção de presença. O desafio: milhões de conexões concorrentes mantendo ordenação por canal. Solução: **sharding por canal** (toda mensagem de um canal vai pro mesmo servidor), Redis para presença e fila para entrega offline.

---

## Sistemas financeiros e transacionais

### Stripe e Idempotência
Prevenir cobranças duplicadas é crítico. Stripe usa **idempotency keys** (IDs únicos de request): se o cliente faz retry por timeout de rede, Stripe detecta o ID duplicado e retorna o resultado original sem cobrar duas vezes.

```python
def process_payment(amount, idempotency_key):
    existing = db.get(idempotency_key)
    if existing:
        return existing.result          # já visto: retorna original
    result = charge_card(amount)
    db.set(idempotency_key, result, ttl=24_hours)
    return result
```

Aplica-se além de pagamentos: qualquer operação onde retry seguro importa. Veja [[08 - CAP Theorem e Sistemas Distribuídos]].

### Stock Exchange Matching
HFT exige latência em **microssegundos**: order books em memória com estruturas lock-free, co-location para proximidade física e kernel bypass networking. O matching engine mantém filas de compra/venda, casa por prioridade preço-tempo e transmite confirmações. O extremo da otimização de performance.

---

## Plataformas sociais e de conteúdo

### Twitter Timeline
Gerar timeline personalizada para centenas de milhões de usuários. A abordagem ingênua (buscar todos os tweets, ordenar, retornar top N) não escala. Solução: **fan-out on write** (ao tweetar, espalha para a timeline de todos os seguidores). Para celebridades com milhões de seguidores, usa **fan-out on read**. Híbrido que equilibra custos de leitura e escrita.

### Reddit Voting
O algoritmo de **hot ranking** equilibra recência e popularidade (upvotes, downvotes, tempo de submissão). Caching agressivo em camadas: front pages de subreddits cacheadas, páginas de post cacheadas, contadores de voto atualizados async. Aguenta picos quando posts viralizam. Veja [[06 - Cache]].

### Tinder Geospatial
Encontrar usuários próximos exige indexação geoespacial (**geohashing** ou R-trees). Ao dar swipe, o sistema consulta um raio ao redor da sua localização, filtra por preferências e aplica ranking. Ensina spatial databases e a diferença entre distância euclidiana e de direção.

---

## Engenharia em escala massiva

### Uber Driver Matching
Casar passageiros com motoristas próximos em tempo real: queries geoespaciais, ETAs preditivos, balanceamento oferta-demanda. A 1,1 milhão de requests/s no pico, usa in-memory data grids e **sharding por região geográfica** — cada cluster de cidade faz seu próprio matching, evitando gargalo global. Ensina geo-partitioning e isolamento regional.

### Google Docs
Edição colaborativa real-time exige **Operational Transformation (OT)** para reconciliar edits concorrentes. Se A insere texto na posição 10 e B deleta na posição 5, o sistema ajusta posições para manter consistência. WebSocket para sync instantâneo e last-write-wins para propriedades simples como formatação.

---

## Entrega de conteúdo e mídia

### Spotify
**Predictive caching** agressivo: o cliente prevê o que você tocará a seguir (ordem da playlist, histórico) e faz prefetch, reduzindo latência de segundos para milissegundos. Backend usa CDNs para conteúdo popular e P2P para faixas menos comuns. Veja [[09 - CDN]].

### WhatsApp
Bilhões de mensagens diárias com um time pequeno exige **simplicidade**. Construído em Erlang (processos leves, fault tolerance) — cada conexão é um processo, tornando concorrência natural. Mensagens fluem por servidores FreeBSD com processamento mínimo. Prioriza confiabilidade sobre features.

---

## Sistemas a nível de plataforma

### AWS Scaling
Auto-scaling groups, elastic load balancers e deploys multi-região emergiram da operação de varejo da Amazon. O insight-chave: **cattle vs pets** — tratar servidores como descartáveis, não únicos. Com infra imutável e infrastructure-as-code, habilita elastic scaling de verdade.

### ChatGPT
Embora proprietário, provavelmente usa **model sharding** entre GPUs, request batching para eficiência e caching extensivo de queries comuns. Precisa lidar com picos imprevisíveis e manter contexto de conversa.

---

## O payoff do reconhecimento de padrões

Depois de estudar esses sistemas, padrões emergem:

- **Cache invalidation** aparece em todo lugar
- **Sharding** surge de formas diferentes em bancos, filas e serviços geo-distribuídos
- **Rate limiting** protege toda API pública
- **Idempotência** torna retries seguros

> Na próxima vez que projetar um sistema, você não parte de princípios abstratos. Você pensa: *"isso é parecido com como o Uber casa motoristas"* ou *"precisamos de idempotência estilo Stripe aqui."* Sistemas reais dão modelos mentais que a teoria sozinha não consegue.

---

## Fontes

- *"Stop Reading Theory. These 18 Real Systems Explain 90% of Software Engineering."*

---

## Ver também

- [[13 - Exemplo Prático - URL Shortener]]
- [[05 - Replicação e Sharding]]
- [[06 - Cache]]
- [[12 - Framework de Design]]
- [[15 - Arquitetura Orientada a Eventos (EDA)]]
