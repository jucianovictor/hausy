# Modelo de Espaços, Perfis e Acessos

## Isolamento entre Espaços

```mermaid
flowchart LR
    subgraph EA["Espaço: Minha Casa"]
        direction TB
        UA1([Victor]) -->|perfil: Owner| PA1[Owner]
        UB1([Ana]) -->|perfil: Família| PB1[Família]
        UC1([João]) -->|perfil: Visitante| PC1[Visitante]

        PA1 --> Ac1["Tarefas ✓<br/>Recompensas ✓<br/>RewardBank ✓"]
        PB1 --> Ac2["Tarefas ✓<br/>Recompensas ✓"]
        PC1 --> Ac3["Tarefas ✓<br/>Recompensas — oculto"]
    end

    subgraph EB["Espaço: República"]
        direction TB
        UA2([Victor]) -->|perfil: Visitante| PA2[Visitante]
        UD2([Maria]) -->|perfil: Owner| PB2[Owner]

        PA2 --> Ac4["Tarefas ✓<br/>Recompensas — oculto"]
        PB2 --> Ac5["Tarefas ✓<br/>Recompensas ✓<br/>RewardBank ✓"]
    end

    Note["Victor é Owner em Minha Casa<br/>e Visitante na República.<br/>Os dados dos espaços nunca se misturam."]
    style Note fill:#f9f9f9,stroke:#ccc,color:#555
```

## Hierarquia Owner

```mermaid
flowchart TD
    O1([Owner A]) -->|pode promover a Owner| O2([Owner B])
    O1 -.->|imunidade mútua| O2
    O2 -.->|imunidade mútua| O1

    O1 -->|gerencia| P1[Perfis customizados]
    O2 -->|gerencia| P1

    P1 --> U1([Membro 1])
    P1 --> U2([Membro 2])

    note1["Remover Owner:<br/>apenas pelo próprio Owner<br/>(autodemoção ou saída do Espaço)"]
    style note1 fill:#fff3cd,stroke:#ffc107,color:#333
```

## Modelo de Acessos

```mermaid
flowchart LR
    subgraph Modulos["Módulos (agrupamentos de UX)"]
        M1[Tarefas]
        M2[Recompensas]
        M3[Estoque]
        M4[Lista de Compras]
    end

    subgraph Acessos["Acessos individuais"]
        A1[ver tarefas]
        A2[criar task pública]
        A3[criar task direta]
        A4[ver recompensas]
        A5[clamar recompensa]
        A6[ver estoque]
        A7[editar estoque]
    end

    M1 -.->|agrupa| A1
    M1 -.->|agrupa| A2
    M1 -.->|agrupa| A3
    M2 -.->|agrupa| A4
    M2 -.->|agrupa| A5
    M3 -.->|agrupa| A6
    M3 -.->|agrupa| A7

    Perfil[Perfil customizado] -->|recebe N acessos| A1
    Perfil --> A2
    Perfil --> A4

    note2["Módulos não existem no modelo de dados.<br/>São apenas atalhos na UX para<br/>atribuir vários acessos de uma vez."]
    style note2 fill:#e8f4f8,stroke:#bee5eb,color:#333
```
