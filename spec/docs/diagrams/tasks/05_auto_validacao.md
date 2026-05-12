# Cenário 05 — Auto-validação por timeout

Responsável conclui a task. Criador não valida nem discorda dentro de 48h. Sistema auto-valida e transfere HC.

```mermaid
sequenceDiagram
    participant Criador
    participant Sistema
    participant Responsavel as Responsável

    Note over Sistema: estado: Em Andamento

    Responsavel->>Sistema: marca como concluída

    Note over Sistema: estado: Aguardando Validação

    Sistema->>Criador: notificação — aguardando validação (prazo: 48h)
    Sistema->>Criador: lembrete — prazo de validação se aproximando

    Note over Sistema: 48h se passam sem resposta do Criador

    Sistema->>Sistema: auto-valida a task
    Sistema-->>Responsavel: HC transferidas ao saldo do Responsável
    Sistema->>Responsavel: notificação — HC creditadas ao seu saldo
    Sistema->>Criador: notificação — task auto-validada por timeout
    Sistema->>Responsavel: notificação — task concluída e validada

    Note over Sistema: estado: Concluída
```
