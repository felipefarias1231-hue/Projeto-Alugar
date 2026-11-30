# Arquitetura e modelo de dados — Alugar

> Versão preliminar. A arquitetura final depende das tecnologias escolhidas.

## 1. Visão geral

O sistema é dividido em três partes:

```mermaid
flowchart LR
    U[Usuário<br/>celular ou computador] --> F[Interface web / app mobile]
    F --> B[Back-end<br/>regras de negócio]
    B --> D[(Banco de dados)]
```

| Camada | Função | Situação |
|---|---|---|
| Interface | Telas de consulta, reserva e administração. | Protótipo mobile publicado |
| Back-end | Regras de negócio (ex.: impedir reservas duplicadas). | A definir |
| Banco de dados | Armazenamento de condomínios, usuários, quadras, horários, reservas e histórico. | A definir |

## 2. Modelo de dados (preliminar)

Esta seção traz o diagrama entidade-relacionamento (DER); o diagrama de classes está na seção 3. O modelo tem **20 tabelas**, organizadas em quatro grupos. O núcleo da versão inicial (RF01 a RF08) usa 9 delas; as demais tratam da estrutura do condomínio, das regras de uso, do histórico e de evoluções futuras.

```mermaid
erDiagram
    CONDOMINIO ||--o{ BLOCO : possui
    BLOCO ||--o{ UNIDADE : contem
    UNIDADE |o--o{ USUARIO : abriga
    PERFIL ||--o{ USUARIO : classifica
    USUARIO ||--o{ AUTORIZACAO_USO : recebe
    USUARIO ||--o{ AUTORIZACAO_USO : concede

    CONDOMINIO ||--o{ QUADRA : possui
    MODALIDADE ||--o{ QUADRA_MODALIDADE : "e praticada em"
    QUADRA ||--o{ QUADRA_MODALIDADE : permite
    QUADRA ||--o{ HORARIO_FUNCIONAMENTO : "tem"
    QUADRA ||--o{ HORARIO : possui
    QUADRA ||--o{ BLOQUEIO_QUADRA : sofre
    USUARIO ||--o{ BLOQUEIO_QUADRA : registra

    CONDOMINIO ||--o{ REGRA_RESERVA : define
    QUADRA |o--o{ REGRA_RESERVA : "especifica"

    HORARIO ||--o{ RESERVA : recebe
    USUARIO ||--o{ RESERVA : faz
    STATUS_RESERVA ||--o{ RESERVA : classifica
    RESERVA ||--o| CANCELAMENTO : "pode ter"
    USUARIO ||--o{ CANCELAMENTO : executa
    RESERVA ||--o{ PARTICIPANTE_RESERVA : inclui
    USUARIO |o--o{ PARTICIPANTE_RESERVA : participa

    USUARIO ||--o{ NOTIFICACAO : recebe
    RESERVA |o--o{ NOTIFICACAO : gera
    RESERVA ||--o{ PAGAMENTO : cobra
    USUARIO |o--o{ LOG_AUDITORIA : realiza

    CONDOMINIO {
        int id PK
        string nome
        string cnpj
        string endereco
        string cidade
        string uf
        boolean ativo
    }
    BLOCO {
        int id PK
        int condominio_id FK
        string nome
    }
    UNIDADE {
        int id PK
        int bloco_id FK
        string numero
    }
    PERFIL {
        int id PK
        string nome "administrador, morador"
        string descricao
    }
    USUARIO {
        int id PK
        int perfil_id FK
        int unidade_id FK "nulo para administrador externo"
        string nome
        string email
        string telefone
        string senha_hash
        boolean ativo
        datetime criado_em
    }
    AUTORIZACAO_USO {
        int id PK
        int usuario_id FK
        int autorizado_por FK "administrador"
        string status "pendente, autorizado, revogado"
        date data_autorizacao
        date data_validade
    }
    MODALIDADE {
        int id PK
        string nome "futsal, volei, tenis, basquete"
    }
    QUADRA {
        int id PK
        int condominio_id FK
        string nome
        string tipo_piso
        int capacidade_pessoas
        string descricao
        boolean ativa
    }
    QUADRA_MODALIDADE {
        int quadra_id PK, FK
        int modalidade_id PK, FK
    }
    HORARIO_FUNCIONAMENTO {
        int id PK
        int quadra_id FK
        int dia_semana "0 a 6"
        time abertura
        time fechamento
        int duracao_slot_min
    }
    HORARIO {
        int id PK
        int quadra_id FK
        date data
        time inicio
        time fim
    }
    BLOQUEIO_QUADRA {
        int id PK
        int quadra_id FK
        int criado_por FK
        datetime inicio
        datetime fim
        string motivo "manutencao, evento, limpeza"
    }
    REGRA_RESERVA {
        int id PK
        int condominio_id FK
        int quadra_id FK "nulo = vale para todas"
        int max_reservas_semana
        int max_horas_por_reserva
        int antecedencia_max_dias
        int antecedencia_cancelamento_horas
    }
    STATUS_RESERVA {
        int id PK
        string nome "ativa, cancelada, concluida, nao_compareceu"
        boolean ocupa_horario
    }
    RESERVA {
        int id PK
        int usuario_id FK
        int horario_id FK
        int status_id FK
        int qtd_participantes
        string observacao
        datetime criada_em
    }
    CANCELAMENTO {
        int id PK
        int reserva_id FK
        int cancelado_por FK
        string motivo
        datetime cancelado_em
    }
    PARTICIPANTE_RESERVA {
        int id PK
        int reserva_id FK
        int usuario_id FK "nulo para convidado"
        string nome_convidado
    }
    NOTIFICACAO {
        int id PK
        int usuario_id FK
        int reserva_id FK
        string tipo "confirmacao, cancelamento, lembrete"
        string mensagem
        boolean lida
        datetime enviada_em
    }
    PAGAMENTO {
        int id PK
        int reserva_id FK
        decimal valor
        string metodo "pix"
        string status
        datetime pago_em
    }
    LOG_AUDITORIA {
        int id PK
        int usuario_id FK
        string entidade
        int entidade_id
        string acao
        datetime data_hora
    }
```

### 2.1 Tabelas por grupo

| Grupo | Tabelas |
|---|---|
| Condomínio e usuários | CONDOMINIO, BLOCO, UNIDADE, PERFIL, USUARIO, AUTORIZACAO_USO |
| Quadras e horários | MODALIDADE, QUADRA, QUADRA_MODALIDADE, HORARIO_FUNCIONAMENTO, HORARIO, BLOQUEIO_QUADRA, REGRA_RESERVA |
| Reservas | STATUS_RESERVA, RESERVA, CANCELAMENTO, PARTICIPANTE_RESERVA |
| Complementares | NOTIFICACAO, PAGAMENTO, LOG_AUDITORIA |

### 2.2 Descrição das tabelas

| # | Tabela | Função | Origem |
|---|---|---|---|
| 1 | CONDOMINIO | Condomínio atendido pelo sistema | Escopo futuro (vários condomínios) |
| 2 | BLOCO | Blocos ou torres do condomínio | Apoia a autorização de moradores |
| 3 | UNIDADE | Apartamentos ou casas | Apoia a autorização de moradores |
| 4 | PERFIL | Administrador ou morador | Perfis de usuário (requisitos, seção 2) |
| 5 | USUARIO | Pessoas que acessam o sistema | RF08 |
| 6 | AUTORIZACAO_USO | Quem o condomínio autorizou a reservar | Regra de negócio 2 |
| 7 | MODALIDADE | Esportes praticados | Campo `modalidade` do modelo inicial |
| 8 | QUADRA | Quadras cadastradas | RF01 |
| 9 | QUADRA_MODALIDADE | Uma quadra pode servir a vários esportes | Normalização de QUADRA |
| 10 | HORARIO_FUNCIONAMENTO | Dias e horas de funcionamento | RF02 |
| 11 | HORARIO | Horários concretos por data | RF03 |
| 12 | BLOQUEIO_QUADRA | Manutenção ou eventos que fecham a quadra | Complementa RF03 |
| 13 | REGRA_RESERVA | Limites de uso e de antecedência | Evolução das regras de negócio |
| 14 | STATUS_RESERVA | Estados possíveis da reserva | Campo `status` do modelo inicial |
| 15 | RESERVA | Reserva feita pelo usuário | RF04, RF05, RF07 |
| 16 | CANCELAMENTO | Quem cancelou, quando e por quê | RF05, regras 3 e 4 |
| 17 | PARTICIPANTE_RESERVA | Quem joga junto na reserva | Evolução futura |
| 18 | NOTIFICACAO | Avisos de confirmação, cancelamento e lembrete | Evolução futura |
| 19 | PAGAMENTO | Cobrança por PIX | Fora do escopo atual (94% preferem PIX na pesquisa) |
| 20 | LOG_AUDITORIA | Histórico de ações dos usuários | RNF02 |

### 2.3 Cobertura dos requisitos funcionais

| Requisito | Tabelas envolvidas |
|---|---|
| RF01 — Gerenciar quadras | QUADRA, MODALIDADE, QUADRA_MODALIDADE |
| RF02 — Definir horários de funcionamento | HORARIO_FUNCIONAMENTO |
| RF03 — Consultar disponibilidade | HORARIO, RESERVA, STATUS_RESERVA, BLOQUEIO_QUADRA |
| RF04 — Reservar horário livre | RESERVA, HORARIO |
| RF05 — Ver e cancelar as próprias reservas | RESERVA, CANCELAMENTO |
| RF06 — Impedir reserva duplicada | RESERVA, STATUS_RESERVA (restrição de unicidade parcial) |
| RF07 — Administrador vê todas as reservas | RESERVA, USUARIO, PERFIL |
| RF08 — Login | USUARIO, PERFIL |

### 2.4 Núcleo da versão inicial

São 9 tabelas: PERFIL, USUARIO, AUTORIZACAO_USO, QUADRA, HORARIO_FUNCIONAMENTO, HORARIO, STATUS_RESERVA, RESERVA e CANCELAMENTO.

As outras 11 podem ser implementadas em etapas posteriores. PAGAMENTO, PARTICIPANTE_RESERVA e NOTIFICACAO não fazem parte das funcionalidades planejadas hoje e ficam no diagrama como evolução.

### 2.5 Decisões de modelagem

1. **HORARIO para RESERVA é de um para muitos.** O modelo inicial previa no máximo uma reserva por horário. Como reservas canceladas continuam guardadas como histórico (regra 4), um mesmo horário pode ter várias reservas ao longo do tempo, mas apenas uma que o ocupe.
2. **A unicidade é garantida no banco (RF06).** A restrição vale só para reservas com `STATUS_RESERVA.ocupa_horario = true`, isto é, uma restrição de unicidade parcial sobre `horario_id`. A forma exata depende do banco escolhido (seção 6).
3. **HORARIO_FUNCIONAMENTO e HORARIO são tabelas diferentes.** A primeira guarda o padrão semanal definido pelo administrador (RF02). A segunda guarda cada horário de uma data específica, gerado a partir da primeira.
4. **STATUS_RESERVA é uma tabela própria.** Isso evita texto livre no campo `status` e indica, pelo campo `ocupa_horario`, quais estados bloqueiam o horário.
5. **QUADRA_MODALIDADE permite várias modalidades por quadra.** Uma quadra poliesportiva pode servir a futsal, vôlei e basquete.

## 3. Diagrama de classes (UML)

O diagrama entidade-relacionamento da seção 2 descreve os **dados armazenados**. O diagrama de classes abaixo descreve o **software**: classes, atributos, métodos e relacionamentos. Os dois se complementam.

### 3.1 Diagrama

```mermaid
classDiagram
    direction TB

    class Condominio {
        -int id
        -String nome
        -String cnpj
        -String endereco
        -String cidade
        -String uf
        -boolean ativo
        +cadastrarQuadra(quadra) Quadra
        +definirRegra(regra) RegraReserva
    }
    class Bloco {
        -int id
        -String nome
    }
    class Unidade {
        -int id
        -String numero
    }

    class Usuario {
        <<abstract>>
        -int id
        -String nome
        -String email
        -String telefone
        -String senhaHash
        -boolean ativo
        -DateTime criadoEm
        +autenticar(email, senha) boolean
        +alterarSenha(novaSenha) void
        +consultarDisponibilidade(quadra, data) List~Horario~
        +reservar(horario) Reserva
        +cancelarReserva(reserva, motivo) Cancelamento
        +listarMinhasReservas() List~Reserva~
    }
    class Morador {
        +podeReservar() boolean
    }
    class Administrador {
        +cadastrarQuadra(quadra) Quadra
        +editarQuadra(quadra) void
        +removerQuadra(quadra) void
        +definirFuncionamento(quadra, funcionamento) void
        +autorizarMorador(morador, validade) AutorizacaoUso
        +revogarAutorizacao(autorizacao) void
        +bloquearQuadra(quadra, inicio, fim, motivo) BloqueioQuadra
        +listarTodasReservas() List~Reserva~
        +cancelarQualquerReserva(reserva, motivo) Cancelamento
    }
    class AutorizacaoUso {
        -int id
        -StatusAutorizacao status
        -Date dataAutorizacao
        -Date dataValidade
        +estaVigente() boolean
        +revogar() void
    }

    class Modalidade {
        -int id
        -String nome
    }
    class Quadra {
        -int id
        -String nome
        -String tipoPiso
        -int capacidadePessoas
        -String descricao
        -boolean ativa
        +gerarHorarios(data) List~Horario~
        +consultarDisponibilidade(data) List~Horario~
        +estaBloqueada(inicio, fim) boolean
    }
    class HorarioFuncionamento {
        -int id
        -int diaSemana
        -Time abertura
        -Time fechamento
        -int duracaoSlotMin
    }
    class Horario {
        -int id
        -Date data
        -Time inicio
        -Time fim
        +estaDisponivel() boolean
    }
    class BloqueioQuadra {
        -int id
        -DateTime inicio
        -DateTime fim
        -MotivoBloqueio motivo
        +cobre(horario) boolean
    }
    class RegraReserva {
        -int id
        -int maxReservasSemana
        -int maxHorasPorReserva
        -int antecedenciaMaxDias
        -int antecedenciaCancelamentoHoras
        +validar(reserva) boolean
    }

    class Reserva {
        -int id
        -StatusReserva status
        -int qtdParticipantes
        -String observacao
        -DateTime criadaEm
        +confirmar() void
        +cancelar(motivo, autor) Cancelamento
        +ocupaHorario() boolean
    }
    class Cancelamento {
        -int id
        -String motivo
        -DateTime canceladoEm
    }
    class ParticipanteReserva {
        -int id
        -String nomeConvidado
    }
    class Notificacao {
        -int id
        -TipoNotificacao tipo
        -String mensagem
        -boolean lida
        -DateTime enviadaEm
        +enviar() void
        +marcarComoLida() void
    }
    class Pagamento {
        -int id
        -Decimal valor
        -String metodo
        -String status
        -DateTime pagoEm
        +gerarPix() String
        +confirmar() void
    }
    class LogAuditoria {
        -int id
        -String entidade
        -int entidadeId
        -String acao
        -DateTime dataHora
        +registrar(usuario, entidade, acao) void
    }

    class StatusReserva {
        <<enumeration>>
        ATIVA
        CANCELADA
        CONCLUIDA
        NAO_COMPARECEU
    }
    class StatusAutorizacao {
        <<enumeration>>
        PENDENTE
        AUTORIZADO
        REVOGADO
    }
    class MotivoBloqueio {
        <<enumeration>>
        MANUTENCAO
        EVENTO
        LIMPEZA
    }
    class TipoNotificacao {
        <<enumeration>>
        CONFIRMACAO
        CANCELAMENTO
        LEMBRETE
    }

    Condominio "1" *-- "0..*" Bloco : possui
    Bloco "1" *-- "0..*" Unidade : contem
    Unidade "0..1" o-- "0..*" Usuario : abriga
    Usuario <|-- Morador
    Usuario <|-- Administrador

    Usuario "1" --> "0..*" AutorizacaoUso : recebe
    Administrador "1" --> "0..*" AutorizacaoUso : concede

    Condominio "1" *-- "0..*" Quadra : possui
    Quadra "0..*" -- "1..*" Modalidade : permite
    Quadra "1" *-- "0..*" HorarioFuncionamento : tem
    Quadra "1" *-- "0..*" Horario : possui
    Quadra "1" --> "0..*" BloqueioQuadra : sofre
    Administrador "1" --> "0..*" BloqueioQuadra : registra
    Condominio "1" --> "0..*" RegraReserva : define
    RegraReserva "0..*" --> "0..1" Quadra : especifica

    Horario "1" --> "0..*" Reserva : recebe
    Usuario "1" --> "0..*" Reserva : faz
    Reserva "1" *-- "0..1" Cancelamento : pode ter
    Usuario "1" --> "0..*" Cancelamento : executa
    Reserva "1" *-- "0..*" ParticipanteReserva : inclui
    Usuario "0..1" --> "0..*" ParticipanteReserva : participa

    Usuario "1" --> "0..*" Notificacao : recebe
    Reserva "0..1" --> "0..*" Notificacao : gera
    Reserva "1" --> "0..*" Pagamento : cobra
    Usuario "0..1" --> "0..*" LogAuditoria : realiza

    Reserva ..> StatusReserva
    AutorizacaoUso ..> StatusAutorizacao
    BloqueioQuadra ..> MotivoBloqueio
    Notificacao ..> TipoNotificacao
```

### 3.2 Como as 20 tabelas viraram classes

| Tabela(s) do DER | No diagrama de classes | Motivo |
|---|---|---|
| PERFIL + USUARIO | Classe abstrata `Usuario` e subclasses `Morador` e `Administrador` | O perfil vira herança, e cada subclasse guarda os métodos próprios |
| STATUS_RESERVA | Enumeração `StatusReserva` | É uma lista fixa de valores; o campo `ocupa_horario` vira o método `Reserva.ocupaHorario()` |
| QUADRA_MODALIDADE | Associação muitos-para-muitos entre `Quadra` e `Modalidade` | Tabela associativa não é classe |
| Campos de tipo texto (status, motivo, tipo) | Enumerações `StatusAutorizacao`, `MotivoBloqueio` e `TipoNotificacao` | Evitam texto livre |
| Demais tabelas | Uma classe cada, com o mesmo nome | Correspondência direta |

Resultado: 19 classes e 4 enumerações.

### 3.3 Relacionamentos usados

| Notação | Significado | Exemplo |
|---|---|---|
| Losango preenchido | Composição: a parte não existe sem o todo | `Condominio` e `Bloco`; `Reserva` e `Cancelamento` |
| Losango vazio | Agregação: a parte existe sem o todo | `Unidade` e `Usuario` |
| Triângulo vazio | Herança | `Morador` e `Administrador` herdam de `Usuario` |
| Seta contínua | Associação com sentido de navegação | `Usuario` faz `Reserva` |
| Seta tracejada | Dependência (uso de uma enumeração) | `Reserva` usa `StatusReserva` |

### 3.4 Métodos e requisitos

| Requisito | Métodos principais |
|---|---|
| RF01 | `Administrador.cadastrarQuadra()`, `editarQuadra()`, `removerQuadra()` |
| RF02 | `Administrador.definirFuncionamento()`, `Quadra.gerarHorarios()` |
| RF03 | `Usuario.consultarDisponibilidade()`, `Quadra.consultarDisponibilidade()`, `Horario.estaDisponivel()` |
| RF04 | `Usuario.reservar()`, `RegraReserva.validar()` |
| RF05 | `Usuario.listarMinhasReservas()`, `Usuario.cancelarReserva()` |
| RF06 | `Horario.estaDisponivel()`, `Reserva.ocupaHorario()` |
| RF07 | `Administrador.listarTodasReservas()`, `cancelarQualquerReserva()` |
| RF08 | `Usuario.autenticar()` |
| RF09 | `Administrador.autorizarMorador()`, `revogarAutorizacao()`, `AutorizacaoUso.estaVigente()` |
| RF10 | `Administrador.bloquearQuadra()`, `BloqueioQuadra.cobre()` |
| RF11 | `Condominio.definirRegra()`, `RegraReserva.validar()` |
| RF12 | `Reserva.cancelar()`, `LogAuditoria.registrar()` |
| RF13 a RF15 | `Notificacao.enviar()`, `Pagamento.gerarPix()`, `ParticipanteReserva` |

Os métodos são uma proposta de responsabilidades. A assinatura final depende da linguagem e da arquitetura do back-end, ainda não definidas.

## 4. Regras de negócio

1. Um horário só pode ter **uma** reserva ativa.
2. Somente usuários autorizados pelo condomínio podem reservar.
3. O usuário só pode cancelar as próprias reservas; o administrador pode cancelar qualquer uma.
4. Reservas canceladas liberam o horário.

**Regras propostas (dependem de validação com síndicos e administradores):**

5. Uma quadra bloqueada para manutenção ou evento não aceita novas reservas no período do bloqueio.
6. O número de reservas por semana, a duração máxima e a antecedência máxima de reserva seguem a regra cadastrada para o condomínio ou para a quadra.
7. O cancelamento pelo usuário respeita a antecedência mínima definida na regra de reserva.
8. Todo cancelamento registra quem cancelou, quando e o motivo.
9. As ações do administrador (cadastro, bloqueio e cancelamento) ficam registradas no log de auditoria.

## 5. Protótipo e decisões de design

- O protótipo mobile foi criado com Lovable: https://sporty-reserve-app-mobile.lovable.app/
- Decisão: priorizar o uso em celular, pois moradores tendem a reservar de forma rápida pelo telefone.

## 6. Decisões técnicas pendentes

| Decisão | Opções consideradas | Situação |
|---|---|---|
| Tecnologia do back-end | A definir | Pendente |
| Banco de dados | A definir (precisa suportar restrição de unicidade parcial ou equivalente) | Pendente |
| Hospedagem do sistema | A definir | Pendente |
| Escopo do banco na primeira versão | 9 tabelas do núcleo ou as 20 completas | Pendente |
| Linguagem e paradigma do back-end | Definem como as classes da seção 3 serão implementadas (nomes e assinaturas dos métodos são propostas) | Pendente |
| Geração dos horários | Criar todos com antecedência ou gerar sob demanda a partir do funcionamento | Pendente |

Registre aqui cada decisão tomada, com a data e o motivo.
