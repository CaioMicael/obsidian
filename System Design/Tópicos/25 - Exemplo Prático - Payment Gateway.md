# Exemplo Prático — Payment Gateway (agregação multi-provider)

Como projetar um **gateway de pagamento** que agrega múltiplos provedores? O merchant aceita Cartões, UPI, Wallets e Net Banking; o sistema precisa **rotear** cada transação para o melhor provider, lidar com falhas, onboardar merchants, calcular taxas e reconciliar. Segue o template de [[13 - Exemplo Prático - URL Shortener]]: requisitos → escala → onde o design acontece → arquitetura → a lição.

**Conceitos:** smart routing, multi-provider aggregation, adapter pattern, circuit breaker, failover, fee calculation, reconciliação, settlement.

---

## Requisitos

**Funcionais:**
- Métodos: Cartões, UPI, Wallets, Net Banking.
- Operações: iniciar pagamento, status, refund (total/parcial).
- Merchant: onboarding + KYC, API keys, webhooks, dashboard.
- Roteamento: smart routing, failover multi-provider, regras por merchant.
- Taxas & settlement: cálculo dinâmico, comissões, settlement T+1/T+2, reconciliação.
- Segurança: **PCI-DSS**, API auth, verificação de assinatura de webhook.

**Não-funcionais:**
- **Escala:** 1 bilhão tx/mês (~380 TPS média, **20.000+ TPS** em pico); 100K merchants; 50+ providers.
- **Latência:** decisão de roteamento < 50ms (p95); iniciar pagamento < 500ms.
- **Disponibilidade:** 99,99%; zero perda de dados; failover automático.
- **Sucesso:** > 99% de taxa de sucesso; failover < 100ms; reconciliação 100% precisa.

---

## Estimativa & armazenamento

- 1B tx/mês × 2KB = **2TB/mês** → 7 anos = **168TB** (retenção regulatória).
- Distribuição: Cartões 40%, UPI 35%, Wallets 20%, Net Banking 5%.
- Banda de pico: 20.000 TPS × 5KB ≈ **1 Gbps**.

---

## Onde o design acontece

### 1. Smart Routing — o coração do gateway

Roteamento é o diferencial. Um **scoring multi-fator** escolhe o provider por transação:

```
ProviderScore = ( CostWeight   × normalizeCost(cost)        // menor custo = maior score (inverso)
                + LatencyWeight × normalizeLatency(latency)  // menor latência = maior (inverso)
                + SuccessWeight × normalizeSuccessRate(sr)   // maior sucesso = maior (direto)
                + HealthWeight  × normalizeHealth(health)    // 1.0 saudável, 0.0 down
                + LoadWeight    × normalizeLoad(load) )       // menor carga = maior (inverso)
                × MerchantPreferenceMultiplier                // 1.2 se preferido, 1.0 caso contrário
```

Pesos exemplo (configuráveis por merchant): **Custo 30%, Latência 20%, Sucesso 35%, Health 10%, Load 5%**. Normalização: custo/latência/load usam min-max (menor = maior score); sucesso e health mapeiam direto 0–1.

**Provider health** = score ponderado (response time 30%, success rate 50%, 1−error rate 20%); circuit breaker OPEN força score 0; HEALTHY se score > 0,7. Cacheia decisões de roteamento (5 min TTL) para caber no orçamento de 50ms.

### 2. Failover & Circuit Breaker

Providers caem. **Circuit breaker** por provider ([[17 - Padrões de Resiliência]]):
- **Closed** → normal. **Open** após N falhas (ex.: 5) → fail-fast para o backup. **Half-Open** após timeout (ex.: 60s) → probes; sucesso fecha, falha reabre.
- Failover automático para o provider de backup em < 100ms.

### 3. Adapter Framework — abstrair 50+ providers

Cada provider tem API diferente (REST, SOAP...). Um **Provider Adapter** com interface comum (`processPayment`, `checkStatus`, `refund`, `getHealth`) esconde as diferenças. Connection pooling (10–50 conexões) por provider. É o mesmo espírito do bank adapter em [[26 - Exemplo Prático - Debit Card Processing]] e a fronteira de abstração "que ganha seu lugar" de [[28 - Arquitetura Pragmática (camadas que sobram)]] (gateway externo = dependência volátil, merece interface).

### 4. Fee Calculation — dinâmico

Quatro modelos: **Percentage** (amount × %), **Fixed** (valor fixo), **Tiered** (por faixas de valor), **Hybrid** (fixo + %). Cacheia configs de taxa; cálculo em tempo real por transação.

### 5. Idempotência — não cobrar duas vezes

Retries de rede e re-tentativas do merchant causam requests duplicados.
- Idempotency key = `merchant_id + order_id + timestamp`, guardada no **Redis** com TTL de 24h.
- Se o `transaction_id` já existe → retorna o status existente sem reprocessar.

Aprofundado em [[24 - Idempotência e Deduplicação]].

### 6. Reconciliação & Settlement

- **Reconciliação** (batch diária): casa transações do gateway com as do provider por `provider_transaction_id` (valor exato, timestamp ± 5 min); classifica matched/unmatched; computa discrepância. Real-time para transações críticas.
- **Settlement:** soma tx SUCCESS por merchant, `net = total − fees`, transferência bancária. Ciclos **T+0** (premium), **T+1** (padrão), **T+2** (alto risco).

---

## Arquitetura final

```
Merchant ──> API Gateway ──> Payment Service ──> Routing Service ──> Provider Adapter ──> Provider(s)
                                   │                    │  (circuit breaker + pool)
                                   ├─ Fee Service       └─ Provider health/metrics (cache 1 min)
                                   ├─ Merchant Service (KYC, API keys)
                                   ├─ Reconciliation Service (batch/real-time)
                                   └─ Settlement Service (T+1/T+2)
   Redis (idempotência, routing cache, metrics)   |   PostgreSQL (sharded por merchant_id, partição por data)
```

- **Sharding** de `transactions` por `merchant_id` (hash); **partição** por data (mensal); read replicas.
- Cache multi-camada: L1 in-memory (metrics 1 min, routing 5 min, config 10 min) → L2 Redis → L3 banco.
- Todos os serviços **stateless** → escala horizontal + auto-scaling por TPS/latência.

---

## A lição

O gateway é essencialmente um **problema de roteamento sob incerteza**: escolher, em < 50ms e com dados de saúde defasados por segundos, o provider que melhor equilibra custo, latência e sucesso — e falhar graciosamente quando ele cai. A inteligência vive no **scoring configurável + circuit breaker + adapter pattern**; a correção financeira vive na **idempotência + reconciliação**. O resto (sharding, cache, stateless) é a caixa de ferramentas padrão de escala. Trade-off central: complexidade do roteamento vs otimização de custo/sucesso — mitigada por cache.

> Melhorias futuras citadas: **roteamento por ML** com dados históricos, scaling preditivo, multi-região, reconciliação real-time para tudo.

---

## Fontes

- *"Designing a Payment Gateway System: Multi-Provider Aggregation, Smart Routing & Merchant Onboarding"*

---

## Ver também

- [[26 - Exemplo Prático - Debit Card Processing]]
- [[17 - Padrões de Resiliência]]
- [[24 - Idempotência e Deduplicação]]
- [[13 - Exemplo Prático - URL Shortener]]
- [[11 - Observabilidade]]
- [[05 - Replicação e Sharding]]
