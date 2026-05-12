# Diagrama de Entidades — Hausy

```mermaid
erDiagram
    ESPACO {
        uuid id PK
        string nome
        timestamp created_at
    }
    USUARIO {
        uuid id PK
        string nome
        string email
        boolean ativo
    }
    PERFIL {
        uuid id PK
        uuid espaco_id FK
        string nome
        boolean is_owner
    }
    ACESSO {
        uuid id PK
        string nome
        string modulo
    }
    PERFIL_ACESSO {
        uuid perfil_id FK
        uuid acesso_id FK
    }
    MEMBRO {
        uuid usuario_id FK
        uuid espaco_id FK
        uuid perfil_id FK
    }
    TASK {
        uuid id PK
        uuid espaco_id FK
        uuid criador_id FK
        uuid responsavel_id FK
        uuid task_pai_id FK
        string titulo
        string estado
        string recompensa_tipo
        bigint recompensa_hc
        string recompensa_texto
        timestamp prazo_aceite
        timestamp prazo_conclusao
    }
    TASK_ARBITRO {
        uuid task_id FK
        uuid usuario_id FK
    }
    REWARD_BANK {
        uuid id PK
        uuid espaco_id FK
        bigint saldo_hc
    }
    CATALOGO_ITEM {
        uuid id PK
        uuid espaco_id FK
        uuid owner_autor_id FK
        string nome
        bigint valor_hc
        boolean ativo
        timestamp created_at
    }
    SALDO_USUARIO {
        uuid usuario_id FK
        uuid espaco_id FK
        bigint saldo_hc
    }
    CAMBIO_HISTORICO {
        uuid id PK
        uuid espaco_id FK
        uuid owner_id FK
        decimal taxa
        string moeda
        timestamp created_at
    }

    ESPACO ||--o{ PERFIL : "define perfis"
    ESPACO ||--o{ MEMBRO : "tem membros"
    ESPACO ||--|| REWARD_BANK : "possui"
    ESPACO ||--o{ CATALOGO_ITEM : "catálogo"
    ESPACO ||--o{ CAMBIO_HISTORICO : "histórico de câmbio"
    ESPACO ||--o{ TASK : "contém"
    USUARIO ||--o{ MEMBRO : "participa como"
    PERFIL ||--o{ MEMBRO : "atribuído via"
    PERFIL ||--o{ PERFIL_ACESSO : "tem"
    ACESSO ||--o{ PERFIL_ACESSO : "concedido a"
    TASK ||--o{ TASK : "sub-tasks (pai)"
    TASK ||--o{ TASK_ARBITRO : "árbitros"
    USUARIO ||--o{ TASK_ARBITRO : "arbitra"
    USUARIO ||--o{ SALDO_USUARIO : "saldo por espaço"
    ESPACO ||--o{ SALDO_USUARIO : "agrupa saldos"
```
