# Observabilidade

> *"Um sistema que você não consegue observar é um sistema que você não consegue operar."*

**Observabilidade** é a capacidade de entender o estado interno do seu sistema a partir de suas saídas externas. Ela engloba três pilares:

---

## Os Três Pilares

### 1. Metrics (Métricas)
**Medições quantitativas ao longo do tempo.**

- Taxa de requests (RPS)
- Taxa de erros
- Latência p99 (o 99º percentil — o que 1% dos usuários mais lentos experimenta)
- Uso de CPU, memória, disco

Métricas são boas para saber *o que* está acontecendo — alertas, dashboards, tendências.

**Ferramentas:** Prometheus (coleta), Grafana (visualização/dashboarding)

### 2. Logs
**Registros estruturados de eventos discretos que ocorreram no sistema.**

- "Usuário 1234 fez login com sucesso às 14:32:01"
- "Query falhou: timeout após 30s"
- "Order 9876 processada: R$150,00"

Logs são bons para saber *por que* algo aconteceu — debugging, auditoria, investigação de incidentes.

**Ferramentas:** ELK Stack (Elasticsearch + Logstash + Kibana), Grafana Loki

### 3. Traces (Rastreamento Distribuído)
**Registros da jornada de um único request através de múltiplos serviços.**

Em arquiteturas de microsserviços, um único request do usuário pode passar por 5+ serviços. Traces mostram **quanto tempo cada serviço demorou** e **onde a latência foi introduzida**.

Traces são indispensáveis para diagnosticar latência em arquiteturas de microsserviços.

**Ferramentas:** OpenTelemetry (padrão de instrumentação), Jaeger, Zipkin, Honeycomb (backends de visualização)

---

## Os Golden Signals (Sinais de Ouro)

O livro de SRE do Google define **quatro golden signals** para monitorar em qualquer serviço. Se você só pode instrumentar quatro coisas, instrumente essas:

| Signal | O que mede | Exemplo de alerta |
|---|---|---|
| **Latency** | Tempo para servir um request | p99 > 500ms |
| **Traffic** | Quantidade de demanda no sistema | RPS caiu 80% (algo está errado) |
| **Errors** | Taxa de requests que falham | Error rate > 1% |
| **Saturation** | Quão "cheio" o serviço está | CPU > 80%, fila crescendo |

---

## SLI, SLO, SLA

### SLI (Service Level Indicator)
Uma métrica específica que você mede. Ex: "percentagem de requests que retornam em menos de 200ms".

### SLO (Service Level Objective)
O objetivo interno. Ex: "99,9% dos requests devem retornar em menos de 200ms".

### SLA (Service Level Agreement)
O contrato com o cliente. Ex: "Garantimos 99,5% de uptime, ou você recebe créditos". O SLA é geralmente mais leniente que o SLO (você precisa de margem).

---

## Error Budget

Se seu SLO é 99,9% de uptime, você tem um **error budget** de 0,1% — o quanto você pode "gastar" em falhas por mês (~43 minutos/mês).

O error budget serve como conversa entre produto e engenharia: se o budget está alto, você pode deployar mais agressivamente. Se está esgotado, você para de features e foca em confiabilidade.

---

## Ferramentas por pilar

| Pilar | Open Source | Cloud |
|---|---|---|
| Metrics | Prometheus + Grafana | Datadog, CloudWatch |
| Logs | ELK Stack, Grafana Loki | Splunk, Datadog Logs |
| Traces | Jaeger, Zipkin | Datadog APM, Honeycomb, AWS X-Ray |

**OpenTelemetry** é o padrão aberto de instrumentação — você instrumenta o código uma vez e pode trocar o backend livremente.

---

## Ver também

- [[10 - Microsserviços vs Monolito]]
- [[12 - Framework de Design]]
