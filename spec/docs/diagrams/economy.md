# Economia HausyCoin

## Fluxo Completo

```mermaid
flowchart TD
    Owner([Owner]) -->|emite HC| RB[("RewardBank<br/>do Espaço")]

    RB -->|task pública com recompensa| TPublica["Task Pública<br/>HC reservadas"]
    SaldoCriador["Saldo do Criador"] -->|task direta com recompensa| TDireta["Task Direta<br/>HC reservadas"]

    TPublica -->|qualquer membro aceita e conclui| Transferencia1{Validação}
    TDireta -->|responsável aceita e conclui| Transferencia2{Validação}

    Transferencia1 -->|aprovada| SaldoResp1["Saldo do Responsável"]
    Transferencia1 -->|conflito ou cancelamento| RB

    Transferencia2 -->|aprovada| SaldoResp2["Saldo do Responsável"]
    Transferencia2 -->|conflito ou cancelamento| SaldoCriador

    SaldoResp1 --> Usa{"O que fazer<br/>com as HC?"}
    SaldoResp2 --> Usa

    Usa -->|resgata item do catálogo| Burn["HC destruídas<br/>(Burn)"]
    Usa -->|cria task para outro usuário| SaldoCriador

    Burn -.->|recompensa materializada| MundoReal["Mundo Real<br/>sorvete · passeio · pizza..."]

    style Burn fill:#ff6b6b,color:#fff
    style RB fill:#4ecdc4,color:#fff
    style MundoReal fill:#95e1d3,color:#333
```

## Regras Importantes

- **Emissão:** apenas Owner pode emitir HC, sempre para o RewardBank
- **Reserva:** ao criar task com recompensa em HC, o valor é bloqueado imediatamente
- **Saldo pessoal:** acumulado exclusivamente sendo *responsável* de tasks concluídas
- **Burn:** ao resgatar do catálogo, HC são destruídas — higiene contábil
- **Câmbio:** qualquer Owner pode alterar a qualquer momento; todo saldo e reservas são revalorizados automaticamente
- **Histórico de câmbio:** event sourcing — cada alteração registra timestamp e Owner autor

## Regras de Câmbio

```mermaid
sequenceDiagram
    participant O as Owner
    participant S as Sistema
    participant H as Histórico (Event Log)

    O->>S: altera taxa de conversão
    S->>H: insere novo registro (taxa, timestamp, owner_id)
    S->>S: revaloriza saldos dos usuários
    S->>S: revaloriza saldo do RewardBank
    S->>S: revaloriza HC reservadas em tasks pendentes
    S-->>O: confirmação com resumo do impacto
```
