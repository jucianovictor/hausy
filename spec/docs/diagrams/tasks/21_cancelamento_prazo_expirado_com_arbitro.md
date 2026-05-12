# Cenário 21 — Cancelamento com árbitro após prazo expirado (exceção)

Task com árbitro em estado Prazo Expirado. Criador pode cancelar livremente — a exceção da regra de árbitro se aplica quando o prazo já expirou e a task ainda não foi concluída.

```mermaid
sequenceDiagram
    participant Criador
    participant Sistema
    participant Responsavel as Responsável

    Note over Sistema: estado: Em Andamento (com árbitro definido)

    Note over Sistema: deadline passa sem conclusão

    Sistema->>Criador: notificação — prazo expirado, cancelar ou estender?

    Note over Sistema: estado: Prazo Expirado

    Note over Criador,Sistema: exceção: prazo expirado → Criador pode cancelar sem autorização do árbitro

    Criador->>Sistema: cancela a task (sem precisar do árbitro)

    Note over Sistema: estado: Cancelada

    Sistema-->>Criador: HC devolvidas ao saldo do Criador
    Sistema->>Criador: notificação — HC creditadas ao seu saldo
    Sistema->>Responsavel: notificação — task cancelada pelo Criador (prazo havia expirado)
```
