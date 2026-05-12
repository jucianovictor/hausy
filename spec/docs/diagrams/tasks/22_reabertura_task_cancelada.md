# Cenário 22 — Reabertura de task cancelada

Task cancelada em qualquer etapa. Criador reabre, redefine prazo de aceite e deadline. Decide se re-reserva HC.

```mermaid
sequenceDiagram
    participant Criador
    participant Sistema
    participant Responsavel as Responsável

    Note over Sistema: estado: Cancelada

    Criador->>Sistema: reabre a task
    Sistema->>Criador: solicita novo prazo de aceite e novo deadline (obrigatórios)
    Criador->>Sistema: define novo prazo de aceite e novo deadline
    Criador->>Sistema: decide re-reservar HC (opcional)
    Sistema-->>Criador: HC reservadas do saldo (se optou por re-reservar)

    Note over Sistema: estado: Aguardando Aceite

    Sistema->>Responsavel: notificação — task reaberta, aguardando aceite
    Responsavel->>Sistema: aceita a task

    Note over Sistema: estado: Em Andamento
```
