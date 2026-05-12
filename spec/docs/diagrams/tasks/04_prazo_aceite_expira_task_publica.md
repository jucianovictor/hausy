# Cenário 04 — Prazo de aceite expira (task pública)

Owner cria task pública. Nenhum membro pega antes da data de expiração. Sistema cancela e devolve HC ao RewardBank.

```mermaid
sequenceDiagram
    participant Owner
    participant Sistema
    participant Membros

    Owner->>Sistema: cria task pública (recompensa: 80 HC, prazo aceite/expiração: 2d)
    Sistema-->>Owner: 80 HC reservadas no RewardBank

    Note over Sistema: estado: Aguardando Aceite

    Sistema->>Membros: task visível para todos do Espaço

    Note over Sistema: data de expiração do aceite passa sem que ninguém pegue

    Sistema->>Sistema: cancela a task automaticamente
    Sistema-->>Owner: 80 HC devolvidas ao RewardBank
    Sistema->>Owner: notificação — task expirou sem responsável

    Note over Sistema: estado: Cancelada
```
