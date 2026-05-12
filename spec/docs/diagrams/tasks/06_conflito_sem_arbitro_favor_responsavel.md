# Cenário 06 — Criador discorda → envia correções → Responsável aceita → conclui

Criador discorda da conclusão e opta por enviar correções. Responsável aceita fazer os ajustes. Task volta a Em Andamento (prazo estendido se necessário). Responsável reconclui e Criador valida.

```mermaid
sequenceDiagram
    participant Criador
    participant Sistema
    participant Responsavel as Responsável

    Note over Sistema: estado: Aguardando Validação

    Sistema->>Criador: notificação — Responsável marcou como concluída, aguardando validação
    Criador->>Sistema: discorda da conclusão

    Sistema->>Criador: escolha: enviar correções ao Responsável ou cancelar a task?
    Criador->>Sistema: opta por enviar correções (sistema estende prazo automaticamente se deadline passou)

    Sistema->>Responsavel: notificação — Criador discordou e enviou correções, aceita fazer os ajustes?

    Note over Sistema: Responsável visualiza as correções solicitadas

    Responsavel->>Sistema: aceita fazer as correções

    Note over Sistema: estado: Em Andamento (prazo estendido se necessário)

    Sistema->>Criador: notificação — Responsável aceitou as correções
    Responsavel->>Sistema: realiza ajustes e marca como concluída novamente

    Note over Sistema: estado: Aguardando Validação

    Sistema->>Criador: notificação — aguardando validação
    Criador->>Sistema: valida a conclusão

    Note over Sistema: estado: Concluída

    Sistema-->>Responsavel: HC transferidas ao saldo do Responsável
    Sistema->>Responsavel: notificação — HC creditadas ao seu saldo
```
