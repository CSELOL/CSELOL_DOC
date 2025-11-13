# Fase 1: Detalhe das Funcionalidades

Esta seção detalha os fluxos de usuário e os requisitos técnicos essenciais para a primeira entrega do projeto.

---

## 1. Jornada do Jogador: Da Visita à Inscrição

O fluxo principal do usuário pode ser dividido em três grandes etapas:

1.  **Registro de Usuário** (Autenticação)
2.  **Gerenciamento de Times** (Criação e Convites)
3.  **Inscrição no Torneio** (Validação)

### 1.1. Registro de Usuário (Autenticação)

O primeiro passo para a interação é o registro.

- **Gatilho:** O visitante (usuário não logado) é convencido pelo design do site e clica em "Registrar".
- **Ação:** O usuário preenche um formulário de registro.
  - **Campos Mínimos:** `username` (único), `email` (único), `password` (com confirmação).
- **Resultado:** O usuário é autenticado, seu perfil é criado e persistido no banco de dados. Ele agora é um "Jogador" registrado e tem acesso ao seu painel.

### 1.2. Gerenciamento de Times

Uma vez registrado, o jogador pode formar uma equipe.

#### Criação de Time

- **Gatilho:** O jogador clica em "Criar Time" em seu painel de usuário.
- **Ação:** O jogador preenche um formulário com os detalhes do time.
- **Campos de Dados (Schema):**
  - `team_name` (String, Obrigatório, Único): O nome completo do time.
  - `team_tag` (String, Obrigatório, Curto): A "tag" de 3-5 caracteres (ex: "MINHA_TAG").
  - `logo` (Upload de Imagem, Opcional): Um arquivo de imagem para o logo.
- **Resultado:** O time é criado no banco de dados. O jogador que o criou é automaticamente designado como "Capitão" (ou `owner`) da equipe, dando-lhe permissões de gerenciamento.

#### Convite de Membros

- **Gatilho:** O "Capitão" acessa a página de gerenciamento do seu time e solicita um link de convite.
- **Ação:** O sistema gera um link de convite único e seguro (ex: `.../convite/[TOKEN_SEGURO]`).
- **Fluxo de Convite:**
  1.  O Capitão compartilha este link.
  2.  Um outro jogador (logado) clica no link.
  3.  O sistema apresenta uma tela de confirmação ("Deseja entrar no Time X?").
  4.  Ao aceitar, o jogador é adicionado à lista (roster) do time.

### 1.3. Inscrição no Torneio

Este é o objetivo final do fluxo da Fase 1.

- **Gatilho:** O "Capitão" de um time navega até a página de um torneio específico e clica em "Inscrever Time".
- **Ação:** O sistema executa uma verificação de validação.
- **Regra de Validação (Constraint):** O sistema deve verificar se o time do Capitão atende aos requisitos mínimos.
  - **Regra Principal:** O time deve ter um número mínimo de jogadores inscritos (Ex: `total_membros >= 5`).
- **Resultado (Sucesso):** Se a validação for positiva, o time é oficialmente inscrito no torneio.
- **Resultado (Falha):** Se a validação falhar, o sistema exibe uma mensagem de erro clara (ex: "Seu time precisa de pelo menos 5 membros para se inscrever neste torneio").
