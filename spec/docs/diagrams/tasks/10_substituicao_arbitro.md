# Cenário 10 — Substituição de árbitro por timeout

Árbitro não decide dentro do prazo configurado (default: 72h). Sistema elege novo árbitro aleatório entre membros elegíveis. Novo árbitro decide.

```mermaid
sequenceDiagram
    participant Criador
    participant Sistema
    participant Responsavel as Responsável
    participant Arbitro as Árbitro original
    participant NovoArbitro as Novo Árbitro

    Note over Sistema: estado: Em Arbitragem

    Sistema->>Arbitro: notificação — conflito aberto, prazo: 72h
    Sistema->>Arbitro: lembrete — prazo de decisão se aproximando

    Note over Sistema: 72h se passam sem decisão do Árbitro original

    Sistema->>Sistema: elege novo Árbitro aleatoriamente (critério: não ser Criador/Responsável, ter acesso a Tarefas, estar ativo)
    Sistema->>NovoArbitro: notificação — você foi eleito árbitro, prazo: 72h
    Sistema->>Criador: notificação — árbitro substituído
    Sistema->>Responsavel: notificação — árbitro substituído

    Note over Sistema: estado: Em Arbitragem (novo árbitro)

    NovoArbitro->>Sistema: analisa evidências
    NovoArbitro->>Sistema: decide a favor do Responsável

    Note over Sistema: estado: Concluída

    Sistema-->>Responsavel: HC transferidas ao saldo do Responsável
    Sistema->>Responsavel: notificação — HC creditadas ao seu saldo
    Sistema->>Criador: notificação — novo árbitro decidiu a favor do Responsável
```
