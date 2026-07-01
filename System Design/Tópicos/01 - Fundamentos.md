# Fundamentos de System Design

## O que é System Design?

System design é o processo de definir a **arquitetura, componentes, módulos, interfaces e fluxos de dados** de um sistema para satisfazer requisitos funcionais e não-funcionais.

Um sistema bem-desenhado não é apenas aquele que funciona — é aquele que:
- Funciona de forma **confiável** sob pico de carga
- Se recupera **graciosamente** de falhas parciais
- **Escala horizontalmente** conforme a demanda cresce
- Pode ser entendido e modificado pelos engenheiros que o herdam

> *"Good system design is invisible. You only notice bad system design — usually at 3 a.m. during an outage."*

---

## O que é um "sistema"?

Um sistema é uma coleção de componentes que trabalham juntos para fazer algo. Para valer a pena "desenhar", um sistema precisa de três coisas:

| Elemento | Descrição | Exemplo |
|---|---|---|
| **State** | Algo que ele precisa lembrar | Tarefas de um to-do app, emails do Gmail |
| **Requests** | Algo que pede trabalho | Usuário clicando um botão, uma API call |
| **Constraints** | Limites de tempo, dinheiro, confiabilidade | Hardware finito, rede não-confiável |

**State é a parte difícil.** Qualquer coisa que apenas computa e descarta o resultado (uma calculadora) é trivialmente fácil de escalar. State persiste, e isso cria problemas.

---

## Por que System Design é difícil?

A parte difícil **não é a tecnologia** — a tecnologia está bem entendida. A parte difícil é **raciocinar claramente sobre constraints e trade-offs sob incerteza**.

Quase todo conceito em system design — load balancers, bancos distribuídos, message queues — existe por causa de uma verdade incontornável: **a realidade não coopera**.

- Máquinas falham
- Redes caem
- Usuários multiplicam
- Dados crescem mais rápido do que o esperado

A diferença entre "funciona no meu laptop" e "funciona para um milhão de pessoas" não é apenas uma versão maior do mesmo problema. É um conjunto completamente diferente de problemas.

---

## Os primeiros princípios

Antes de decorar padrões, internalize as **constraints físicas** que esses padrões estão respondendo:

- **Memória é mais rápida que disco**
- **Local é mais rápido que rede**
- **Simples é mais confiável que complexo**
- **Tudo falha**
- **Consistência e disponibilidade não são gratuitas quando a rede é não-confiável**

Quando você internaliza essas restrições, você para de perguntar *"qual padrão devo usar?"* e começa a perguntar *"qual é o gargalo?"* — e a abordagem certa geralmente se torna óbvia.

---

## Ver também

- [[02 - Escalabilidade]]
- [[08 - CAP Theorem e Sistemas Distribuídos]]
- [[12 - Framework de Design]]
