# Cenário 09 — Criador discorda → envia correções → Responsável rejeita → Em Arbitragem → árbitro decide a favor do Criador

Criador envia correções. Responsável rejeita. Com árbitro: árbitro analisa e decide que as correções eram necessárias. Task volta a Em Andamento para o Responsável ajustar.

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

    Sistema->>Arbitro: notificação — conflito aberto, aguardando decisão (prazo: 72h)

    Note over Arbitro: analisa: correções solicitadas + motivo da recusa

    Arbitro->>Sistema: decide a favor do Criador (correções eram necessárias)
    Sistema->>Responsavel: notificação — árbitro exige as correções
    Sistema->>Criador: notificação — árbitro decidiu a favor das correções

    Note over Sistema: estado: Em Andamento (prazo estendido)

    Responsavel->>Sistema: realiza ajustes e marca como concluída novamente

    Note over Sistema: estado: Aguardando Validação

    Sistema->>Criador: notificação — aguardando validação
    Criador->>Sistema: valida a conclusão

    Note over Sistema: estado: Concluída

    Sistema-->>Responsavel: HC transferidas ao saldo do Responsável
    Sistema->>Responsavel: notificação — HC creditadas ao seu saldo
```
