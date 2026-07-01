# Idempotência e Deduplicação

Em sistemas distribuídos, **operações duplicadas não são exceções raras — são esperadas**. O usuário clica "enviar" duas vezes, um cliente mobile retenta por conexão instável, um provider de webhook reenvia o evento se não recebe o `200`, um load balancer reenvia um request que pareceu dar timeout.

**Idempotência** é a propriedade de que executar uma operação múltiplas vezes tem o **mesmo efeito** que executá-la uma vez. Formalmente: `f(f(x)) = f(x)`.

- Somar 1 a um número: **não** é idempotente.
- Setar um número para 5: **é** idempotente (cem vezes → ainda 5).

Reads são naturalmente idempotentes; o perigo está nas **operações que mudam estado** — acima de tudo as que envolvem dinheiro.

> Aprofunda a seção de idempotência de [[08 - CAP Theorem e Sistemas Distribuídos]] com um caso real de EDA em escala.

---

## O caso: o feed que duplicava

Um newsfeed social com **milhões de writes/dia**: usuário cria um post → producer emite evento → consumers fazem **fan-out-on-write** atualizando timelines dos seguidores. Rápido, desacoplado, otimizado para throughput — assumindo entrega ideal.

Conforme o tráfego cresceu, apareceram bugs sutis:
- Usuários viam o **mesmo post duas vezes**.
- Contadores de like **inconsistentes** (drift de 5–10%).
- Tickets de suporte sobre conteúdo "fantasma".

**Causa raiz:** a garantia **at-least-once** do broker. O `FeedWriter` pega o evento, escreve no banco, e prepara o ACK — mas um **timeout de rede** faz o broker nunca receber o ACK. O broker assume falha, espera o **visibility timeout** e **redelivra** para outro worker. O segundo worker não sabe que o trabalho já foi feito e insere o post de novo. Com PK auto-incremento, vira uma linha "fantasma" válida.

Pior com **agregações**: um `LikeAdded` duplicado incrementa o contador duas vezes (coluna materializada `like_count`), inflando métricas.

> Confiar em settings default do broker **mascara** loops de retry até que carga alta dispare uma cascata de duplicatas.

---

## Camada 1 — writers idempotentes (no storage)

Três padrões para endurecer os writers contra execução duplicada:

1. **Chaves determinísticas** — pare de gerar IDs aleatórios no write path. Derive a chave **dos próprios dados** (ex.: hash de `userId + postId`, ou um `userActionId` atribuído pelo producer). Todo retry da mesma ação lógica gera a mesma PK → o banco **rejeita** a duplicata via constraint de unicidade.
2. **Mudanças de estado atômicas** — em vez de ler-somar-escrever (sujeito a race condition), use **incremento atômico** do banco, combinado com deduplicação (o incremento só acontece na **primeira observação** da ação).
3. **Upsert** — ao costurar posts nas timelines, use "insere ou atualiza se já existe". Um evento reprocessado **sobrescreve** com dados idênticos em vez de duplicar.

> Chaves determinísticas são a **primeira linha de defesa** — empurram a deduplicação para as constraints de unicidade do storage engine.

Mas confiar **só** no banco é caro em escala: rejeitar inserts via exceção consome IOPS desnecessário. Precisa de um pré-filtro leve.

---

## Camada 2 — o gatekeeper Redis (na borda)

Atribua um `eventId` (UUID) **globalmente único** a cada mensagem, no **producer**. Esse ID acompanha o payload por todo o pipeline.

- **Redis `SET NX`:** ao receber o evento, o consumer tenta setar a chave `eventId`. `SET NX` só seta se a chave **não existe**.
  - Retorna `false` → é duplicata (ou está sendo processado por outra thread) → **descarta** imediatamente, poupando CPU e I/O do banco.
  - Retorna `true` → segue com a lógica de negócio.
- **Filtragem na borda:** impede o "thundering herd" de retries de chegar ao domínio. Mesmo que o broker reenvie um lote grande, a maioria é rejeitada em **milissegundos**.

> **Dica prática:** sempre coloque **TTL** nas chaves de deduplicação (evita memory leak de milhões de IDs antigos). Configure o TTL para **exceder ligeiramente a janela máxima de retry** do broker.

Abordagem **dual-layer**: filtro rápido no Redis + constraint dura no banco = rede de segurança robusta.

---

## Auditando com replays (chaos testing)

Você só ganha confiança em idempotência **validando sob condições de falha**. O time reproduziu **um dia inteiro de logs de produção** (milhões de ações) num ambiente de staging, **injetando duplicatas** e **embaralhando a ordem** para simular partições severas. Efeitos colaterais (push notifications) foram **mockados** para não spammar usuários.

Resultado: comparando row counts e checksums entre origem e destino, os snapshots bateram **perfeitamente** — mesmo reproduzindo o stream **3x seguidas**, o `LikeCount` permaneceu correto e cada post apareceu **exatamente uma vez**. Ferramentas como **Debezium** (CDC) capturaram as mudanças para verificação.

> Testar com dados de "happy path" **não** revela bugs de concorrência — você precisa **induzir caos** artificialmente. Um sistema só merece o rótulo "idempotente" se reproduzir um lote grande de logs históricos produz o **mesmo estado final**.

---

## Idempotency key (o padrão canônico)

O cliente anexa um identificador único à operação; o servidor registra quais chaves já processou e **curto-circuita** repetições:

```
def charge(idempotency_key, amount):
    if Payment.exists(idempotency_key):   # já feito — ignora a duplicata
        return
    Payment.create(idempotency_key, amount)
    gateway.charge(amount)
```

O mecanismo é simples; a **disciplina** é aplicá-lo em **todo** ponto onde o estado muda sob retry. Sua ausência é a diferença entre um pagamento retentado ser ignorado com segurança e o cliente ser **cobrado duas vezes**.

---

## Onde a idempotência aparece no vault

- Entrega **at-least-once** em filas + visibility timeout → [[07 - Filas de Mensagens]]
- Retries de passos numa **Saga** → [[19 - Saga Pattern]]
- **Webhooks** que reenviam eventos → [[29 - 28 Conceitos Essenciais (Referência)]]
- Handlers de EDA que devem tolerar entrega duplicada → [[15 - Arquitetura Orientada a Eventos (EDA)]]
- Jobs de background seguros para retry → [[27 - Escalando .NET para 1M de Usuários]] e [[20 - Exemplo Prático - Job Scheduler]]
- Idempotency key em pagamentos → [[25 - Exemplo Prático - Payment Gateway]] e [[26 - Exemplo Prático - Debit Card Processing]]

> Suposições sobre entrega perfeita não são uma estratégia. Comece atribuindo IDs estáveis e únicos **no producer**; depois disso, dedupe stores e chaos testing ficam seguros de introduzir.

---

## Fontes

- *"How mastering idempotency saved our event-driven system"*
- *"28 Core System Design Concepts, Explained Through the Failures They Prevent"* (conceito 27)

---

## Ver também

- [[08 - CAP Theorem e Sistemas Distribuídos]]
- [[07 - Filas de Mensagens]]
- [[15 - Arquitetura Orientada a Eventos (EDA)]]
- [[19 - Saga Pattern]]
- [[23 - Kafka vs RabbitMQ]]
- [[06 - Cache]]
