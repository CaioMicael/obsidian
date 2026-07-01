# Cache

Caching é uma das técnicas de maior alavancagem em system design. A ideia é elegantemente simples: **armazene o resultado de uma operação cara em um store rápido em memória** para que requests subsequentes pela mesma data possam ser servidos sem repetir o trabalho caro.

> *"There are only two hard things in Computer Science: cache invalidation and naming things."* — Phil Karlton

Essa frase sobrevive porque captura uma verdade genuína: decidir **quando evitar ou atualizar** dados em cache é muito mais difícil do que fazer o caching em si.

---

## Como funciona

```
Request chega
    ↓
Verificar cache
    ↓              ↓
Cache HIT       Cache MISS
    ↓              ↓
Retorna dado   Busca no banco
imediatamente      ↓
               Salva no cache
                   ↓
               Retorna dado
```

- **Cache Hit:** o dado que você procura já está no cache. Você economiza a viagem ao banco inteiramente.
- **Cache Miss:** o dado não está no cache. Você vai ao banco, busca, armazena no cache para a próxima vez, e retorna.

**Por que é tão eficaz?** Memória é muito mais rápida que disco. Leitura de memória: nanosegundos. Leitura de disco giratório: milissegundos. Diferença de **4 a 5 ordens de magnitude**. Para dados frequentemente acessados, um cache pode reduzir a carga no banco em **90% ou mais**.

---

## Cache Invalidation

Se os dados subjacentes mudam no banco, o cache ainda tem a versão antiga. Quem lê do cache agora recebe dados stale (desatualizados).

**Cache invalidation é o problema de descobrir quando atualizar ou remover dados do cache** para que ele fique sincronizado com o banco.

Em um sistema distribuído com múltiplos caches e múltiplos writers, "quando" não é óbvio de forma alguma.

---

## Estratégias de Invalidação

### TTL (Time-To-Live)
Cada item em cache tem um **tempo de expiração**. Após o tempo passar, o item é evictado. Na próxima vez que for requisitado, é buscado fresh no banco.

- **Simples** de implementar
- **Desvantagem:** seus dados podem estar stale até o momento que o TTL expira

### Write-Through
Quando um write acontece no banco, você **também atualiza o cache** ao mesmo tempo. O cache sempre tem dados frescos.

- **Vantagem:** cache sempre atualizado
- **Desvantagem:** writes são mais lentos (precisam atualizar dois lugares)

### Cache-Aside (Lazy Loading)
O código da aplicação gerencia o cache explicitamente:
- Em um **miss**: app busca do banco e popula o cache
- Em um **write**: app atualiza o banco e **invalida** (deleta) as entradas relevantes do cache. O próximo read será um miss, buscando dados atualizados.

**Qual usar?** Depende de quanto staleness você pode tolerar e quão write-heavy é seu workload.

---

## Políticas de Eviction

Caches têm memória finita e precisam periodicamente evictar entradas.

| Política | Como funciona | Melhor para |
|---|---|---|
| **LRU** (Least Recently Used) | Evicta o item não acessado há mais tempo | Uso geral |
| **LFU** (Least Frequently Used) | Evicta o item acessado menos frequentemente | Dados com frequência estável |
| **TTL** (Time-To-Live) | Evicta após tempo fixo de expiração | Dados com validade conhecida |

**Redis** suporta todas as três e é o padrão da indústria para caching distribuído.

---

## Onde colocar o cache?

### Cache local (in-process)
- Fica na memória do próprio servidor
- Extremamente rápido (sem latência de rede)
- **Problema:** cada servidor tem seu próprio cache — inconsistência entre servidores

### Cache distribuído (ex: Redis, Memcached)
- Um serviço de cache separado compartilhado por todos os servidores
- Ligeiramente mais lento (requer um hop de rede)
- **Vantagem:** consistência e cache compartilhado

---

## Thundering Herd

Quando uma entrada de cache expira (ou está vazia), **muitos requests chegam ao mesmo tempo** para o mesmo dado. Todos erram o cache e todos stampede para o banco simultaneamente, potencialmente sobrecarregando-o.

**Soluções:**
- **Cache locking:** somente um request popula o cache, os outros esperam
- **Jitter no TTL:** randomizar levemente os TTLs para que nem tudo expire no mesmo instante

---

## Ver também

- [[04 - Bancos de Dados]]
- [[05 - Replicação e Sharding]]
- [[09 - CDN]]
- [[13 - Exemplo Prático - URL Shortener]]
