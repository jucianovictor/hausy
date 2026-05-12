# Cenário 18 — Cancelamento pelo Criador sem árbitro

Task em andamento sem árbitro. Criador decide cancelar livremente a qualquer momento.

```mermaid
sequenceDiagram
    participant Criador
    participant Sistema
    participant Responsavel as Responsável

    Note over Sistema: estado: Em Andamento (sem árbitro)

    Criador->>Sistema: cancela a task

    Note over Sistema: estado: Cancelada

    Sistema-->>Criador: HC devolvidas ao saldo do Criador
    Sistema->>Criador: notificação — HC creditadas ao seu saldo
    Sistema->>Responsavel: notificação — task cancelada pelo Criador
```
