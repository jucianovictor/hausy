# Cenário 24 — Árbitro múltiplo com votação majoritária (3 árbitros)

Task criada com 3 árbitros. Conflito aberto. Dois árbitros decidem a favor do Responsável, um contra. Maioria prevalece.

```mermaid
sequenceDiagram
    participant Criador
    participant Sistema
    participant Responsavel as Responsável
    participant Arbitro1 as Árbitro 1
    participant Arbitro2 as Árbitro 2
    participant Arbitro3 as Árbitro 3

    Note over Sistema: estado: Em Andamento (3 árbitros definidos)

    Responsavel->>Sistema: marca como concluída

    Note over Sistema: estado: Aguardando Validação

    Criador->>Sistema: discorda da conclusão

    Note over Sistema: estado: Em Conflito → Em Arbitragem

    Sistema->>Arbitro1: notificação — conflito aberto, aguardando decisão (prazo: 72h)
    Sistema->>Arbitro2: notificação — conflito aberto, aguardando decisão (prazo: 72h)
    Sistema->>Arbitro3: notificação — conflito aberto, aguardando decisão (prazo: 72h)

    Arbitro1->>Sistema: vota a favor do Responsável
    Arbitro3->>Sistema: vota contra o Responsável
    Arbitro2->>Sistema: vota a favor do Responsável

    Note over Sistema: resultado: 2 a favor × 1 contra — maioria a favor do Responsável

    Note over Sistema: estado: Concluída

    Sistema-->>Responsavel: HC transferidas ao saldo do Responsável
    Sistema->>Responsavel: notificação — HC creditadas ao seu saldo
    Sistema->>Criador: notificação — árbitros decidiram a favor do Responsável (2×1)
```
