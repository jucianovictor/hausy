# Cenário 12 — Devolução classificada como saída acordada + reabertura

Responsável devolve a task. Criador classifica como saída acordada (sem impacto na reputação) e reabre para novo responsável.

```mermaid
sequenceDiagram
    participant Criador
    participant Sistema
    participant Responsavel as Responsável
    participant NovoResponsavel as Novo Responsável

    Note over Sistema: estado: Em Andamento

    Responsavel->>Sistema: devolve a task
    Sistema->>Criador: notificação — task devolvida, aguardando decisão do Criador para saber se será um devolução que causará impacto na reputação (prazo: 48h)
    Sistema->>Responsavel: notificação — devolução registrada

    Note over Sistema: estado: Devolvida

    Criador->>Sistema: classifica como saída acordada (sem impacto na reputação)
    Criador->>Sistema: reabre a task — redefine prazo de aceite
    Sistema-->>Criador: HC continuam reservadas

    Note over Sistema: estado: Aguardando Aceite

    Sistema->>NovoResponsavel: notificação — nova task aguardando aceite
    NovoResponsavel->>Sistema: aceita a task

    Note over Sistema: estado: Em Andamento
```
