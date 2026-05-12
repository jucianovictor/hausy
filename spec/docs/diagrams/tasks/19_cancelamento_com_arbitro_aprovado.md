# Cenário 19 — Cancelamento pelo Criador com árbitro, árbitro aprova

Task em andamento com árbitro definido. Criador solicita cancelamento. Árbitro recebe notificação e aprova.

```mermaid
sequenceDiagram
    participant Criador
    participant Sistema
    participant Responsavel as Responsável
    participant Arbitro as Árbitro

    Note over Sistema: estado: Em Andamento (com árbitro definido)

    Criador->>Sistema: solicita cancelamento da task
    Sistema->>Arbitro: notificação — Criador solicita cancelamento, aprovado ou rejeitado?
    Sistema->>Responsavel: notificação — Criador solicitou cancelamento, aguardando árbitro

    Arbitro->>Sistema: aprova o cancelamento

    Note over Sistema: estado: Cancelada

    Sistema-->>Criador: HC devolvidas ao saldo do Criador
    Sistema->>Criador: notificação — HC creditadas ao seu saldo
    Sistema->>Responsavel: notificação — task cancelada (árbitro aprovou)
    Sistema->>Criador: notificação — cancelamento aprovado pelo árbitro
```
