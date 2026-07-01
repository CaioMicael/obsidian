# Replicação e Sharding

Conforme seus dados crescem além do que uma máquina consegue armazenar, você enfrenta duas estratégias complementares:
- **Replicação:** copiar os mesmos dados para múltiplas máquinas (redundância e performance de leitura)
- **Sharding:** dividir os dados entre múltiplas máquinas (cada uma armazena um subconjunto)

---

## Replicação

### Leader-Follower (Primary-Replica)

No setup típico, **todos os writes vão para o nó primário (leader)**, que então replica as mudanças para um ou mais nós réplica (followers).

- Tráfego de **read** pode ser distribuído entre as réplicas → dramaticamente aumenta o throughput de leitura
- Se o primário falha, uma réplica pode ser **promovida a primário** → alta disponibilidade

### Replication Lag

Quando um write acontece no primário, leva um pequeno tempo para esse write se propagar às réplicas. Durante esse janela, um usuário que lê de uma réplica pode ver dados ligeiramente antigos.

- Normalmente: milissegundos
- Em sistemas sobrecarregados ou entre regiões geográficas: pode chegar a segundos
- **Um feed de social media pode tolerar** um post com alguns segundos de delay
- **Um saldo bancário provavelmente não pode**

---

## Sharding

**Sharding** (também chamado de horizontal partitioning) distribui linhas entre múltiplas instâncias de banco de dados baseado em uma **shard key**.

```
Usuários 1 - 1.000.000      → Database 1
Usuários 1.000.001 - 2.000.000 → Database 2
Usuários 2.000.001 - 3.000.000 → Database 3
```

### Escolha da Shard Key

Escolher a shard key certa é crítico. Uma boa shard key distribui dados e carga de forma uniforme entre os shards.

**Hot Shards — o problema de uma shard key ruim:**

Se você shardar posts de uma rede social por `user_id`, uma celebridade com 50 milhões de seguidores cria um "hot shard" — um shard que recebe uma fração desproporcional do tráfego, anulando os benefícios do sharding.

Uma abordagem melhor pode envolver uma chave composta ou usar **consistent hashing** para distribuir a carga de forma mais uniforme.

### Custo do Sharding

- Queries cross-shard ("me dê todos os usuários que atendem a alguma condição que abrange shards") ficam **muito caras**
- Aumenta a complexidade operacional
- Mudanças na shard key são dolorosas

---

## Consenso

Fazer múltiplos bancos concordarem em cada write é possível, mas requer **consensus**: cada write precisa ser confirmado por uma maioria dos bancos antes de ser considerado committed.

**O preço é latência:** você está esperando múltiplas máquinas confirmarem antes de responder ao cliente.

Algoritmos famosos de consenso:
- **Paxos**
- **Raft** (mais fácil de entender e implementar)

---

## Replicação vs Sharding — quando usar cada um?

| | Replicação | Sharding |
|---|---|---|
| **Objetivo** | Redundância + scale de reads | Scale de writes + storage |
| **Dados** | Cópia completa em cada nó | Subconjunto em cada nó |
| **Queries** | Simples | Cross-shard ficam caras |
| **Complexidade** | Menor | Maior |
| **Melhor para** | Reads pesados | Writes pesados, dados enormes |

Na prática, sistemas grandes usam **as duas**: replicação dentro de cada shard para alta disponibilidade, e sharding para distribuir o volume total.

---

## Ver também

- [[04 - Bancos de Dados]]
- [[06 - Cache]]
- [[08 - CAP Theorem e Sistemas Distribuídos]]
