# Cenário 23 — Task pública com filtro de reputação

Criador define filtro mínimo de reputação ao criar task pública. Membro abaixo do mínimo não pode pegar. Membro elegível pega normalmente.

```mermaid
sequenceDiagram
    participant Criador
    participant Sistema
    participant MembroA as Membro A (reputação: 40%)
    participant MembroB as Membro B (reputação: 80%)

    Criador->>Sistema: cria task pública (filtro mínimo: 70% de conclusão)

    Note over Sistema: estado: Aguardando Aceite

    MembroA->>Sistema: tenta pegar a task
    Sistema-->>MembroA: bloqueado — reputação abaixo do mínimo exigido (40% < 70%)

    MembroB->>Sistema: tenta pegar a task
    Sistema->>MembroB: elegível — aceite confirmado
    Sistema->>Criador: notificação — task aceita por Membro B

    Note over Sistema: estado: Em Andamento (Responsável: Membro B)
```
