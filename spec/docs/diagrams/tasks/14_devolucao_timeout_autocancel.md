# Cenário 14 — Devolução com timeout do Criador (auto-cancel)

Responsável devolve a task. Criador não responde em 48h. Sistema classifica automaticamente como saída acordada e cancela a task.

```mermaid
sequenceDiagram
    participant Criador
    participant Sistema
    participant Responsavel as Responsável

    Note over Sistema: estado: Em Andamento

    Responsavel->>Sistema: devolve a task
    Sistema->>Criador: notificação — task devolvida, aguardando decisão (prazo: 48h)
    Sistema->>Criador: lembrete — prazo de decisão se aproximando

    Note over Sistema: estado: Devolvida

    Note over Sistema: 48h se passam sem resposta do Criador

    Sistema->>Sistema: classifica automaticamente como saída acordada
    Sistema->>Sistema: auto-cancela a task
    Sistema-->>Criador: HC devolvidas ao saldo do Criador
    Sistema->>Criador: notificação — HC creditadas ao seu saldo
    Sistema->>Criador: notificação — task auto-cancelada, devolução classificada como saída acordada
    Sistema->>Responsavel: notificação — task cancelada, sem impacto na reputação

    Note over Sistema: estado: Cancelada
```
