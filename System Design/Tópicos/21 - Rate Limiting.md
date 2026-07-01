# Rate Limiting

Seu pager toca às 2h da manhã: 1 milhão de chamadas de API por segundo. Um bad actor está tentando fazer DDoS. As invocações estouram a carga do banco e das dependências, e a aplicação crasha. A lição na manhã seguinte: **não implementar rate limiting** foi o erro.

**Rate limiting** protege os recursos do sistema e garante uso justo. É um bloco fundamental de um sistema confiável e seguro. Parece simples na superfície, mas o desafio real é **escolher o algoritmo certo** e fazer os trade-offs corretos.

> Não existe algoritmo universal. Analise o padrão de tráfego e aplique o algoritmo que combina com ele.

---

## Sistema-exemplo: banco digital

Um sistema bancário microsserviços que suporta logins, transações (ATM, NetBanking, POS) e atividades (mini extrato, histórico). Cada funcionalidade tem um padrão de tráfego diferente — e por isso um algoritmo diferente.

---

## Token Bucket — absorver picos

**Desafio:** APIs de transação variam ao longo do dia — < 10 tx/min à noite, ~100 tx/s de dia, picos de ~1000 tx/s em datas de promoção. O sistema deve **absorver o pico** mas se proteger de tráfego anormal.

**Algoritmo:** um balde recebe tokens a uma taxa uniforme. Cada acesso ao recurso consome um token. Sem tokens → acesso bloqueado. Se o pico é 1000 tx/s, define-se 1000 tokens e reposição de 1000 tokens/s.

| Prós | Contras |
|---|---|
| Simples de implementar | Escolher o limite de tokens não é óbvio |
| Absorve rajadas (bursts) | Um pico de 10x na API vira 10x nos logs/dependências |
| Bloqueia abuso |  |

Bibliotecas: **Bucket4j** (Java). Ideal para casos com **surtos repentinos** de tráfego.

---

## Leaky Bucket — vazão constante

**Desafio:** muitos sistemas não aguentam picos repentinos. Um Postgres/MySQL suporta ~10K leituras/escritas por segundo; um pico de 100K reads/s degrada tudo. Esses sistemas precisam de **inflow constante**.

**Algoritmo:** um balde com furo no fundo. A **vazão de saída é constante** independentemente da entrada. Se a entrada é alta, o balde enche e transborda (requests rejeitados). Na prática = uma **fila de tamanho fixo** + consumers que puxam a uma taxa uniforme + rate limiter que só enfileira se a fila estiver abaixo do threshold.

Aplicação típica: proteger o **log storage** (ElasticSearch) de um pico de 10x no volume de logs. Boa prática: **priorizar** ERROR/WARN sobre INFO/DEBUG ao descartar, minimizando perda de logs críticos.

> Token Bucket **permite** rajadas; Leaky Bucket **suaviza** para uma vazão fixa. É o mesmo espírito do Leaky Bucket como fila suavizadora de carga em [[07 - Filas de Mensagens]].

---

## Fixed Window — limites por janela

**Desafio:** casos com limite por janela de tempo — máximo 20 logins/dia, sem taxa se ATM < 10 tx/mês, trocar endereço no máximo 1x/mês.

**Algoritmo:** divide o tempo em janelas de duração igual e conta os acessos na janela atual. Estourou o limite → rate limited até a próxima janela.

- **Prós:** consome pouca memória (só o contador); requests novos não são famintos pelos antigos.
- **Contra:** falha nas **bordas da janela**. Ex.: limite de 10 tx/dia — o usuário faz 10 tx entre 23:30–23:59 e mais 10 entre 00:01–00:30 → **20 tx em 2 minutos**.

Bibliotecas: Upstash RateLimit, Uppnrise Distributed RateLimiter.

---

## Sliding Window Log — 100% de precisão

**Desafio:** limitar saques numa janela móvel de 24h — o usuário não consegue burlar como no Fixed Window.

**Algoritmo:** guarda o **timestamp de cada request**. A cada novo request, desliza a janela removendo os timestamps fora do intervalo. Se a contagem na janela excede o threshold, rejeita.

- **Prós:** preciso, reduz fraude.
- **Contra:** consome **memória** proporcional ao número de requests. Ex.: 10 tx/usuário × 32 bytes/timestamp × 10M usuários/dia = **3,2 GB**. Risco de OOM em escala.

---

## Sliding Window Counter — equilíbrio

**Desafio:** o Sliding Window Log não escala em memória; precisamos de precisão *e* memória controlada.

**Algoritmo:** usa **duas janelas fixas** (atual + anterior) e faz uma **soma ponderada**:

```
Effective count = ContagemJanelaAnterior × (1 − tempo_decorrido_na_janela_atual / TamanhoJanela)
                  + ContagemJanelaAtual
```

- Memória: 2 contadores (64 bytes/usuário) → 10M usuários = **640 MB** (**5x** melhor que o Log).
- Menos preciso que o Log, mais justo que o Fixed Window.

---

## Qual algoritmo usar

| Padrão de tráfego | Algoritmo |
|---|---|
| Surtos repentinos, absorver rajada | **Token Bucket** |
| Exige vazão constante (proteger DB/logs) | **Leaky Bucket** |
| Limite por janela fixa (logins/dia, tx/mês) | **Fixed Window** |
| Precisão 100% em janela móvel | **Sliding Window Log** |
| Precisão + memória controlada em escala | **Sliding Window Counter** |

---

## Onde colocar o estado

### In-memory
- **Prós:** simples, rápido (sem network call).
- **Contras:** perda de dados no restart; não funciona com múltiplos nós (estado inconsistente).
- Bom para MVP / single-node.

### Cache distribuído (Redis)
- **Prós:** estado compartilhado (fonte única de verdade), sobrevive a crashes.
- **Contras:**
  - **Race condition:** fetch → check → update é multi-step. Resolve-se com **Lua scripts** (atomicidade — ex.: o concurrent rate limiter da Stripe).
  - Overhead de manutenção (patches, upgrades) — mitigável com solução serverless.
- Default para sistemas modernos distribuídos.

> **E se o Redis cair?** Trate a indisponibilidade graciosamente (veja abaixo).

---

## Boas práticas

**1. Headers HTTP padrão** — informe o cliente:
- `X-RateLimit-Limit` — máximo na janela
- `X-RateLimit-Remaining` — quanto resta
- `X-RateLimit-Reset` — quando o quota reseta (epoch UTC)
- Status **429 Too Many Requests**

**2. Algoritmo certo para o tráfego** — não há one-size-fits-all (tabela acima).

**3. Falha graciosa** quando o rate limiter (Redis) cai:
- **Fail open** — libera todo o tráfego (prioriza uptime sobre limite).
- **Fail closed** — bloqueia tudo (prioriza segurança).
- **Fallback in-memory** — mantém disponibilidade sacrificando precisão.

**4. Client-side throttling** — o cliente também limita, reduzindo pressão nas dependências (ex.: rastrear execuções concorrentes de Lambda antes de estourar 800). Combine com **retry com backoff exponencial + jitter** e **circuit breaker** ([[17 - Padrões de Resiliência]]).

---

## Adaptive rate limiting

Empresas maduras não tratam o limite como constante estática, e sim como **controle que evolui** com o tráfego. Em vez de taxa fixa, a taxa **se adapta** — muitas vezes prevista por sistemas de ML. Equilibra precisão, performance e flexibilidade em escala.

> **Lembre:** rate limiting não deixa o sistema mais rápido nem mais forte — ele impede que **um ator mal-comportado** (às vezes seu próprio código com bug) transforme carga normal em downtime. Veja também o resumo em [[29 - 28 Conceitos Essenciais (Referência)]].

---

## Fontes

- *"Rate Limiting System Design: Algorithms, Trade-offs and Best Practices"*
- *"28 Core System Design Concepts, Explained Through the Failures They Prevent"* (conceito 28)

---

## Ver também

- [[07 - Filas de Mensagens]]
- [[17 - Padrões de Resiliência]]
- [[06 - Cache]]
- [[24 - Idempotência e Deduplicação]]
- [[29 - 28 Conceitos Essenciais (Referência)]]
