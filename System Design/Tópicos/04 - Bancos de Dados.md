# Bancos de Dados

O banco de dados é o coração de quase todo sistema — e a escolha entre SQL e NoSQL é uma das decisões arquiteturais mais consequentes que você vai tomar. Nenhum é universalmente superior; cada um se destaca em contextos diferentes.

---

## Reads vs Writes

Na maioria das aplicações, **reads superam writes massivamente**. Pense no Twitter: milhões de pessoas lendo tweets para cada pessoa escrevendo um novo. Essa assimetria importa muito para o design.

**Reads são relativamente fáceis de escalar:** você pode ter múltiplas cópias do banco e direcionar reads para qualquer uma delas.

**Writes são difíceis de escalar:** quando alguém escreve dados, você precisa que todas as cópias do banco concordem com o que é correto. Fazer múltiplas máquinas concordarem em algo é um dos problemas centrais e difíceis em sistemas distribuídos.

---

## Bancos Relacionais (SQL)

Bancos relacionais organizam dados em **tabelas estruturadas com schemas predefinidos**. Eles impõem propriedades **ACID**:

| Propriedade | Significado |
|---|---|
| **Atomicity** | Uma transação é tudo ou nada |
| **Consistency** | O banco sempre vai de um estado válido para outro válido |
| **Isolation** | Transações concorrentes não se interferem |
| **Durability** | Dados escritos persistem mesmo após falhas |

**Quando usar SQL:**
- Dados com relações claras
- Schema relativamente estável
- Necessidade de queries complexas
- Corretude não-negociável (ledger financeiro, sistema de pedidos e-commerce)

**Exemplos:** PostgreSQL, MySQL, SQLite

---

## Bancos NoSQL

Bancos NoSQL trocam parte da estrutura rígida e garantias ACID por **flexibilidade, performance em escala e facilidade de sharding horizontal**. Vêm em sabores diferentes, cada um otimizado para um padrão de acesso diferente:

| Tipo | Melhor para | Exemplos |
|---|---|---|
| **Document** | Dados hierárquicos, semi-estruturados | MongoDB, CouchDB |
| **Key-Value** | Lookups simples, caching | Redis, DynamoDB |
| **Wide-Column** | Escrita em grande escala, séries temporais | Cassandra, HBase |
| **Graph** | Relacionamentos complexos, redes sociais | Neo4j, Amazon Neptune |

---

## O Banco como Gargalo

Com múltiplos servidores stateless, o banco vira o novo gargalo: em vez de um servidor sobrecarregado, você tem um banco sendo atingido por dez servidores simultaneamente.

A solução não é simplesmente "adicionar mais bancos" da mesma forma que você adiciona servidores — por causa do problema de writes.

Se você adiciona um segundo banco e ambos aceitam writes, eles podem receber dados diferentes. Fazer múltiplos bancos concordarem em cada write é possível, mas requer coordenação (consenso) e é lento.

Soluções reais:
- **Read Replicas** → para escalar reads (ver [[05 - Replicação e Sharding]])
- **Sharding** → para escalar writes (ver [[05 - Replicação e Sharding]])
- **Cache** → para reduzir carga no banco (ver [[06 - Cache]])

---

## Quando usar SQL vs NoSQL?

| Critério | SQL | NoSQL |
|---|---|---|
| Schema | Fixo, bem definido | Flexível, variável |
| Relacionamentos | Muitos, complexos | Poucos ou simples |
| Consistência | Forte (ACID) | Eventual (geralmente) |
| Escala de writes | Limitada | Alta |
| Queries complexas | Excelente | Limitada |
| Casos de uso | Financeiro, e-commerce | Social, analytics, IoT |

---

## Ver também

- [[05 - Replicação e Sharding]]
- [[06 - Cache]]
- [[08 - CAP Theorem e Sistemas Distribuídos]]
