# Cenário 26 — Task com recompensa em texto livre

Task criada com recompensa textual (ex: "Pizza em família"). Sem movimentação de HC. Conclusão depende de acordo de honra.

```mermaid
sequenceDiagram
    participant Criador
    participant Sistema
    participant Responsavel as Responsável
    participant Arbitro as Árbitro

    Criador->>Sistema: cria task direta (recompensa: "Pizza em família", com árbitro)

    Note over Sistema: estado: Aguardando Aceite
    Note over Sistema: nenhuma HC reservada

    Responsavel->>Sistema: visualiza condições (recompensa textual + árbitro)
    Responsavel->>Sistema: aceita a task

    Note over Sistema: estado: Em Andamento

    Responsavel->>Sistema: marca como concluída

    Note over Sistema: estado: Aguardando Validação

    Criador->>Sistema: discorda da conclusão

    Note over Sistema: estado: Em Conflito → Em Arbitragem

    Arbitro->>Sistema: decide a favor do Responsável
    Sistema->>Sistema: marca task como Concluída

    Note over Sistema: estado: Concluída
    Note over Sistema: recompensa = acordo de honra, sem enforcement técnico
    Note over Sistema: nenhuma movimentação econômica
```
