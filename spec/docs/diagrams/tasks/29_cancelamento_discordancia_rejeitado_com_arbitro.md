# Cenário 29 — Criador discorda → opta por cancelar → Responsável rejeita → Em Arbitragem

Criador quer cancelar. Responsável rejeita e registra o motivo. Com árbitro: árbitro decide se o cancelamento é válido ou se a conclusão deve ser aceita.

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
    Criador->>Sistema: opta por cancelar (informa motivo do cancelamento)

    Sistema->>Responsavel: notificação — Criador solicitou cancelamento, motivo: [motivo], você aceita ou entra em conflito?
    Responsavel->>Sistema: entra em conflito
    Responsavel->>Sistema: informa motivo da discordância com o cancelamento

    Note over Sistema: estado: Em Conflito → Em Arbitragem

    Sistema->>Arbitro: notificação — conflito sobre cancelamento, motivos registrados de ambos, aguardando decisão (prazo: 72h)

    Note over Arbitro: analisa: motivo do cancelamento (Criador) + motivo da discordância (Responsável)

    alt Árbitro aprova o cancelamento (a favor do Criador)
        Arbitro->>Sistema: aprova o cancelamento
        Note over Sistema: estado: Cancelada
        Sistema-->>Criador: HC devolvidas ao saldo do Criador
        Sistema->>Criador: notificação — HC creditadas ao seu saldo
        Sistema->>Responsavel: notificação — árbitro aprovou o cancelamento
    else Árbitro rejeita o cancelamento (a favor do Responsável)
        Arbitro->>Sistema: rejeita o cancelamento — task estava concluída
        Note over Sistema: estado: Concluída
        Sistema-->>Responsavel: HC transferidas ao saldo do Responsável
        Sistema->>Responsavel: notificação — HC creditadas ao seu saldo
        Sistema->>Criador: notificação — árbitro rejeitou o cancelamento, conclusão validada
    end
```
