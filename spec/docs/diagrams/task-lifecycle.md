# Ciclo de Vida da Task

## Estados

| Estado | Descrição |
|--------|-----------|
| **Aguardando Aceite** | Task criada, aguardando o responsável aceitar |
| **Em Andamento** | Aceita, em progresso |
| **Prazo Expirado** | Deadline passou — criador deve cancelar ou estender |
| **Aguardando Validação** | Responsável marcou como concluída; auto-valida em 48h sem resposta |
| **Em Conflito** | Criador discordou da conclusão |
| **Em Arbitragem** | Árbitro analisando o conflito |
| **Devolvida** | Responsável devolveu a task — criador decide reabrir ou cancelar; auto-cancela em 48h sem resposta (saída acordada) |
| **Concluída** | Estado final positivo |
| **Cancelada** | Cancelada em qualquer etapa — criador pode reabrir |

## Diagrama

```mermaid
stateDiagram-v2
    state "Aguardando Aceite" as AguardandoAceite
    state "Em Andamento" as EmAndamento
    state "Prazo Expirado" as PrazoExpirado
    state "Aguardando Validação" as AguardandoValidacao
    state "Em Conflito" as EmConflito
    state "Em Arbitragem" as EmArbitragem
    state "Devolvida" as Devolvida
    state "Concluída" as Concluida
    state "Cancelada" as Cancelada

    [*] --> AguardandoAceite : task criada

    AguardandoAceite --> EmAndamento : responsável aceita
    AguardandoAceite --> Cancelada : prazo de aceite expira — HC devolvidas ao criador

    EmAndamento --> AguardandoValidacao : responsável marca como concluída
    EmAndamento --> PrazoExpirado : deadline expira sem conclusão
    EmAndamento --> Devolvida : responsável devolve
    EmAndamento --> Cancelada : criador cancela (sem árbitro: livre / com árbitro: requer autorização)

    Devolvida --> AguardandoAceite : criador reabre — novo prazo de aceite
    Devolvida --> Cancelada : criador cancela — HC devolvidas
    Devolvida --> Cancelada : 48h sem resposta — saída acordada, HC devolvidas

    Cancelada --> AguardandoAceite : criador reabre

    PrazoExpirado --> EmAndamento : criador estende prazo
    PrazoExpirado --> Cancelada : criador cancela ou auto-cancel após 48h

    AguardandoValidacao --> Concluida : criador valida
    AguardandoValidacao --> Concluida : auto-valida após 48h sem resposta
    AguardandoValidacao --> EmConflito : criador discorda

    EmConflito --> EmArbitragem : árbitro definido na task
    EmConflito --> Concluida : sem árbitro — criador decide a favor
    EmConflito --> EmAndamento : sem árbitro — criador decide contra

    EmArbitragem --> Concluida : árbitro decide a favor — HC transferidas ao responsável
    EmArbitragem --> EmAndamento : árbitro decide contra — HC devolvidas ao criador

    Concluida --> [*]
    Cancelada --> [*]
```

## Mapeamento Kanban

| Coluna Kanban | Estados                                              |
| ------------- | ---------------------------------------------------- |
| A Fazer       | Aguardando Aceite                                    |
| Em Andamento  | Em Andamento · Prazo Expirado · Aguardando Validação |
| Atenção       | Em Conflito · Em Arbitragem · Devolvida              |
| Concluída     | Concluída                                            |
| Cancelada     | Cancelada                                            |
|               |                                                      |
