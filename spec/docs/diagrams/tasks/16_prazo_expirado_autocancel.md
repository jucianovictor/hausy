# Cenário 16 — Prazo expirado, Criador não responde (auto-cancel)

Deadline passa. Sistema notifica Criador. Criador não responde em 48h. Sistema auto-cancela incondicionalmente (independente de haver árbitro).

```mermaid
sequenceDiagram
    participant Criador
    participant Sistema
    participant Responsavel as Responsável

    Note over Sistema: estado: Em Andamento

    Note over Sistema: deadline passa sem conclusão

    Sistema->>Criador: notificação — prazo expirado, cancelar ou estender? (prazo para decidir: 48h)
    Sistema->>Criador: lembrete — prazo de decisão se aproximando

    Note over Sistema: estado: Prazo Expirado

    Note over Sistema: 48h se passam sem resposta do Criador

    Sistema->>Sistema: auto-cancela a task (incondicional — independente de haver árbitro)
    Sistema-->>Criador: HC devolvidas ao saldo do Criador
    Sistema->>Criador: notificação — HC creditadas ao seu saldo
    Sistema->>Criador: notificação — task auto-cancelada por inatividade
    Sistema->>Responsavel: notificação — task cancelada

    Note over Sistema: estado: Cancelada
```
