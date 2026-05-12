# Cenário 08 — Criador discorda → envia correções → Responsável rejeita → Em Arbitragem → árbitro decide a favor do Responsável

Criador envia correções. Responsável rejeita e registra o motivo. Com árbitro definido: árbitro analisa e decide que a task estava concluída corretamente.

```mermaid
sequenceDiagram
    participant Criador
    participant Sistema
    participant Responsavel as Responsável
    participant Arbitro as Árbitro

    Note over Sistema: estado: Aguardando Validação (com árbitro definido)

    Sistema->>Criador: notificação — Responsável marcou como concluída, aguardando validação
    Criador->>Sistema: discorda da conclusão

    Sistema->>Criador: escolha: enviar correções ou cancelar a task?
    Criador->>Sistema: opta por enviar correções

    Sistema->>Responsavel: notificação — Criador enviou correções, aceita ou recusa?
    Responsavel->>Sistema: recusa as correções
    Responsavel->>Sistema: informa motivo da discordância

    Note over Sistema: estado: Em Conflito → Em Arbitragem

    Sistema->>Arbitro: notificação — conflito aberto (correções recusadas pelo Responsável), aguardando decisão (prazo: 72h)

    Note over Arbitro: analisa: correções solicitadas + motivo da recusa

    Arbitro->>Sistema: decide a favor do Responsável (task estava concluída corretamente)

    Note over Sistema: estado: Concluída

    Sistema-->>Responsavel: HC transferidas ao saldo do Responsável
    Sistema->>Responsavel: notificação — HC creditadas ao seu saldo
    Sistema->>Criador: notificação — árbitro decidiu que a conclusão era válida
```
