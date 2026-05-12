# **Brief — Hausy**

## **Visão Geral**

Hausy é um app de gestão doméstica que tem como objetivo tirar o peso mental das tarefas de casa, centralizando organização, compras, estoque e responsabilidades num só lugar — para toda a família ou grupo de moradores.

---

## **Problema**

Gerenciar uma casa envolve muitas responsabilidades distribuídas entre várias pessoas. Sem um sistema claro, tarefas se perdem, compras são esquecidas, o estoque fica descontrolado e a divisão de responsabilidades gera conflito ou sobrecarga em uma única pessoa.

---

## **Estrutura Central**

### **Espaço (Casa)**
- A unidade principal do Hausy é o **Espaço**
- Um usuário pode **criar** um Espaço (torna-se Owner) e ser **convidado** para outros
- Exemplos: "Minha Casa", "Casa de Verão", "República"
- Os dados de cada Espaço são **completamente isolados** entre si — tarefas, estoque, listas e membros não se misturam
- **Soft delete global:** usuários nunca são excluídos do sistema — apenas desativados; o mesmo princípio se aplica a outros registros sensíveis (perfis, itens do catálogo, etc.)

### **Owner (Dono da Casa)**
- **Owner é um perfil nativo do sistema** — não é um perfil customizado
- Quem cria o Espaço recebe automaticamente o perfil **Owner**
- Pode existir **mais de um Owner** por Espaço — um Owner pode conceder o perfil Owner a outro membro
- Owners têm **imunidade mútua**: nenhum Owner pode editar, rebaixar ou excluir outro Owner
- Um Owner só pode ser removido se ele mesmo sair ou transferir/revogar seu próprio perfil
- Isso evita "golpes digitais" (ex: filho excluindo o perfil do pai)

### **Perfis (Roles)**
- Dentro de cada Espaço, o **Owner** cria perfis customizados
- Cada usuário tem **exatamente 1 perfil por Espaço** — não é global
  - O mesmo usuário pode ser "Owner" na sua casa e "Visitante" na república
- Cada perfil tem **N acessos** (permissões individuais)
- **Módulos** são apenas agrupamentos de acessos para facilitar a UX — sem impacto no modelo de dados
  - Ao criar/editar um perfil, o Owner pode adicionar todos os acessos de um módulo de uma vez ou selecionar individualmente
- Acessos sem permissão ficam **ocultos** na interface (não apenas desabilitados)
- Atribuição direta de acessos ao usuário (bypassing perfil) **não é suportada** — evita permission sprawl e mantém auditoria simples

**Exemplo:**
| Perfil | Acesso: Tarefas | Acesso: Recompensas |
|--------|----------------|---------------------|
| Owner | ✅ | ✅ |
| Família | ✅ | ✅ |
| Visitante | ✅ | ❌ (oculto) |

> O visitante limpa o quarto porque é um combinado — mas não acumula moedas no sistema da família.

---

## **Público-Alvo**

- Famílias
- Casais
- Repúblicas / Casas compartilhadas

---

## **Funcionalidades**

### **Usuários e Colaboração**
- Múltiplos usuários por Espaço
- Um usuário pode delegar tarefas para outros usuários
- Cada task tem **exatamente 1 Responsável após o aceite** — tasks públicas iniciam sem Responsável até alguém aceitá-las

**Como o responsável recebe uma task:**
Há dois caminhos:
1. **Task pública** — criada pelo Owner via RewardBank ou por qualquer usuário com acesso "criar task pública"; qualquer membro do Espaço pode pegar; tasks públicas iniciam sem Responsável até alguém aceitá-la
2. **Task enviada por outro usuário** — o criador envia diretamente ao responsável

Em ambos os casos, a task já exibe **todas as condições antes do aceite**: recompensa (se houver — HausyCoins ou texto livre), prazo, árbitro (se houver) e quem é. O responsável aceita o pacote inteiro ou recusa/ignora — não há negociação pós-aceite.

**Gatilho do Aceite:**
- A tarefa só entra no Kanban/Calendário do usuário após ele clicar em **Aceitar**
- Evita sobrecarga imposta e gera compromisso real
- O criador define um **prazo para aceite** (campo obrigatório) — se expirar sem resposta, a task é cancelada e as HausyCoins reservadas (se houver) são devolvidas ao criador automaticamente

_(Evolução futura: enviar a task para múltiplos usuários simultaneamente — a task fica para quem aceitar primeiro)_

**Ciclo de vida e cancelamento:**
- Toda task tem um **prazo de conclusão**
- Ao expirar o prazo sem conclusão, o sistema notifica o criador automaticamente perguntando se deseja **cancelar** ou **estender o prazo**
- Se o criador não responder dentro de um segundo prazo configurável pelo Owner (default: 48h), a task é **auto-cancelada** e as HausyCoins reservadas (se houver) são devolvidas ao criador — o auto-cancel é **incondicional**, independente de haver árbitro (o árbitro só intervém em conflitos de conclusão, não em tarefas não concluídas)
- Se o responsável ainda não marcou como concluída: o criador pode marcar manualmente como **não concluída**, equivalendo a um cancelamento — sujeito às mesmas regras de cancelamento (sem árbitro: livre; com árbitro: requer autorização do árbitro)
- Se o responsável já marcou como concluída e o criador discorda: isso inicia um **conflito** — resolvido pelo árbitro (se houver) ou pelo criador (se não houver)
- Se cancelada: HausyCoins reservadas (se houver) são **devolvidas ao criador**

**Conclusão tardia:**
- Se o responsável marcar como concluída após o prazo expirado:
  - Se o criador **estendeu o prazo**: a conclusão é válida e segue o fluxo normal
  - Se o criador **não estendeu**: a marcação é rejeitada automaticamente pelo sistema

**Cancelamento pelo criador — regras:**
- **Sem árbitro:** o criador pode cancelar a task **a qualquer momento**
- **Com árbitro:** o criador **não pode cancelar livremente** — fluxo: criador solicita cancelamento → árbitro recebe notificação → árbitro aprova ou rejeita; se aprovado, task é cancelada; se rejeitado, continua normalmente; exceção: se o prazo expirou e a task ainda não foi concluída, o criador pode cancelar sem precisar do árbitro
- **Extensão de prazo:** sempre livre — o criador pode estender a qualquer momento, sem necessidade de autorização do árbitro
- **Durante arbitragem:** ninguém pode cancelar a task — a decisão do árbitro deve ser aguardada

**Prazo e substituição do árbitro:**
- O Owner configura o **prazo máximo para decisão do árbitro** nas configurações do Espaço (default: 72h)
- Se o árbitro não decidir dentro do prazo, um novo árbitro é **eleito aleatoriamente** entre os usuários elegíveis — imposto automaticamente, sem direito de recusa pelo responsável (o responsável aceitou as condições gerais da task, incluindo esse mecanismo de substituição)
- **Critérios de elegibilidade para árbitro aleatório:** não ser criador nem responsável da task + ter acesso ao módulo de Tarefas + **não estar desativado** no Espaço (usuários são desativados, não excluídos)
- Se não houver mais usuários elegíveis (todos já são criador ou responsável da task), o **criador tem a decisão final**

_(Evolução futura: punição monetária para árbitro que não cumprir o prazo + comissão para árbitros — para ser justo, os dois andam juntos)_

**Reputação:**
- Cada usuário possui estatísticas públicas visíveis por outros membros do Espaço
- **Reputação do responsável:** porcentagem de tasks concluídas como responsável — índice principal por enquanto
  _(Evolução futura: múltiplos índices, como % de conflitos gerados)_
- **Reputação do criador:** estatísticas como número de tasks canceladas sem árbitro, taxa de conclusão, histórico de conflitos — visíveis pelo responsável ao visualizar a task antes de aceitar; cria responsabilidade natural sem regras técnicas de punição
- **Tasks diretas:** o criador pode consultar a reputação do responsável no momento de escolher para quem enviar a task
- **Tasks públicas:** ao criar, o criador pode definir um **filtro mínimo de reputação** (% de conclusão) — apenas usuários que atendam ao critério podem pegar a task; se nenhum filtro for definido, qualquer membro pode pegar

**Devolução e Abandono pelo Responsável:**
- Após aceitar uma task, o responsável pode devolvê-la a qualquer momento, sem autorização do criador ou árbitro
- Ao devolver, criador e responsável são notificados; a task entra no estado **Devolvida**
- O criador classifica a devolução:
  - **Saída acordada:** sem impacto na reputação do responsável
  - **Abandono:** impacta negativamente a reputação do responsável
- O criador decide o destino da task:
  - **Reabrir para novo responsável:** task volta ao estado *Aguardando Aceite*; criador redefine o prazo de aceite; HausyCoins continuam reservadas
  - **Cancelar:** task cancelada; HausyCoins reservadas devolvidas ao criador (ou ao RewardBank, se a origem foi ele)
- **Timeout da decisão do criador:** se o criador não responder em 48h, a devolução é classificada automaticamente como **saída acordada** (sem impacto na reputação do responsável) e a task é **auto-cancelada** — HausyCoins devolvidas ao criador
- **Reabertura de task cancelada:** o criador pode reabrir uma task cancelada a qualquer momento — a task volta ao estado *Aguardando Aceite*; o criador é obrigado a redefinir o **prazo de aceite** e o **deadline de conclusão**; o criador decide se re-reserva as HausyCoins ao reabrir
- A devolução não aciona o árbitro — não é um conflito de conclusão

**Sistema de Árbitro:**
- O árbitro é definido pelo criador **no momento da criação** da task (opcional)
- O responsável vê quem é o árbitro antes de aceitar — se não concordar, recusa a task
- Regras: nem o criador nem nenhum responsável pode ser Árbitro; número de Árbitros é **0 ou ímpar**
- Com múltiplos Árbitros: decisão por **votação majoritária**
- O árbitro resolve conflitos de **conclusão da task** — independente de haver recompensa financeira envolvida
- Quando o responsável marca como concluída e o criador discorda, o árbitro decide
- **Decisão do árbitro — fluxo financeiro (recompensa em HausyCoins):**
  - A favor do responsável → HausyCoins reservadas transferidas ao responsável
  - Contra o responsável → HausyCoins reservadas devolvidas ao criador
- **Decisão do árbitro — recompensa em texto livre:**
  - A favor do responsável → task marcada como concluída; a recompensa é um **acordo de honra**, sem enforcement técnico
  - Contra o responsável → task volta para **Em Andamento**
- **Sem árbitro:** o criador tem a palavra final (mesmas consequências em ambos os casos)

**Auditoria de Tasks:**
- Todas as tasks podem ser visualizadas por qualquer usuário com acesso ao módulo de **Tarefas** e/ou **Recompensas**
- Isso garante transparência sobre o que foi criado, por quem, com qual recompensa e qual o status

**Nota — Owner pegando task pública própria:**
- O Owner pode tecnicamente pegar uma task pública que ele mesmo criou via RewardBank
- Não há restrição técnica, mas financeiramente não faz sentido: ele estaria se auto-recompensando com o próprio dinheiro

---

### **Tarefas**
- Cada tarefa tem:
  - Título e descrição
  - Prazo (deadline)
  - Prioridade (ex: baixa, média, alta, urgente)
  - Responsável (exatamente 1 por task)
  - Recompensa (opcional): HausyCoins ou texto livre (ex: "Abraço", "Pizza em família") — apenas recompensas em HausyCoins movimentam a economia interna
- Visualizações disponíveis:
  - **Kanban** — colunas e estados mapeados:
    | Coluna | Estados |
    |--------|---------|
    | A Fazer | Aguardando Aceite |
    | Em Andamento | Em Andamento, Prazo Expirado, Aguardando Validação |
    | Atenção | Em Conflito, Em Arbitragem, Devolvida |
    | Concluída | Concluída |
    | Cancelada | Cancelada |
  - **Calendário** (por prazo)

**Ciclo de vida — Estados possíveis:**

| Estado                   | Descrição                                                                                                                                         |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Aguardando Aceite**    | Task criada, aguardando o responsável aceitar                                                                                                     |
| **Em Andamento**         | Aceita, em progresso                                                                                                                              |
| **Prazo Expirado**       | Deadline passou sem conclusão — criador deve cancelar ou estender                                                                                 |
| **Aguardando Validação** | Responsável marcou como concluída, aguardando confirmação do criador — auto-valida após prazo configurável pelo Owner (default: 48h) sem resposta |
| **Em Conflito**          | Criador discordou da conclusão                                                                                                                    |
| **Em Arbitragem**        | Árbitro está analisando o conflito                                                                                                                |
| **Devolvida**            | Responsável devolveu a task — criador decide reabrir (novo prazo de aceite) ou cancelar; auto-cancela em 48h sem resposta                         |
| **Concluída**            | Validada como concluída — estado final                                                                                                            |
| **Cancelada**            | Cancelada em qualquer etapa — criador pode reabrir                                                                                                |

**Ciclo de vida — Diagrama:**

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
    AguardandoAceite --> Cancelada : prazo de aceite expira

    EmAndamento --> AguardandoValidacao : responsável marca como concluída
    EmAndamento --> PrazoExpirado : deadline expira sem conclusão
    EmAndamento --> Devolvida : responsável devolve
    EmAndamento --> Cancelada : criador cancela (árbitro requer autorização)

    Devolvida --> AguardandoAceite : criador reabre — novo prazo de aceite
    Devolvida --> Cancelada : criador cancela ou 48h sem resposta

    Cancelada --> AguardandoAceite : criador reabre

    note right of Cancelada
        quasi-terminal: pode ser
        reaberta pelo criador
    end note

    PrazoExpirado --> EmAndamento : criador estende prazo
    PrazoExpirado --> Cancelada : criador cancela ou auto-cancel (48h)

    note right of PrazoExpirado
        conclusão tardia rejeitada
        automaticamente se prazo
        não foi estendido
    end note

    AguardandoValidacao --> Concluida : criador valida
    AguardandoValidacao --> Concluida : auto-valida após 48h sem resposta
    AguardandoValidacao --> EmConflito : criador discorda

    EmConflito --> EmArbitragem : há árbitro definido
    EmConflito --> Concluida : sem árbitro — criador decide a favor
    EmConflito --> EmAndamento : sem árbitro — criador decide contra

    EmArbitragem --> Concluida : árbitro decide a favor do responsável
    EmArbitragem --> EmAndamento : árbitro decide contra o responsável

    Concluida --> [*]
    Cancelada --> [*]
```

---

### **Lista de Compras**
- Lista colaborativa de itens a comprar
- Ao marcar um item como **comprado**, ele é automaticamente adicionado ao estoque do setor correspondente

---

### **Estoque por Setor**
- Organizado por setores da casa
- Setores pré-cadastrados (editáveis/removíveis):
  - Geladeira
  - Armários
  - Produtos de Limpeza
  - Banheiro
  - Despensa
- Usuário pode criar setores personalizados livremente
- Itens entram no estoque automaticamente via lista de compras, ou podem ser adicionados manualmente

---

### **Gamificação — Sistema de Recompensas**

**HausyCoin:**
- Moeda interna do Hausy, por Espaço
- Qualquer Owner pode alterar a taxa de conversão a qualquer momento — em Espaços com múltiplos Owners, não há necessidade de consenso
- Ao alterar o câmbio, **tudo é revalorizado** automaticamente com a nova taxa: saldos dos usuários, saldo do RewardBank e HausyCoins reservadas em tasks pendentes
- Cada alteração gera um novo registro com timestamp e **identificação do Owner autor da mudança** (event sourcing) — histórico completo e público, permitindo rastrear o impacto de cada mudança e quem a realizou
- Opções pré-definidas para facilitar a configuração inicial:
  - 1 HausyCoin = R$ 0,01
  - 1 HausyCoin = R$ 0,10
  - 1 HausyCoin = R$ 1,00
  - _(outras moedas: Dólar, Euro, etc.)_
- Cruzando o histórico do câmbio com o histórico de preços das recompensas, é possível visualizar o impacto da inflação real ao longo do tempo
- Recompensas nas tasks podem ser **HausyCoins** ou **texto livre** (ex: "Abraço", "Pizza em família") — exclusivos entre si por ora
_(Evolução futura: permitir recompensa mista — HausyCoins + texto livre simultaneamente)_
- Apenas recompensas em HausyCoins movimentam a economia interna
- Para recompensas em HausyCoins: o responsável acumula no saldo e **clama a recompensa separadamente** no catálogo do RewardBank — o ganho da task e o resgate são desacoplados
- Para recompensas em texto livre: o responsável recebe o combinado como **acordo de honra**, sem movimentação econômica

---

**Saldo dos usuários:**
- Todo usuário entra num Espaço com **saldo zero** de HausyCoins
- HausyCoins são acumuladas exclusivamente sendo **responsável** de tasks com recompensa em HausyCoins
- O Owner, como qualquer usuário, possui um **saldo pessoal** de HausyCoins — acumulado sendo responsável de tasks
- O **RewardBank** pertence ao **Espaço**, não a um Owner individual — em Espaços com múltiplos Owners, todos gerenciam o mesmo RewardBank

---

**RewardBank:**
- Cada Espaço possui um **RewardBank**, controlado exclusivamente pelo Owner
- A gestão do RewardBank (emitir HausyCoins, gerenciar catálogo, configurar câmbio) é uma **permissão nativa e exclusiva do perfil Owner** — não pode ser concedida a outros perfis
- O Owner é o único que pode **emitir HausyCoins** — sempre para o RewardBank, nunca direto para usuários
- Ao criar uma task pública com recompensa, o sistema valida se o RewardBank tem **HausyCoins suficientes** — o valor é reservado imediatamente
- **Plano Free (self-hosted):** Owner emite HausyCoins manualmente, sem limite técnico
- **Planos pagos:** opção de conectar ao NuBank via OpenFinance (BaaS / OpenFinance as a Service)
  - O Hausy faz a conversão automaticamente
  - Impede emissão de HausyCoins além do saldo real disponível

---

**Catálogo de Recompensas (RewardBank):**
- Apenas o Owner pode cadastrar itens de recompensa no RewardBank
- Cada item tem nome e valor em HausyCoins
- Usuários podem **solicitar** a criação de uma recompensa — a solicitação contém:
  - Nome sugerido
  - Valor sugerido em HausyCoins
- Solicitações **pendentes** são visíveis para todos os usuários do Espaço
- **Se aprovada:** a solicitação é excluída e o item entra no catálogo (a partir daí segue event sourcing)
- **Se recusada:** a solicitação permanece no histórico público, visível para todos — com o status de recusa
- Itens de recompensa **nunca são excluídos** — apenas **desativados** (event sourcing)
- **Edições são inserts**: cada alteração gera um novo registro com timestamp e **identificação do Owner autor da mudança** — sem updates ou deletes
- Todo item possui `created_at` e identidade própria, impedindo mascarar substituições fraudulentas

---

**Economia do Espaço — Fluxo Completo:**

```
Owner emite HausyCoins → RewardBank
         ↓
         ├── Owner/usuário publica Task pública com recompensa em HC
         │         ↓
         │   Qualquer usuário pega e conclui a Task
         │         ↓
         │   HC saem do RewardBank/saldo do criador → saldo do responsável
         │
         └── Usuário cria Task direta para outro usuário com recompensa em HC
                   ↓
             HC reservadas do saldo do criador
                   ↓
             Responsável conclui → HC transferidas ao responsável
             Conflito resolvido contra responsável → HC devolvidas ao criador

Com saldo de HC, o usuário pode:
   ├── Clamar recompensa do catálogo → HC destruídas (burn)
   │   (recompensa materializada no mundo real)
   └── Criar tasks para outros usuários com seus próprios HC

Tasks sem recompensa em HC (texto livre ou sem recompensa):
   └── Nenhuma movimentação econômica — apenas gestão de tarefas
```

---

**Tasks Públicas:**
- Qualquer usuário com o acesso **"criar task pública"** pode publicar tasks abertas para qualquer membro do Espaço pegar
- O Owner também pode criar tasks públicas via RewardBank (recompensa debitada do RewardBank)
- Usuários comuns que criam tasks públicas com recompensa têm o valor debitado do **próprio saldo**
- Para criar uma task pública com recompensa, o criador precisa ter **HausyCoins suficientes** no saldo no momento da criação (valor reservado imediatamente)
- O **prazo de aceite** em tasks públicas funciona como **data de expiração** — se ninguém pegar a task até essa data, ela é cancelada automaticamente e as HausyCoins reservadas (se houver) são devolvidas ao criador

**Tasks entre usuários:**
- Um usuário pode criar uma task para outro, oferecendo HausyCoins do próprio saldo
- O valor é **reservado** no momento da criação
- Após validação: valor **transferido ao responsável**
- Em conflito resolvido contra o responsável: valor **devolvido ao criador**

---

**Burn — justificativa:**
- Ao resgatar uma recompensa do catálogo, as HausyCoins são destruídas permanentemente
- A taxa de conversão pode ser alterada por qualquer Owner (com histórico), e ele pode emitir novas moedas a qualquer momento — portanto o burn **não gera deflação real**
- O burn serve como higiene contábil: moedas que já foram materializadas no mundo real (o sorvete foi comprado, o passeio aconteceu) não devem continuar circulando sem lastro

_(Evolução futura: ranking, conquistas, extrato de movimentações)_

---

## **Diferenciais**
- Foco em **redução de carga mental** — tudo num lugar só
- Sistema de **delegação com aceite** — respeita a autonomia dos membros
- **Estoque automático** via lista de compras
- Gamificação leve e personalizada, sem ser invasiva

---

## **Notificações**
- Push notifications (mobile e/ou web)
- Notificações previstas para tasks:
  - Responsável recebe lembrete quando o prazo de **aceite** está se aproximando
  - Responsável recebe lembrete quando o prazo de **conclusão** está se aproximando ou expirou
  - Criador notificado quando prazo expira (cancelar ou estender)
  - Árbitro notificado quando um conflito é aberto, quando seu prazo de decisão está se aproximando e quando o criador solicita cancelamento
  - Criador notificado quando responsável marca task como concluída (aguardando validação)
  - Criador notificado quando prazo de validação está se aproximando
  - Criador notificado quando task é auto-validada por timeout
  - Criador notificado quando responsável devolve a task
  - Responsável notificado quando criador classifica a devolução (saída acordada ou abandono) e decide o destino (reabrir ou cancelar)
- _(Timing exato dos lembretes a definir)_

---

## **Modelo de Acesso**

Inspirado no modelo do Obsidian: o software é **gratuito para self-hosted**. Planos pagos dão acesso à hospedagem gerenciada (nossa infraestrutura).

| Plano | Casas | Hospedagem |
|-------|-------|------------|
| **Free** | Ilimitadas | Self-hosted |
| **Basic** | Até 2 casas | Cloud (Hausy) |
| **Pro** | Até 10 casas | Cloud (Hausy) |
| **Ultra** _(nome provisório)_ | Ilimitadas | Cloud (Hausy) |

---

## **Plataforma**
- **Web com PWA** — codebase único, deploy simples, funciona em todos os dispositivos
- Push notifications via PWA (limitação conhecida: iOS tem suporte parcial)
- Possível evolução futura para app nativo (Kotlin Multiplatform) se a demanda justificar

---

## **Em Aberto / A Definir**
- Nome definitivo do plano topo de linha (Ultra, Family, Infinite, Max…)
- Detalhes do sistema de gamificação (pontos, níveis, conquistas)
