# Autenticação e Autorização (Token, Session, Cookie, JWT, OAuth2)

Cinco conceitos que se confundem o tempo todo: **Token, Session, Cookie, JWT, OAuth2**. A pergunta recorrente: *"No login, uso Session ou JWT? Qual a relação entre OAuth2 e Token? Por que colocar o token num cookie?"*

A chave: cada um resolve uma coisa diferente. Não são alternativas mutuamente exclusivas — eles se **empilham**.

> Analogia do restaurante: o **cookie** é a comanda que você leva; a **session** é a ficha que o restaurante guarda com seu pedido; o **token** é um vale-refeição autossuficiente; o **JWT** é um vale-refeição padronizado e assinado; o **OAuth2** é o processo de um terceiro (app de delivery) pedir comida em seu nome com sua autorização.

---

## Cookie — o carregador (HTTP)

**Pequenos dados de texto armazenados no browser.** O servidor envia via header `Set-Cookie`; o browser **reenvia automaticamente** em cada request.

- É o mecanismo de estado do HTTP (que é stateless por natureza).
- É **um dos meios** de transportar Session IDs e tokens.

Atributos de segurança importantes:

| Atributo | Efeito |
|---|---|
| `HttpOnly` | JS não acessa → mitiga **XSS** |
| `Secure` | só trafega via HTTPS |
| `SameSite` | mitiga **CSRF** |
| `Max-Age` / `Expires` | validade |
| `Path` / `Domain` | escopo |

---

## Session — o estado (no servidor)

**Informação de estado do usuário armazenada no servidor.** O servidor cria um `sessionId` único e normalmente o passa ao browser via cookie. O browser reenvia o ID; o servidor identifica o usuário e recupera o estado.

Armazenamento da session:
- **Memória (default):** simples, mas **não serve para cluster**.
- **Redis / banco distribuído:** resolve a sincronização em ambiente com load balancer — requests podem cair em servidores diferentes (veja o problema de **session affinity** em [[03 - Load Balancing]] e [[29 - 28 Conceitos Essenciais (Referência)]]).

> Session guarda estado **no servidor** → carga de memória e problema de escala horizontal (precisa compartilhar estado). Externalizar a session é a solução robusta, não depender de stickiness.

---

## Token — a credencial (no cliente)

**Credencial de identidade autossuficiente.** O servidor **não precisa** guardar estado da sessão; a informação de autenticação vai dentro do próprio token. Base da **autenticação stateless**.

| | Session | Token |
|---|---|---|
| Estado | no servidor (memória/store) | no cliente (o token) |
| Escalabilidade | ruim em distribuído (precisa compartilhar) | ótima (stateless) |
| Cross-domain | difícil (restrições de cookie) | fácil (vai no header) |

---

## JWT — o padrão de token

**JSON Web Token (RFC 7519)** — padrão aberto para transmitir informação como objeto JSON, **assinado digitalmente** (verificável e confiável).

Estrutura: `header.payload.signature`

```
// Header:    { "alg": "HS256", "typ": "JWT" }
// Payload:   { "sub": "1234567890", "name": "John Doe", "iat": 1516239022, "exp": 1516242622 }
// Signature: HMACSHA256(base64Url(header) + "." + base64Url(payload), secret)
```

Boas práticas:
- **Armazenamento seguro:** evite `localStorage` (vulnerável a XSS); prefira **cookie `HttpOnly`** ou memória do front.
- **Dual-token (refresh):**
  - **Access Token** — validade curta (ex.: 1h).
  - **Refresh Token** — validade longa (ex.: 7 dias), troca o access token via endpoint `/refresh`.
- Mitiga o risco de tokens longevos comprometidos.

---

## OAuth2 — o framework de autorização

**Framework de autorização** que permite a apps terceiros acessarem recursos protegidos **em nome do usuário**, após autorização.

Papéis:
- **Resource Owner** — o usuário
- **Client** — o app terceiro
- **Authorization Server** — emite access tokens
- **Resource Server** — hospeda os recursos protegidos

Fluxo mais comum: **Authorization Code** (o client recebe um código, troca por um access token no authorization server).

---

## Comparação e recomendações

| Conceito | O que é |
|---|---|
| **Cookie** | Carregador — mecanismo de estado do HTTP |
| **Session** | Estado do usuário no servidor |
| **Token** | Credencial de autenticação/autorização |
| **JWT** | Implementação padronizada de token (autossuficiente, assinada) |
| **OAuth2** | Framework que define o fluxo de autorização de terceiros |

**Recomendação por caso:**
- **Web app simples:** Session + Cookie
- **Front/back separados, microsserviços:** JWT + HTTP Header
- **Autorização de terceiros:** OAuth2 (+ JWT)

> Não existe a melhor solução, só a mais adequada. Em escala, autenticação e autorização viram **hot paths** — centralize políticas, cacheie permissões com TTL curto e enxugue os claims. Veja o caso real em [[27 - Escalando .NET para 1M de Usuários]].

---

## Fontes

- *"Token, Session, Cookie, JWT, OAuth2 — I can't tell the difference!"*

---

## Ver também

- [[03 - Load Balancing]]
- [[27 - Escalando .NET para 1M de Usuários]]
- [[29 - 28 Conceitos Essenciais (Referência)]]
- [[06 - Cache]]
