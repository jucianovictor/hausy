# Cenário 11 — Substituição de árbitro sem elegíveis disponíveis

Árbitro não decide no prazo. Sistema tenta eleger novo árbitro, mas não há membros elegíveis. Criador assume a decisão final.

```mermaid
sequenceDiagram
    participant Criador
    participant Sistema
    participant Responsavel as Responsável
    participant Arbitro as Árbitro original

    Note over Sistema: estado: Em Arbitragem

    Sistema->>Arbitro: notificação — conflito aberto, prazo: 72h

    Note over Sistema: 72h se passam sem decisão

    Sistema->>Sistema: tenta eleger novo árbitro aleatório
    Sistema->>Sistema: nenhum membro elegível encontrado (todos são Criador ou Responsável, ou estão desativados)
    Sistema->>Criador: notificação — sem árbitros elegíveis, você tem a decisão final

    Note over Sistema: estado: Em Conflito (Criador decide)

    Criador->>Sistema: decide a favor do Responsável

    Note over Sistema: estado: Concluída

    Sistema-->>Responsavel: HC transferidas ao saldo do Responsável
    Sistema->>Responsavel: notificação — HC creditadas ao seu saldo
```
