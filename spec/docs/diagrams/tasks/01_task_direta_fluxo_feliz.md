# Cenário 01 — Task direta, fluxo feliz (sem árbitro, com HausyCoins)

Criador envia task diretamente a um responsável. Responsável aceita, conclui. Criador valida. HausyCoins transferidas.

```mermaid
sequenceDiagram
    participant Criador
    participant Sistema
    participant Responsavel as Responsável

    Criador->>Sistema: cria task direta (recompensa: 50 HC, prazo aceite: 24h, deadline: 7d)
    Sistema-->>Criador: HC reservadas do saldo do Criador
    Sistema->>Responsavel: notificação — nova task aguardando aceite

    Note over Sistema: estado: Aguardando Aceite

    Responsavel->>Sistema: aceita a task
    Sistema->>Responsavel: task entra no Kanban/Calendário
    Sistema->>Criador: notificação — task aceita

    Note over Sistema: estado: Em Andamento

    Responsavel->>Sistema: marca como concluída

    Note over Sistema: estado: Aguardando Validação

    Sistema->>Criador: notificação — aguardando validação (prazo: 48h)
    Criador->>Sistema: valida a conclusão

    Note over Sistema: estado: Concluída

    Sistema-->>Responsavel: 50 HC transferidas ao saldo do Responsável
    Sistema->>Responsavel: notificação — 50 HC creditadas ao seu saldo
```
