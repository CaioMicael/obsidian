# Exemplo Prático — Processamento de Cartão de Débito

Como funciona um pagamento de débito? Ao passar o cartão num POS ou usar num ATM, o sistema precisa **verificar o PIN**, **checar o saldo em tempo real** e processar em **sub-segundo** — integrando com os core banking systems de vários bancos. Segue o template de [[13 - Exemplo Prático - URL Shortener]].

**Conceitos:** autorização de débito, verificação de PIN, balance check em tempo real, integração com banco (adapter), limites de transação, reversão, settlement.

> Complementa [[25 - Exemplo Prático - Payment Gateway]]: lá o dinheiro flui via providers; aqui o débito é **direto na conta do banco**, o que muda as regras de consistência (não pode confiar em saldo cacheado).

---

## Requisitos

**Funcionais:**
- Tipos: ATM (saque, consulta, troca de PIN), POS (pagamento merchant, cashback), online (PIN/OTP).
- Cartão: ativação/desativação, verificação/troca de PIN, bloqueio, substituição.
- Autorização em tempo real (PIN + saldo), reversão, consulta de saldo, histórico.
- **Limites:** diário, por-transação, saque diário, mensal.
- Integração com bancos via **ISO 8583**, REST, SOAP.
- Segurança: **PCI-DSS**, PIN **nunca em plaintext**, transmissão cifrada, audit.

**Não-funcionais:**
- **Escala:** 500M tx/mês (~190 TPS média, **10.000+ TPS** pico); 50M cardholders; 100+ bancos.
- **Latência:** autorização < 1s (p95); consulta de saldo < 500ms; PIN < 200ms.
- **Disponibilidade:** 99,99%; zero perda; failover.
- **Segurança:** PCI-DSS Level 1, PIN cifrado AES-256, gestão segura de chaves.

Distribuição: ATM 60%, POS 35%, online 5%. Armazenamento: 500M × 1KB = 500GB/mês → 7 anos ≈ **42TB**.

---

## Onde o design acontece

### 1. Segurança de PIN — inegociável

- **Nunca armazenar PIN em plaintext.** Guardar **hash** (bcrypt/PBKDF2), one-way.
- **Transmissão:** PIN cifrado no terminal (chave do terminal) → gateway re-cifra para o banco (chave do banco) → TLS 1.3 fim-a-fim. O terminal nunca envia plaintext.
- **Verificação:** compara hash do PIN digitado com o hash armazenado.
- **Cache de validação de PIN:** TTL **curto** de 5 min (segurança), invalida na troca de PIN, reduz calls ao banco.

### 2. Balance check em tempo real — a regra crítica

**Nunca use saldo cacheado para autorizar uma transação.** Sempre busque o saldo **do banco** durante a autorização. Isso difere do cache-aside comum de [[06 - Cache]]:

- Padrão **write-through**: após a transação, o banco debita e retorna o novo saldo → o cache é atualizado **imediatamente**.
- O cache (`balance:{account}`) serve **apenas** para a API de **consulta de saldo** (leitura não-crítica), nunca para autorizar.
- Evita saldo stale e garante precisão em cada transação.

### 3. Bank Adapter — abstrair protocolos heterogêneos

Bancos usam protocolos diferentes. Um **Bank Adapter** com interface comum esconde as diferenças:

```
verifyPIN(cardNumber, encryptedPIN) → bool
checkBalance(accountNumber)          → Balance
debitAccount(accountNumber, amount)  → TransactionResult
creditAccount(accountNumber, amount) → TransactionResult
reverseTransaction(transactionId)    → ReversalResult
```

Handlers de protocolo:
- **ISO 8583** — padrão financeiro binário (msg 0100 autorização, 0200 financeira, 0420 reversão).
- **REST** — bancos modernos (JSON/XML).
- **SOAP** — bancos legados (WSDL).

**Circuit breaker** por banco (open após 5 falhas, half-open após 30s) + **connection pooling** (10–50 conexões, keep-alive 60s). Mesmo padrão de adapter do [[25 - Exemplo Prático - Payment Gateway]].

### 4. Limites de transação

Quatro tipos: diário (ex.: ₹50k), por-transação (₹25k), saque diário (₹20k), mensal. Rastreados em **Redis** (real-time) + banco (persistente, async). Reset diário à meia-noite.

### 5. Reversão — cuidado com o timeout ambíguo

Nem toda falha significa que o débito ocorreu. Num **timeout ou resposta ambígua**, o resultado é **desconhecido** (o caso 3 de [[08 - CAP Theorem e Sistemas Distribuídos]]): disparar uma reversão imediata pode estornar uma transação que **de fato** teve sucesso, creditando o cliente duas vezes.

**Regra:** **confirmar a falha antes de reverter.** Cenários de reversão: falha após débito, cancelamento do merchant, disputa. Timeout de reversão: retry (máx 3), depois intervenção manual.

### 6. Idempotência

Cada request tem `transaction_id` único; se já existe, retorna o status sem reprocessar. Veja [[24 - Idempotência e Deduplicação]].

---

## Arquitetura final

```
ATM/POS/Online ──> API Gateway ──> Authorization Service
                                        │  (coordena tudo, stateless)
        ┌───────────────────────────────┼────────────────────────────┐
   Card Verification Service     Bank Adapter (ISO8583/REST/SOAP)   Transaction Reversal Service
   (status do cartão → PIN →      circuit breaker + pool             (confirma falha → estorna)
    limites, combinados)          │
                                  └──> Core Banking System(s)
   Redis: PIN cache (5min), balance (write-through), limites (24h)   |   PostgreSQL (shard por bank_id/card_id, partição por data)
```

Ordem no Card Verification: **status do cartão** (ACTIVE/BLOCKED/EXPIRED — rejeita cedo) → **PIN** → **limites**. Serviços stateless → escala horizontal. Cache multi-camada L1/L2/L3.

---

## ATM vs POS

| | ATM | POS |
|---|---|---|
| Natureza | saque imediato de dinheiro | pagamento a merchant |
| Débito na conta | imediato | imediato |
| Crédito | — (bank-to-bank direto) | banco do merchant credita depois (**T+1**) |
| Merchant | não envolvido | envolvido |

---

## A lição

Débito é um exercício de **consistência forte sob incerteza de rede**. A decisão de design mais importante é contra-intuitiva: **não cacheie o saldo para autorizar** — o custo de uma call extra ao banco é menor que o de autorizar sobre saldo stale. A segunda é **não reverter no escuro**: confirme a falha, porque o estado desconhecido de um timeout pode significar sucesso. O adapter pattern (herdado do gateway) e o circuit breaker cuidam da heterogeneidade e da resiliência; a cifragem de PIN cuida da conformidade. O resto é a caixa de ferramentas de escala.

> Melhorias futuras: detecção de fraude por ML em tempo real, multi-região, scaling preditivo.

---

## Fontes

- *"Designing a Debit Card Processing System — PIN Authentication, Bank Integration and Real-Time Balance Checks"*

---

## Ver também

- [[25 - Exemplo Prático - Payment Gateway]]
- [[08 - CAP Theorem e Sistemas Distribuídos]]
- [[06 - Cache]]
- [[17 - Padrões de Resiliência]]
- [[24 - Idempotência e Deduplicação]]
- [[13 - Exemplo Prático - URL Shortener]]
