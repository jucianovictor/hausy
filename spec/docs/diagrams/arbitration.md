# Fluxo de Arbitragem e Resolução de Conflitos

```mermaid
flowchart TD
    Resp([Responsável]) -->|marca como concluída| AV[Aguardando Validação]

    AV -->|48h sem resposta| AutoVal["Auto-validação<br/>Concluída — HC transferidas"]
    AV -->|criador confirma| Concluida1["Concluída<br/>HC transferidas"]
    AV -->|criador discorda| EC[Em Conflito]

    EC --> TemArbitro{Task tem árbitro?}

    TemArbitro -->|Não| CriadorFinal["Criador tem<br/>a palavra final"]
    CriadorFinal -->|a favor do responsável| Concluida2["Concluída<br/>HC transferidas ao responsável"]
    CriadorFinal -->|contra o responsável| Andamento1["Em Andamento<br/>HC devolvidas ao criador"]

    TemArbitro -->|Sim| EA[Em Arbitragem]
    EA --> PrazoArbitro{"Árbitro decidiu<br/>dentro do prazo?"}

    PrazoArbitro -->|Sim| VotoArbitro{"Votação<br/>majoritária"}
    PrazoArbitro -->|Não — prazo esgotado| Sub["Novo árbitro eleito<br/>aleatoriamente<br/>sem direito de recusa"]
    Sub --> VotoArbitro

    VotoArbitro -->|a favor do responsável| Concluida3["Concluída<br/>HC transferidas ao responsável"]
    VotoArbitro -->|contra o responsável| Andamento2["Em Andamento<br/>HC devolvidas ao criador"]

    style AutoVal fill:#95e1d3
    style Concluida1 fill:#95e1d3
    style Concluida2 fill:#95e1d3
    style Concluida3 fill:#95e1d3
    style Andamento1 fill:#ffd93d
    style Andamento2 fill:#ffd93d
    style EC fill:#ff6b6b,color:#fff
    style EA fill:#ff8c42
```

## Elegibilidade para Árbitro Aleatório

Quando o árbitro original não decide dentro do prazo, o sistema elege um substituto aleatório entre usuários que:

- Não são o criador da task
- Não são o responsável da task
- Têm acesso ao módulo de Tarefas
- Não estão desativados no Espaço

Se não houver usuários elegíveis, o criador assume a decisão final.

## Cancelamento durante conflito

```mermaid
flowchart LR
    EmArbitragem[Em Arbitragem] -->|ninguém pode cancelar| Bloqueado["Cancelamento bloqueado<br/>até decisão do árbitro"]
```

## Cancelamento pelo Criador — Regras por Contexto

| Situação | Pode cancelar? |
|----------|---------------|
| Sem árbitro, task em andamento | Sim, livremente |
| Com árbitro, task em andamento | Somente com autorização do árbitro |
| Prazo expirado (task não concluída), com árbitro | Sim, sem precisar do árbitro |
| Task em arbitragem | Não — aguarda decisão |
| Extensão de prazo | Sempre livre, sem autorização |
