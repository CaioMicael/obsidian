# CDN (Content Delivery Network)

## O que é uma CDN?

Uma **Content Delivery Network (CDN)** é uma rede geograficamente distribuída de servidores chamados **edge nodes** ou **Points of Presence (PoPs)** que fazem cache e servem conteúdo para usuários a partir do local mais próximo a eles.

### O problema sem CDN

Um usuário em Tóquio requisita uma imagem hospedada em um servidor na Virgínia. Sem CDN, essa imagem precisa viajar pelo Oceano Pacífico. Latência: centenas de milissegundos.

### Com CDN

A imagem é servida de um nó em Singapura, mais próximo ao usuário. Latência: single digits de milissegundos.

---

## Casos de uso

### Conteúdo estático (uso clássico)
- Imagens
- Bundles JavaScript
- CSS e fontes
- Vídeos

### Casos de uso modernos
CDNs modernas vão muito além do caching de arquivos estáticos:
- **Cachear respostas inteiras de APIs**
- **Rodar funções serverless na edge** (Cloudflare Workers, AWS Lambda@Edge)
- **Terminar conexões SSL** — alivia compute significativo dos seus servidores de origem
- **DDoS protection** — absorve ataques na edge, antes de chegarem à sua infraestrutura

---

## Como funciona o cache de uma CDN?

```
Primeira request de Tóquio para /imagem.jpg:
    Usuário → Edge node (Singapura) → MISS → Servidor origem (Virgínia)
    Servidor origem retorna a imagem
    Edge node salva em cache
    Edge node retorna ao usuário

Segunda request de Tóquio para /imagem.jpg:
    Usuário → Edge node (Singapura) → HIT → Retorna imediatamente
```

O header `Cache-Control` no response do servidor de origem controla por quanto tempo o edge node mantém o arquivo em cache.

---

## Provedores principais

| Provedor | Destaque |
|---|---|
| **Cloudflare** | Maior rede de PoPs, DDoS protection robusta, Workers para edge computing |
| **AWS CloudFront** | Integração nativa com o ecossistema AWS |
| **Fastly** | Purge de cache em tempo real (segundos vs minutos), edge computing |
| **Akamai** | Um dos mais antigos, muito usado para mídia e enterprise |

---

## CDN como solução para problemas de rede

CDNs são a solução de system design para o problema de "muito dado se movendo, muito lentamente, por muitos hops":

- **Movem dados para mais perto dos usuários** → menos distância física
- **Reduzem carga nos servidores de origem** → só servem o que a CDN não tem em cache
- **Absorvem picos de tráfego** → um viral post ou lançamento não derruba seu servidor

---

## Quando uma CDN não ajuda

- Conteúdo **altamente personalizado** (não pode ser cacheado por CDN)
- Dados que **mudam muito rapidamente** (TTL muito curto = pouco benefício)
- APIs que retornam dados **diferentes para cada usuário** (autenticado, sem cache)

---

## Ver também

- [[06 - Cache]]
- [[02 - Escalabilidade]]
- [[08 - CAP Theorem e Sistemas Distribuídos]]
