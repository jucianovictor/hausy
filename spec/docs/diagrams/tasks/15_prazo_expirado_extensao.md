# Cenário 15 — Prazo expirado, Criador estende e Responsável conclui

Deadline passa sem conclusão. Sistema notifica Criador. Criador estende o prazo. Responsável conclui dentro do novo prazo.

```mermaid
sequenceDiagram
    participant Criador
    participant Sistema
    participant Responsavel as Responsável

    Note over Sistema: estado: Em Andamento

    Note over Sistema: deadline passa sem conclusão

    Sistema->>Sistema: deadline expira
    Sistema->>Criador: notificação — prazo expirado, cancelar ou estender?

    Note over Sistema: estado: Prazo Expirado

    Criador->>Sistema: estende o prazo (novo deadline definido)
    Sistema->>Responsavel: notificação — prazo estendido pelo Criador

    Note over Sistema: estado: Em Andamento

    Responsavel->>Sistema: marca como concluída dentro do novo prazo

    Note over Sistema: estado: Aguardando Validação

    Sistema->>Criador: notificação — aguardando validação
    Criador->>Sistema: valida a conclusão

    Note over Sistema: estado: Concluída

    Sistema-->>Responsavel: HC transferidas ao saldo do Responsável
    Sistema->>Responsavel: notificação — HC creditadas ao seu saldo
```
