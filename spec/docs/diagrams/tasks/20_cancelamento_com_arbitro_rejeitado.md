# Cenário 20 — Cancelamento pelo Criador com árbitro, árbitro rejeita

Task em andamento com árbitro definido. Criador solicita cancelamento. Árbitro rejeita. Task continua normalmente.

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

    Arbitro->>Sistema: rejeita o cancelamento

    Note over Sistema: estado: Em Andamento (retoma normalmente)

    Sistema->>Criador: notificação — cancelamento rejeitado pelo árbitro
    Sistema->>Responsavel: notificação — solicitação de cancelamento rejeitada, task continua
```
