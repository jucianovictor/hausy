# Cenário 17 — Conclusão tardia rejeitada automaticamente

Deadline expira. Criador não estende o prazo. Responsável tenta marcar como concluída após expiração. Sistema rejeita automaticamente.

```mermaid
sequenceDiagram
    participant Criador
    participant Sistema
    participant Responsavel as Responsável

    Note over Sistema: estado: Em Andamento

    Note over Sistema: deadline passa sem conclusão

    Sistema->>Criador: notificação — prazo expirado, cancelar ou estender?

    Note over Sistema: estado: Prazo Expirado
    Note over Sistema: Criador não estende o prazo

    Responsavel->>Sistema: tenta marcar como concluída
    Sistema-->>Responsavel: marcação rejeitada — prazo não foi estendido pelo Criador

    Note over Sistema: estado: Prazo Expirado (inalterado)

    Note over Criador,Sistema: Criador ainda pode cancelar ou estender
```
