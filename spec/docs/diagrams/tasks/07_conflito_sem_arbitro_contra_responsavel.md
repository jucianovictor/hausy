# Cenário 07 — Criador discorda → envia correções → Responsável rejeita → Em Conflito → Criador aceita a conclusão (sem árbitro)

Criador envia correções. Responsável rejeita e registra o motivo. Sem árbitro: Criador tem a palavra final e aceita a conclusão. Correções ficam apenas no histórico da task.

```mermaid
sequenceDiagram
    participant Criador
    participant Sistema
    participant Responsavel as Responsável

    Note over Sistema: estado: Aguardando Validação (sem árbitro definido)

    Sistema->>Criador: notificação — Responsável marcou como concluída, aguardando validação
    Criador->>Sistema: discorda da conclusão

    Sistema->>Criador: escolha: enviar correções ou cancelar a task?
    Criador->>Sistema: opta por enviar correções

    Sistema->>Responsavel: notificação — Criador enviou correções, aceita ou recusa?
    Responsavel->>Sistema: recusa as correções
    Responsavel->>Sistema: informa motivo da discordância

    Note over Sistema: estado: Em Conflito (sem árbitro — Criador tem a palavra final)

    Sistema->>Criador: notificação — Responsável recusou as correções, motivo registrado, você decide
    Criador->>Sistema: aceita a conclusão do Responsável

    Note over Sistema: estado: Concluída

    Sistema-->>Responsavel: HC transferidas ao saldo do Responsável
    Sistema->>Responsavel: notificação — HC creditadas ao seu saldo
    Sistema->>Responsavel: notificação — Criador aceitou a conclusão
    Note over Sistema: tentativa de correções fica registrada no histórico da task
```
