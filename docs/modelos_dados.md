# Modelos de Dados (Schemas)

Esta página define as estruturas de dados (schemas) centrais do projeto, usadas para comunicação entre o frontend, backend e o banco de dados.

---

## 1. Modelo: `Torneio` (Tournament)

Este é o objeto principal que define um torneio. Ele é criado e gerenciado pelo **Admin** e lido pelos **Jogadores**.

### Estrutura JSON (Exemplo)

```json
{
  "id": "42",
  "nome": "CSELOL VII Edição",
  "bannerUrl": "[https://cdn.site.com/images/banner_torneio_1.jpg](https://cdn.site.com/images/banner_torneio_1.jpg)",
  "descricao": "Primeiro campeonato de LoL Sergipano de 2026",
  "status": "ABERTO",
  "dataInicioTorneio": "2026-01-15T14:00:00Z",
  "dataFimInscricoes": "2026-01-10T23:59:59Z",
  "maxTimes": 32,
  "requisitosTime": {
    "minJogadores": 5,
    "maxJogadores": 7
  },
  "premiacao": {
    "total": "R$ 5.000,00",
    "1oLugar": "R$ 3.000,00",
    "2oLugar": "R$ 1.500,00",
    "3oLugar": "R$ 500,00"
  },
  "formato": "Eliminatória Simples",
  "online": true,
  "offline": true,
  "fearless": true,
  "criadoEm": "2025-11-13T10:00:00Z",
  "atualizadoEm": "2025-11-13T10:00:00Z"
}
```

### Notas sobre os Campos

- **`statusInscricao` (Enum):**
  - `PENDENTE`: O admin criou, mas não está visível.
  - `ABERTO`: Visível e aceitando inscrições.
  - `FECHADO`: Inscrições encerradas (data passou ou admin fechou).
  - `EM_ANDAMENTO`: Torneio começou.
  - `CONCLUIDO`: Torneio finalizado.
- **`requisitosTime` (Objeto):** Define as regras de validação que o sistema usará quando um capitão tentar inscrever seu time.

---

## 2. Modelo: `Inscricao` (SignUp)

Este objeto é um registro que **conecta um `Time` a um `Torneio`**. Ele é criado quando um capitão de time se inscreve com sucesso em um torneio.

Ele serve como um "recibo" da transação e é usado para listar os participantes de um torneio.

### Estrutura JSON (Exemplo)

```json
{
  "idInscricao": "uuid-insc-789a",
  "idTorneio": "uuid-a1b2c3d4",
  "idTime": "uuid-time-999",
  "idCapitaoInscritor": "uuid-jogador-abc",
  "dataInscricao": "2025-11-15T11:00:00Z",
  "status": "CONFIRMADA"
}
```

### Detalhe dos Campos

- **`idInscricao` (String, UUID):** A ID única deste registro de inscrição.
- **`idTorneio` (Foreign Key):** Referência ao `Torneio` em que o time se inscreveu.
- **`idTime` (Foreign Key):** Referência ao `Time` que foi inscrito.
- **`idCapitaoInscritor` (Foreign Key):** Referência ao `Jogador` (usuário) que realizou a ação de inscrever o time. Útil para auditoria.
- **`dataInscricao` (Timestamp):** Data e hora exatas de quando a inscrição foi confirmada.
- **`status` (Enum):** O estado desta inscrição.
  - `CONFIRMADA`: O time está dentro do torneio.
  - `PENDENTE`: O time se inscreveu, mas está esperando a confirmação do pagamento por parte da administração.
  - `NEGADA`: O capitão cancelou a inscrição.

---

## 3. Modelo: `Jogador` (User)

Este é o modelo de usuário base. Representa uma pessoa que se registrou na plataforma. Este objeto é criado durante o fluxo de "Registro".

### Estrutura JSON (Exemplo)

```json
{
  "idJogador": "uuid-jogador-abc",
  "username": "jogador_incrivel",
  "email": "jogador@email.com",
  "dataRegistro": "2025-11-14T08:15:00Z",
  "perfil": {
    "avatarUrl": "[https://cdn.site.com/avatares/default.png](https://cdn.site.com/avatares/default.png)",
    "bio": "Jogador casual em busca de times."
  }
}
```

### Detalhe dos Campos

- **`idJogador` (String, UUID):** A ID única do usuário.
- **`username` (String):** O nome de usuário público na plataforma (único).
- **`email` (String):** O email de login (único).
- **`dataRegistro` (Timestamp):** Quando a conta foi criada.
- **`perfil` (Objeto):** Campos opcionais que o usuário pode preencher para customizar seu perfil.

---

## 4. Modelo: `Time` (Team)

Este objeto representa a equipe criada por um `Jogador` (que se torna o "Capitão"). É este o objeto que é inscrito em um `Torneio`.

### Estrutura JSON (Exemplo)

```json
{
  "idTime": "uuid-time-999",
  "idCapitao": "uuid-jogador-abc",
  "nomeTime": "Os Imbatíveis",
  "tagTime": "IMB",
  "logoUrl": "[https://cdn.site.com/logos/time_999.png](https://cdn.site.com/logos/time_999.png)",
  "dataCriacao": "2025-11-14T09:30:00Z",
  "membros": [
    {
      "idJogador": "uuid-jogador-abc",
      "username": "jogador_incrivel",
      "funcao": "Capitão",
      "dataEntrada": "2025-11-14T09:30:00Z"
    },
    {
      "idJogador": "uuid-jogador-xyz",
      "username": "membro_novo",
      "funcao": "Membro",
      "dataEntrada": "2025-11-15T10:00:00Z"
    }
    // ... (mais membros até atingir o limite)
  ],
  "linkConvite": "token_secreto_do_link_de_convite"
}
```

### Detalhe dos Campos

- **`idTime` (String, UUID):** A ID única do time.
- **`idCapitao` (Foreign Key):** Referência direta ao `Jogador` que criou o time e tem permissões de gerenciamento (edição, inscrição, expulsão).
- **`nomeTime` (String):** O nome de exibição do time.
- **`tagTime` (String):** A "tag" curta do time (ex: 3-5 caracteres).
- **`membros` (Array de Objetos):** Este é o _roster_ do time.
  - Armazenamos um resumo de cada jogador (ID, nome) e sua função (`Capitão`, `Membro`) para não precisar fazer uma consulta separada (um _join_) toda vez que carregamos o time.
  - A regra de validação (`total_membros >= 5`) que o `Torneio` verifica é simplesmente um `membros.length >= 5`.
- **`linkConvite` (String):** O token ou URL usado para convidar novos membros.
