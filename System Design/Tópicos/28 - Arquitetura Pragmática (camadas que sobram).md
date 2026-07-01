# Arquitetura Pragmática — a camada que sobra

Times .NET raramente sofrem por ter **pouca** estrutura. Sofrem por **manter estrutura que não ganha mais seu lugar**. O exemplo mais comum: a **camada extra no meio** da aplicação — defendida como "clean design", "escalabilidade" ou "future-proofing", mas que na prática só **encaminha chamadas**.

> Não é debate sobre layering ser bom ou ruim. Boas fronteiras importam. A pergunta real: **essa camada tem um trabalho?** Se contém decisões de negócio, coordena workflows, protege de dependências instáveis ou torna a mudança mais segura → é útil. Se só espelha interfaces e existe para "parecer enterprise" → é **custo disfarçado de disciplina**.

Contraponto pragmático a [[10 - Microsserviços vs Monolito]] e ao "adicione fronteiras" de [[27 - Escalando .NET para 1M de Usuários]].

---

## A camada que parece limpa no diagrama mas não faz nada

Aparece com nomes: `manager`, `provider`, `facade`, `helper service`, `business service`. Um controller chama um service, que chama um manager, que chama um repository — e o manager no meio só faz:

```csharp
public class OrdersManager : IOrdersManager
{
    private readonly IOrderRepository _orderRepository;
    public OrdersManager(IOrderRepository orderRepository) => _orderRepository = orderRepository;

    public Task<Order?> GetByIdAsync(Guid id) => _orderRepository.GetByIdAsync(id); // só um túnel
}
```

Isso não é uma camada de negócio — é um **túnel**. O sênior remove e deixa o service depender direto do repository.

> **O problema não é abstração — é abstração sem comportamento.** Se uma camada não transforma dados, coordena um workflow, aplica uma regra ou isola uma dependência instável, provavelmente não ajuda. Regra: **nomes não justificam camadas, comportamento sim.**

---

## Por que juniors defendem: padrões parecem maturidade

Juniors não defendem complexidade por prazer — defendem porque a camada **parece evidência de maturidade** (aprenderam de diagramas e sample projects onde múltiplas camadas parecem "organizado"). Aparência ≠ utilidade. Dá também uma **sensação de controle** (toda dependência tem interface) — mas controle não é o mesmo que simplicidade.

O sênior para de perguntar *"isso parece arquiteturalmente completo?"* e passa a perguntar *"isso torna a próxima mudança mais fácil?"*.

---

## O custo escondido das pass-through layers

Nenhum arquivo isolado parece perigoso; o custo é **fricção cumulativa**:

1. **Navegação:** rastrear um bug exige abrir controller → service → manager → repository → wrappers. Cada passo consome atenção.
2. **Amplificação de mudança:** uma feature pequena obriga a editar múltiplas interfaces, implementações, registros de DI e testes. Um método novo declarado em 4 lugares antes de qualquer lógica.
3. **Flexibilidade falsa:** aquelas interfaces têm **uma única implementação** por anos. Paga-se o custo de complexidade todo dia por uma flexibilidade que nunca chega.

---

## O que o sênior mantém: fronteiras reais, não decorativas

Uma **fronteira real** existe quando uma parte tem **motivo diferente para mudar**: orquestração de aplicação muda por regra de negócio; persistência muda por razão de banco; integrações externas mudam porque vendors/APIs mudam. Se a fronteira protege uma dessas costuras, ela **ganha seu lugar**.

Camadas que valem a pena:
- **Application service** que coordena um caso de uso (carrega dados, aplica fluxo, chama várias dependências, publica evento, retorna DTO) → é **comportamento**.
- **Interface sobre dependência instável/volátil:** `IEmailSender`, gateway de pagamento, cache client, message broker — vendors mudam.
- **Componente com regra de negócio:** `IPricingService` que aplica desconto premium → tem política.

```csharp
public class RefundService  // coordena sistema externo + persistência → tem razão de existir
{
    private readonly IPaymentGateway _gateway;
    private readonly IRefundRepository _refunds;
    public async Task ProcessAsync(Guid paymentId, decimal amount)
    {
        await _gateway.RefundAsync(paymentId, amount);
        await _refunds.AddAsync(new Refund(paymentId, amount, DateTime.UtcNow));
    }
}
```

Isso ecoa o **adapter pattern** dos gateways de pagamento em [[25 - Exemplo Prático - Payment Gateway]] e [[26 - Exemplo Prático - Debit Card Processing]]: abstrair o provider externo **ganha** seu lugar; abstrair código interno estável, não.

---

## Testes: a camada extra atrapalha mais que ajuda

O argumento "precisamos da camada para testar" costuma falhar. Uma pass-through layer **não cria isolamento** — cria mais pontos de mock. Você acaba testando **estrutura, não comportamento**:

```csharp
[Fact] // o que isso prova? só que um método chamou outro
public async Task GetAsync_Should_Call_Repository() {
    repository.Setup(x => x.GetAsync(id)).ReturnsAsync(new Invoice(id, 120));
    var result = await new InvoiceManager(repository.Object).GetAsync(id);
    repository.Verify(x => x.GetAsync(id), Times.Once);
}
```

Testes fortes verificam **decisões** (regra de negócio, workflow, caminho de falha). Menos testes fortes > muitos testes fracos — que ainda quebram a cada refactor sem guardar lógica real.

---

## A armadilha do DI: interfaces demais, valor de menos

ASP.NET Core torna DI natural — e vira armadilha quando **toda classe ganha uma interface**. Uma classe com uma implementação, comportamento estável e sem dependência externa é **só uma classe** (não fica mais manutenível por começar com "I").

Mantenha interface em **3 casos**: (1) infra que pode variar (email, cache, messaging, APIs externas); (2) contrato público entre módulos/pacotes; (3) teste que realmente se beneficia de substituir comportamento. Fora disso, injete a **classe concreta**.

```csharp
builder.Services.AddScoped<OrderService>();                       // concreto = comportamento de aplicação
builder.Services.AddScoped<IOrderRepository, OrderRepository>();   // abstrato = fronteira de persistência
```

---

## O refactor que quase sempre melhora: colapsar o meio

Quando toda feature exige tocar seis pastas e quatro interfaces, é hora de **colapsar o meio** — remover as classes que não têm decisões. O resultado típico: **controller → application service → repository** (+ entidades de domínio fazendo trabalho de domínio). Colapse **só o meio vazio**, não as fronteiras significativas.

Fluxo enxuto e honesto:

```csharp
[HttpPost("{id}/capture")]
public async Task<IActionResult> Capture(Guid id) { await _paymentService.CaptureAsync(id); return NoContent(); }

public class PaymentService {                 // concreto, é onde o caso de uso vive
    private readonly IPaymentGateway _gateway;      // fronteira: dependência volátil
    private readonly IPaymentRepository _repository; // fronteira: persistência
    public async Task CaptureAsync(Guid id) {
        var payment = await _repository.GetAsync(id) ?? throw new InvalidOperationException("not found");
        await _gateway.CaptureAsync(payment.ExternalId);
        payment.MarkCaptured();
        await _repository.SaveChangesAsync();
    }
}
```

---

## O que ensinar em vez de "mais camadas é melhor"

- **Separação de concerns é sobre razões para mudar**, não sobre empilhar abstrações. Cada camada nova precisa responder: *que concern ela possui que nenhuma outra deveria?*
- **Arquitetura deve tornar a mudança comum mais fácil.** "Se adicionarmos um campo/regra/workflow mês que vem, essa estrutura ajuda ou atrapalha?"
- **Nomes significativos seguem comportamento significativo.** Inspecione o corpo da classe, não o título.
- **Código pode começar simples e crescer depois.** Comece direto; evolua com cuidado. Overdesign por medo é pior que simplicidade que evolui.

> A marca real de senioridade não é o que você **adiciona** — é saber o que **remover**. Manter a camada errada não é catastrófico num sprint; ao longo de um ano vira o caráter do projeto: onboarding lento, debug difícil, testes rasos. Arquitetura honesta costuma ser **mais leve** do que se espera.

---

## Fontes

- *"The Architecture Layer Senior .NET Developers Remove — But Juniors Keep Defending"*

---

## Ver também

- [[10 - Microsserviços vs Monolito]]
- [[27 - Escalando .NET para 1M de Usuários]]
- [[25 - Exemplo Prático - Payment Gateway]]
- [[17 - Padrões de Resiliência]]
- [[12 - Framework de Design]]
