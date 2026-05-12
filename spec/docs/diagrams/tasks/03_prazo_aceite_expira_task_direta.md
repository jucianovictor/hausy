# Cenário 03 — Prazo de aceite expira (task direta)

Criador envia task direta. Responsável não responde dentro do prazo de aceite. Sistema cancela automaticamente e devolve HC.

```mermaid
sequenceDiagram
    participant Criador
    participant Sistema
    participant Responsavel as Responsável

    Criador->>Sistema: cria task direta (recompensa: 50 HC, prazo aceite: 24h)
    Sistema-->>Criador: HC reservadas do saldo do Criador
    Sistema->>Responsavel: notificação — nova task aguardando aceite

    Note over Sistema: estado: Aguardando Aceite

    Sistema->>Responsavel: lembrete — prazo de aceite se aproximando

    Note over Sistema: prazo de aceite expira sem resposta

    Sistema->>Sistema: cancela a task automaticamente
    Sistema-->>Criador: 50 HC devolvidas ao saldo do Criador
    Sistema->>Criador: notificação — 50 HC creditadas ao seu saldo
    Sistema->>Criador: notificação — task cancelada por timeout de aceite
    Sistema->>Responsavel: notificação — task cancelada

    Note over Sistema: estado: Cancelada
```
