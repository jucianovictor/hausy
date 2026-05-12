# Cenário 02 — Task pública, fluxo feliz (Owner via RewardBank)

Owner cria task pública com recompensa debitada do RewardBank. Membro do Espaço pega a task, conclui. Owner valida.

```mermaid
sequenceDiagram
    participant Owner
    participant Sistema
    participant Membro

    Owner->>Sistema: cria task pública via RewardBank (recompensa: 100 HC, prazo aceite: 3d, deadline: 10d)
    Sistema-->>Owner: 100 HC reservadas no RewardBank

    Note over Sistema: estado: Aguardando Aceite (sem Responsável)

    Membro->>Sistema: visualiza task pública disponível
    Membro->>Sistema: pega a task (aceita)
    Sistema->>Membro: task entra no Kanban/Calendário
    Sistema->>Owner: notificação — task aceita por Membro

    Note over Sistema: estado: Em Andamento

    Membro->>Sistema: marca como concluída

    Note over Sistema: estado: Aguardando Validação

    Sistema->>Owner: notificação — aguardando validação (prazo: 48h)
    Owner->>Sistema: valida a conclusão

    Note over Sistema: estado: Concluída

    Sistema-->>Membro: 100 HC transferidas do RewardBank ao saldo do Membro
    Sistema->>Membro: notificação — 100 HC creditadas ao seu saldo
```
