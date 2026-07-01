# Exemplo Prático: URL Shortener

O URL shortener parece simples — você dá uma URL longa, recebe um código curto; quando alguém visita o código curto, é redirecionado para a URL longa. Mas observe quantos problemas reais de sistemas distribuídos surgem.

---

## 1. Clarificando Requisitos

**Requisitos funcionais:**
- Criar uma URL curta a partir de uma URL longa
- Redirecionar de URL curta para URL longa

**Requisitos não-funcionais (as perguntas certas):**
- Quantas URLs serão criadas? → 1 milhão/dia
- Por quanto tempo armazenamos? → Indefinidamente
- Quantos redirects? → Ratio de 100:1 → 100 milhões de redirects/dia

---

## 2. Estimativa de Capacidade

```
Redirects por dia:  100.000.000
Redirects por segundo (média):  ~1.150 req/s
Pico (10x média):  ~11.500 req/s

URLs criadas por dia:  1.000.000
Tamanho de cada mapping:  ~300 bytes (código + URL longa)
Em 10 anos:  3,65 bilhões de URLs × 300 bytes ≈ ~1TB de dados
```

**Conclusão:** Storage não é o problema. Bancos de dados modernos lidam com 1TB facilmente. O problema é **reads**.

---

## 3. As Observações (onde o design acontece)

### Observação 1: Reads dominam → Use Cache

Ratio de 100:1 reads para writes. O primeiro padrão a adicionar: **cache**.

As URLs mais populares ficam em memória. A taxa de cache hit para URLs virais será muito alta, reduzindo dramaticamente a carga no banco.

→ Ver [[06 - Cache]]

### Observação 2: Redirects precisam ser rápidos

Usuários estão no meio de fazer algo. Um redirect lento é uma experiência ruim. Com cache, a maioria dos redirects populares será servida em milissegundos.

### Observação 3: Geração de código curto precisa ser única

Se dois writes acontecem ao mesmo tempo e ambos geram o mesmo código, um deles vai falhar. Isso é um **problema de concorrência**.

**O que é um concurrency problem?** Quando duas ou mais operações acontecem simultaneamente e interferem uma com a outra de forma a produzir um resultado incorreto.

**O que é uma race condition?** Duas threads leem um counter (valor: 5), ambas somam 1, ambas escrevem de volta (valor: 6). Mas a resposta correta é 7.

**Soluções para geração de código único:**
1. Gerar código aleatório e verificar se já existe no banco antes de escrever. Se existe, gerar outro.
2. Para sistemas muito grandes: um serviço dedicado de geração de IDs que distribui IDs com garantia de unicidade.

→ Ver [[08 - CAP Theorem e Sistemas Distribuídos]] (seção de idempotência)

### Observação 4: E se o banco cai?

Todos os redirects falham. Ruim para um serviço que deve "simplesmente funcionar".

**Mínimo necessário:** uma read replica para lidar com redirects mesmo se o primário estiver fora do ar.

→ Ver [[05 - Replicação e Sharding]]

### Observação 5: Thundering Herd — o link viral

Um tweet com uma URL curta é retweetado por alguém com 10 milhões de seguidores. Você pode receber 500.000 redirects em 5 minutos.

**Seu cache deve lidar com a maioria** (a URL estará em cache após os primeiros hits). Mas e se a URL não estiver em cache ainda? A primeira onda de requests todos erram o cache e todos batem no banco simultaneamente.

**Isso é o Thundering Herd Problem:** quando uma entrada de cache expira ou está vazia, muitos requests chegam ao mesmo tempo para o mesmo dado, stampede para o banco e potencialmente o sobrecarregam.

**Soluções:**
- **Cache locking:** somente um request popula o cache; os outros esperam
- **Jitter no TTL:** randomizar levemente os TTLs para que não tudo expire ao mesmo instante

→ Ver [[06 - Cache]] (seção Thundering Herd)

---

## 4. Arquitetura Final

```
                    ┌─────────┐
                    │   CDN   │  ← assets estáticos
                    └────┬────┘
                         │
User Request ──→  ┌──────┴──────┐
                  │ Load Balancer│
                  └──────┬──────┘
                         │
              ┌──────────┼──────────┐
              ↓          ↓          ↓
         ┌─────────┐ ┌─────────┐ ┌─────────┐
         │ App     │ │ App     │ │ App     │  ← Stateless
         │ Server  │ │ Server  │ │ Server  │
         └────┬────┘ └────┬────┘ └────┬────┘
              │            │           │
              └─────────┬──┘───────────┘
                         │
                  ┌──────┴──────┐
                  │  Redis Cache │  ← URL mappings quentes
                  └──────┬──────┘
                         │ (cache miss)
                  ┌──────┴──────┐
                  │  PostgreSQL  │
                  │  (Primary)   │
                  └──────┬──────┘
                         │ replication
                  ┌──────┴──────┐
                  │  PostgreSQL  │
                  │  (Replica)   │  ← handles reads se primary cai
                  └─────────────┘
```

---

## A lição

O URL shortener "simples" tocou em: caching, consistência, concorrência, spike handling, e disponibilidade.

**Todo sistema que você desenhar, não importa quão simples pareça, vai ter versões desses problemas.** O que muda é a escala e o peso relativo de cada trade-off.

---

## Ver também

- [[06 - Cache]]
- [[05 - Replicação e Sharding]]
- [[03 - Load Balancing]]
- [[12 - Framework de Design]]
