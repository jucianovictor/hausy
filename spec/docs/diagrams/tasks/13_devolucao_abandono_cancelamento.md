# Cenário 13 — Devolução classificada como abandono + cancelamento

Responsável devolve a task. Criador classifica como abandono (impacta reputação negativamente) e cancela a task.

```mermaid
sequenceDiagram
    participant Criador
    participant Sistema
    participant Responsavel as Responsável

    Note over Sistema: estado: Em Andamento

    Responsavel->>Sistema: devolve a task
    Sistema->>Criador: notificação — task devolvida, aguardando decisão (prazo: 48h)
    Sistema->>Responsavel: notificação — devolução registrada

    Note over Sistema: estado: Devolvida

    Criador->>Sistema: classifica como abandono
    Sistema-->>Responsavel: reputação impactada negativamente (índice de conclusão reduzido)

    Criador->>Sistema: cancela a task

    Note over Sistema: estado: Cancelada

    Sistema-->>Criador: HC devolvidas ao saldo do Criador
    Sistema->>Criador: notificação — HC creditadas ao seu saldo
    Sistema->>Responsavel: notificação — task cancelada, devolução classificada como abandono
```
