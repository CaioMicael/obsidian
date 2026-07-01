# Load Balancing

## O que é um Load Balancer?

Um **load balancer** é o diretor de tráfego do seu sistema. Ele fica entre os clientes e o pool de servidores, distribuindo requests recebidos de acordo com um algoritmo configurado.

- Sem load balancer → você não consegue horizontal scaling verdadeiro
- Sem horizontal scaling → você não consegue sistemas altamente disponíveis

Um load balancer também realiza **health checks**: a cada poucos segundos, ele faz um ping em cada servidor. Se um servidor não responde, ele para de enviar tráfego para ele — resiliência automática sem intervenção humana.

---

## Algoritmos de Load Balancing

### Round Robin
Requests são distribuídos sequencialmente para cada servidor. Simples e eficaz quando os servidores têm capacidade e custo de request similar.

**Problema:** É ingênuo. Alguns requests demoram 1ms, outros demoram 1 minuto. Round robin manda novos requests para um servidor ocupado enquanto outros ficam ociosos.

### Least Connections
Cada novo request vai para o servidor com **menor número de conexões ativas**. Melhor proxy para "qual servidor tem capacidade agora". Ideal para workloads com duração de request variável.

### IP Hash
Um hash do IP do cliente determina qual servidor processa o request. Garante **session affinity** (o mesmo cliente sempre vai para o mesmo servidor) — crítico para aplicações stateful.

### Weighted Round Robin
Servidores recebem pesos proporcionais à sua capacidade. Um servidor com peso 3 recebe três vezes mais requests que um com peso 1. Útil quando seus servidores não são idênticos.

### Random
Requests são assignados aleatoriamente. Surpreendentemente eficaz em escala devido à lei dos grandes números, e não requer rastreamento de estado no load balancer.

---

## Comparação visual

| Algoritmo | Melhor para | Complexidade |
|---|---|---|
| Round Robin | Requests uniformes, servidores iguais | Baixa |
| Least Connections | Requests com duração variável | Média |
| IP Hash | Aplicações stateful | Média |
| Weighted | Servidores heterogêneos | Média |
| Random | Escala muito grande | Baixa |

---

## Layer 4 vs Layer 7

- **Layer 4 (Transport):** Roteamento baseado em IP/TCP sem inspecionar o conteúdo do request
- **Layer 7 (Application):** Roteamento baseado no conteúdo (URL, headers, cookies) — mais poderoso e flexível

---

## Ver também

- [[02 - Escalabilidade]]
- [[04 - Bancos de Dados]]
