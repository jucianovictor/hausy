# Cenário 27 — Criador discorda → opta por cancelar → Responsável aceita o cancelamento

Criador discorda da conclusão e decide cancelar a task (com motivo). Responsável aceita o cancelamento. HC devolvidas ao Criador.

```mermaid
sequenceDiagram
    participant Criador
    participant Sistema
    participant Responsavel as Responsável

    Note over Sistema: estado: Aguardando Validação

    Sistema->>Criador: notificação — Responsável marcou como concluída, aguardando validação
    Criador->>Sistema: discorda da conclusão

    Sistema->>Criador: escolha: enviar correções ou cancelar a task?
    Criador->>Sistema: opta por cancelar (informa motivo do cancelamento)

    Sistema->>Responsavel: notificação — Criador discordou e solicitou cancelamento, motivo: [motivo], você aceita ou entra em conflito?

    Responsavel->>Sistema: aceita o cancelamento

    Note over Sistema: estado: Cancelada

    Sistema-->>Criador: HC devolvidas ao saldo do Criador
    Sistema->>Criador: notificação — HC creditadas ao seu saldo
    Sistema->>Responsavel: notificação — task cancelada
```
