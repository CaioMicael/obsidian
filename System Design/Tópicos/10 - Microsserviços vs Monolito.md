# Microsserviços vs Monolito

## Monolito

Por grande parte dos anos 2000, aplicações eram construídas como **monolitos**: uma única unidade deployável contendo toda a funcionalidade da aplicação.

### Vantagens do Monolito
- **Simples de desenvolver** — tudo em um lugar, fácil de raciocinar
- **Simples de testar** — sem network calls entre componentes
- **Simples de deployar** — um único artefato
- **Fácil para times pequenos** — sem overhead de coordenação
- **Ótimo quando o codebase é jovem** — iteração rápida

### Limitações do Monolito
- Um único bug pode derrubar **toda a aplicação**
- Times pisam no código uns dos outros — difícil escalar a organização
- Você não consegue escalar uma parte do sistema independentemente do resto
- Deploy de uma pequena mudança requer deploy de tudo

---

## Microsserviços

A arquitetura de microsserviços aborda esses problemas **decompondo a aplicação em serviços pequenos e independentemente deployáveis**, cada um possuindo um único domínio de negócio.

### Exemplo: E-commerce com Microsserviços

```
Usuário Auth  |  Catálogo   |  Inventário  |  Pedidos
   Service    |   Service   |   Service    |  Service
      ↓               ↓           ↓              ↓
  Seu BD      |   Seu BD   |   Seu BD     |  Seu BD

Pagamentos  |  Notificações  |  Recomendações
  Service   |    Service     |    Service
     ↓              ↓               ↓
  Seu BD   |    Seu BD      |    Seu BD
```

Cada serviço tem **seu próprio banco de dados, codebase e pipeline de deploy**.

### Vantagens dos Microsserviços
- **Scale independente:** você pode escalar só o serviço de pagamentos sem escalar o de catálogo
- **Deploy independente:** times deployam sem coordenação com outros times
- **Falha independente:** se o serviço de recomendações cai, o checkout ainda funciona

> *"A microservices architecture gives you the ability to scale independently, deploy independently, and fail independently. That last one is often underappreciated."*

### Custos dos Microsserviços

**Microsserviços não são gratuitos.** Eles introduzem complexidade de sistemas distribuídos:

- **Network calls entre serviços** podem falhar — você precisa lidar com falhas de rede que nunca existiam no monolito
- **Consistência de dados** entre serviços requer coordenação cuidadosa (geralmente via eventos e eventual consistency)
- **Overhead operacional** multiplica — logs, traces, monitoring para dezenas de serviços
- **Debugging é mais difícil** — um request pode passar por 5 serviços antes de falhar
- **Latência adicional** — cada service-to-service call adiciona latência de rede

---

## Qual escolher?

### A sabedoria geral

> Comece com um monolito bem estruturado. Extraia serviços quando um gargalo específico de time ou de escala exigir.

Decompor um monolito em microsserviços é mais fácil do que você pensa se ele foi bem construído desde o início (com boundaries claros entre domínios). Construir microsserviços prematuramente adiciona toda a complexidade distribuída sem os benefícios — porque você ainda tem uma equipe pequena e escala pequena.

### Sinais de que é hora de extrair um serviço

- Um domínio específico tem um padrão de escala muito diferente do resto
- Um time específico se tornou o gargalo no deploy por depender de outros
- Um componente precisa de uma stack tecnológica diferente (ex: ML service em Python numa app Go)
- Compliance ou segurança exige isolamento (ex: serviço de pagamentos com PCI DSS)

---

## O Monolito Modular (a opção subestimada)

A alternativa frequentemente ignorada: um **monolito modular**. Você mantém um único deployável, mas organiza o código em módulos com interfaces bem definidas — tratando componentes internos *como se fossem serviços*, **sem** introduzir latência de rede, falhas distribuídas ou sprawl operacional.

> *"Poorly designed monoliths don't scale. A modular monolith treats internal components as if they were services — without introducing network latency, distributed failures, or operational sprawl."*

Cada módulo expõe **uma única interface pública**; todo o resto é privado. As regras são inegociáveis:

- **Sem cross-module imports** — módulos não importam internals uns dos outros
- **Sem tabelas de banco compartilhadas** — cada módulo dono dos seus dados
- **Boundaries revisados como se fossem network calls**

Isso é imposto via linting, code reviews e separação de schema. Se um dia precisar separar em serviços, a extração é muito mais limpa — os boundaries já existem.

```ts
// orders/OrdersModule.ts — módulo expõe só uma interface pública
export class OrdersModule {
  public static async createOrder(req: CreateOrderRequest): Promise<Order> {
    OrderValidator.validate(req);
    await InventoryModule.reserve(req.items);
    const payment = await PaymentsModule.process({ amount: req.total, customerId: req.customerId });
    const order = await OrderRepository.create({ ...req, paymentId: payment.id, status: 'confirmed' });
    await EventBus.publish('order.created', order);
    return order;
  }
}
```

---

## Conto de advertência: a migração que quase quebrou tudo

Um time pressionou por microsserviços convencido de que o monolito colapsaria com o crescimento. Fizeram a coisa toda: 18 serviços, bancos separados, service mesh, distributed tracing. O resultado, medido 6 meses depois:

| Métrica | Antes (monolito) | Depois (18 microsserviços) |
|---|---|---|
| Tempo de deploy | 3–4 min | 43–45 min |
| p95 latency | ~180ms | ~850ms |
| Custo AWS/mês | ~$340 | ~$2.400 |
| Velocity de features | baseline | caiu >60% |
| Frequência de deploy | baseline | caiu 70% |
| Tempo de resposta a incidentes | baseline | triplicou |

Seis devs mantendo dezoito serviços — a matemática era absurda. Eles **mergearam tudo de volta** num monolito modular e a velocity, os deploys e a moral se recuperaram em semanas.

> Microsserviços não estavam *errados* — eram simplesmente **desnecessários para aquela realidade**. As empresas que admiramos (Instagram, Shopify, Basecamp) escalaram por anos como monolitos. Elas não começaram complexas; elas **conquistaram** a complexidade. *Start simple, evolve only when reality forces your hand.*

**O dado que ninguém gosta de ouvir:** revisando 50 postmortems de outages, problemas de banco causaram 23 incidentes e a complexidade de microsserviços causou 19 — enquanto a *escolha de padrão arquitetural em si* causou apenas 4. A maioria das falhas de escala são **falhas de dados vestindo fantasia de arquitetura**.

---

## Os três padrões que realmente escalam

Em vez de partir para microsserviços, a evolução pragmática segue três padrões, adicionados só quando há dor real e medida:

1. **Monolito Modular** — onde quase todo sistema deveria começar (acima)
2. **Event-Driven** — para separar o sucesso central dos efeitos colaterais (ver [[15 - Arquitetura Orientada a Eventos (EDA)]])
3. **CQRS** — quando as *leituras* viram o gargalo (ver [[16 - Event Sourcing e CQRS]])

> *"Start with a modular monolith. Add events for async side effects. Introduce CQRS only when reads hurt. Everything else is optional until reality demands it."*

---

## Framework de decisão

| Fator | Escolha Monolito | Escolha Microsserviços |
|---|---|---|
| **Tamanho do time** | < 15 engenheiros | 15+ com domínios bem definidos |
| **Necessidade de escala** | Uniforme entre features | Features escalam de forma diferente |
| **Frequência de deploy** | Semanal/mensal | Várias vezes ao dia por time |
| **Isolamento de falha** | Baixo | Alto |
| **Maturidade operacional** | Baixa/média | Alta (DevOps, observabilidade) |
| **Estágio do produto** | MVP / produto inicial | Produto estabelecido, domínios conhecidos |

Antes de adicionar complexidade, pergunte:

1. Que problema concreto estou resolvendo **hoje**?
2. Isso é na verdade um problema de **dados**?
3. Quanto isso custa em **atenção dos desenvolvedores**?
4. Conseguimos **desfazer** essa decisão?
5. Medimos a **dor real**?

Se as respostas forem vagas, **pare**.

> *"Microservices let you move fast… until you have to debug a request that touched 12 services."* Boa arquitetura parece **entediante**: onboarding rápido, deploys rotineiros, debugging humano, features semanais. Seja entediante. Entregue sem parar. Evolua só sob pressão.

---

## Ver também

- [[07 - Filas de Mensagens]]
- [[08 - CAP Theorem e Sistemas Distribuídos]]
- [[11 - Observabilidade]]
- [[12 - Framework de Design]]
- [[15 - Arquitetura Orientada a Eventos (EDA)]]
- [[16 - Event Sourcing e CQRS]]
- [[17 - Padrões de Resiliência]]
- [[28 - Arquitetura Pragmática (camadas que sobram)]]
- [[27 - Escalando .NET para 1M de Usuários]]
