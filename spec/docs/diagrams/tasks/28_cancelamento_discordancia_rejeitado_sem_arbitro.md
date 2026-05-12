# Cenário 28 — Criador discorda → opta por cancelar → Responsável rejeita → Em Conflito (sem árbitro)

Criador quer cancelar. Responsável rejeita e registra o motivo. Sem árbitro: Criador tem a palavra final — pode insistir no cancelamento ou recuar e aceitar a conclusão.

```mermaid
sequenceDiagram
    participant Criador
    participant Sistema
    participant Responsavel as Responsável

    Note over Sistema: estado: Aguardando Validação (sem árbitro definido)

    Sistema->>Criador: notificação — Responsável marcou como concluída, aguardando validação
    Criador->>Sistema: discorda da conclusão

    Sistema->>Criador: escolha: enviar correções ou cancelar a task?
    Criador->>Sistema: opta por cancelar (informa motivo do cancelamento)

    Sistema->>Responsavel: notificação — Criador solicitou cancelamento, motivo: [motivo], você aceita ou entra em conflito?
    Responsavel->>Sistema: entra em conflito
    Responsavel->>Sistema: informa motivo da discordância com o cancelamento

    Note over Sistema: estado: Em Conflito (sem árbitro — Criador tem a palavra final)

    Sistema->>Criador: notificação — Responsável rejeitou o cancelamento, motivo registrado, você decide

    alt Criador insiste no cancelamento
        Criador->>Sistema: confirma o cancelamento
        Note over Sistema: estado: Cancelada
        Sistema-->>Criador: HC devolvidas ao saldo do Criador
        Sistema->>Criador: notificação — HC creditadas ao seu saldo
        Sistema->>Responsavel: notificação — task cancelada pelo Criador
    else Criador recua e aceita a conclusão
        Criador->>Sistema: aceita a conclusão do Responsável
        Note over Sistema: estado: Concluída
        Sistema-->>Responsavel: HC transferidas ao saldo do Responsável
        Sistema->>Responsavel: notificação — HC creditadas ao seu saldo
    end
```
