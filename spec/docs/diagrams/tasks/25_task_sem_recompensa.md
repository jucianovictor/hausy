# Cenário 25 — Task sem recompensa (gestão pura)

Task criada sem nenhuma recompensa. Fluxo completo sem movimentação econômica.

```mermaid
sequenceDiagram
    participant Criador
    participant Sistema
    participant Responsavel as Responsável

    Criador->>Sistema: cria task direta (sem recompensa)

    Note over Sistema: estado: Aguardando Aceite
    Note over Sistema: nenhuma HC reservada

    Sistema->>Responsavel: notificação — nova task aguardando aceite
    Responsavel->>Sistema: aceita a task

    Note over Sistema: estado: Em Andamento

    Responsavel->>Sistema: marca como concluída

    Note over Sistema: estado: Aguardando Validação

    Sistema->>Criador: notificação — aguardando validação
    Criador->>Sistema: valida a conclusão

    Note over Sistema: estado: Concluída
    Note over Sistema: nenhuma movimentação econômica
```
