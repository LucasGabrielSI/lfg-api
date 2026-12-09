# Contrato da API: LFG (Looking For Group)

## Visão geral

A API permite que jogadores encontrem grupo para jogar.

- Uma **Room** (sala) é uma jogatina marcada: um jogo, uma plataforma, um horário e um número máximo de jogadores. Quem cria a sala é o **dono**.
- Um **JoinRequest** (pedido) é o pedido de um jogador para entrar numa sala. O dono aceita ou recusa.
- Um pedido com status `accepted` **é** a participação na sala. Os **membros** de uma sala são o dono mais os jogadores com pedido `accepted`.
- **Games** e **Platforms** formam um catálogo somente leitura, mantido pelo admin pelo Django Admin.

---

## Convenções

| Item | Definição |
|---|---|
| Base URL | `/api/v1/`. Todas as rotas abaixo são relativas a ela. |
| Formato | JSON (`Content-Type: application/json`) |
| Autenticação | JWT no header `Authorization: Bearer <access_token>`. O login é feito por **username** e senha. |
| Datas | ISO 8601 com fuso horário. Ex.: `2026-12-12T20:00:00-03:00` |
| Parâmetros de rota | Sempre nomeados pelo recurso: `{room_id}`, `{request_id}`, `{game_id}` |
| Atualização | Só **PATCH** (atualização parcial). Não há PUT: nenhum recurso precisa ser substituído por inteiro, e PATCH evita que o cliente tenha que reenviar campos que não mudaram. |
| Paginação | Por número de página: `?page=2&page_size=20`. Padrão 20, máximo 100. **Todas as listas são paginadas**, exceto `/platforms/` (lista pequena e fixa). |
| Filtro por status | Aceita um ou mais valores separados por vírgula: `?status=pending,accepted` |
| Rate limit | Qualquer endpoint pode retornar **429** quando o limite de requisições for excedido. |
| Método não suportado | Qualquer rota chamada com um método que ela não aceita retorna **405**. |

### Formato da resposta paginada

```json
{
  "count": 57,
  "next": "https://api.exemplo.com/api/v1/rooms/?page=3",
  "previous": "https://api.exemplo.com/api/v1/rooms/?page=1",
  "results": []
}
```

---

## Status codes usados

| Código | Quando |
|---|---|
| 200 OK | Leitura ou atualização bem-sucedida, com corpo na resposta |
| 201 Created | Recurso criado. Retorna o recurso criado. |
| 204 No Content | Sucesso sem corpo (logout) |
| 400 Bad Request | Dados inválidos: campo obrigatório faltando, formato errado, regra de validação de campo violada, valor único já em uso |
| 401 Unauthorized | Sem token, token inválido ou expirado, ou credenciais erradas no login |
| 403 Forbidden | Autenticado e o recurso é visível, mas o usuário não tem permissão para essa ação |
| 404 Not Found | O recurso não existe **ou** o usuário não tem permissão nem para saber que ele existe |
| 405 Method Not Allowed | O método HTTP não é suportado pela rota (ex.: POST em `/games/`) |
| 409 Conflict | Os dados são válidos, mas conflitam com o **estado** atual de um recurso (sala cheia, pedido duplicado, transição de status inválida) |
| 429 Too Many Requests | Rate limit excedido |

### 400 x 409

- **400**: o problema está **nos dados enviados**. O cliente resolve corrigindo o campo (ex.: `scheduled_at` no passado, `max_players` = 15).
- **409**: o problema está **no estado de um recurso** que o cliente quer manipular. A ação faz sentido, mas não agora (ex.: a sala lotou, o pedido já foi recusado, você já tem um pedido ativo nesta sala).

**Exceção consciente: username e e-mail já em uso são 400.** Tecnicamente dependem do estado do banco, mas:
- para o cliente, são um erro **de um campo do formulário**, corrigido trocando o valor, e devem aparecer junto com os outros erros de validação em `details`;
- é o comportamento padrão do `UniqueValidator` do DRF, e seguir o padrão do framework reduz surpresas.

O 409 fica reservado para conflitos com o **ciclo de vida** de uma Room ou de um JoinRequest.

### 403 x 404

- **Rooms são públicas** para usuários autenticados, então a existência delas não é segredo. Quem não é dono e tenta editar uma sala recebe **403**.
- **JoinRequests são privados**: só o dono da sala e o autor do pedido podem vê-lo. Para qualquer outra pessoa, o pedido **não existe** (404). Responder 403 revelaria que aquele pedido existe.

---

## Decisões de design

### Recursos e verbos na URL

A regra geral é: **a URL identifica um recurso (substantivo) e o método HTTP diz a ação.** Há três casos que merecem explicação:

**1. Ações de JoinRequest viram mudança de estado.** Aceitar, recusar, cancelar, sair e remover membro não têm rotas próprias (`/accept/`, `/leave/`…). Todas são um `PATCH` no status do pedido, controlado pela máquina de estados abaixo. Isso centraliza as regras de transição num só lugar e preserva o histórico.

**2. `/me/` é um recurso singleton.** Representa "o usuário autenticado", que é sempre um só para quem faz a requisição. Por isso fica no singular e sem ID. Usar `/users/{id}/` obrigaria o cliente a saber o próprio ID e abriria espaço para tentar acessar o ID de outra pessoa.

**3. Autenticação é uma exceção assumida.** `register`, `token` e `logout` não são recursos de negócio. São operações sobre credenciais e sessões. Seria possível modelar com substantivos (`POST /users/` para registro, `POST /sessions/` e `DELETE /sessions/current/` para login e logout), mas:
- os nomes `/auth/register/`, `/auth/token/` e `/auth/logout/` são o padrão de mercado e o que qualquer cliente espera encontrar;
- o JWT é stateless, então não existe uma "sessão" de verdade guardada no servidor para ser um recurso;
- as rotas ficam isoladas sob o prefixo `/auth/`, o que deixa claro que é uma área com regras próprias.

A exceção vale **só** para `/auth/`. Nenhuma outra rota da API usa verbos.

### Histórico: nada é apagado

- **Não existe DELETE de sala.** Para encerrar uma sala, o dono a **fecha** (`status: closed`). Assim, o histórico dos jogadores em `/me/requests/` nunca fica com referências quebradas, e e-mails já enviados continuam fazendo sentido.
- **Nenhum JoinRequest é apagado.** Ele só muda de status.
- Na modelagem, isso significa que as FKs para Room e para User devem impedir a exclusão em cascata desse histórico.

### Máquina de estados da Room

| De | Para | Quem pode | Condição | Efeito colateral |
|---|---|---|---|---|
| `open` | `closed` | Dono | Nenhuma | Todos os pedidos `pending` da sala viram `rejected` |
| `closed` | `open` | Dono | `scheduled_at` ainda no futuro | Nenhum. Pedidos recusados no fechamento continuam recusados. |

- Tentar reabrir uma sala com horário já passado retorna **409** (`room_already_started`).
- Mandar o mesmo status atual (ex.: fechar uma sala já fechada) retorna **409** (`invalid_transition`).
- Uma sala **não fecha sozinha** quando o horário passa. O horário é tratado como uma condição: depois de `scheduled_at`, a sala não aceita novos pedidos nem aceites, mesmo estando `open`.

### Máquina de estados do JoinRequest

| De | Para | Quem pode | Significado |
|---|---|---|---|
| `pending` | `accepted` | Dono da sala | Pedido aceito: o jogador vira membro |
| `pending` | `rejected` | Dono da sala | Pedido recusado |
| `pending` | `cancelled` | Autor do pedido | O jogador desistiu antes da resposta |
| `accepted` | `left` | Autor do pedido | O jogador saiu da sala |
| `accepted` | `removed` | Dono da sala | O dono removeu o jogador |

- **Aceitar** exige que a sala esteja `open`, com horário no futuro e com vaga. Caso contrário, retorna **409** (`room_closed`, `room_already_started` ou `room_full`).
- **Recusar, cancelar, sair e remover** são permitidos mesmo com a sala fechada ou com horário passado.
- Qualquer transição fora da tabela retorna **409** (`invalid_transition`).
- Uma transição permitida feita pela pessoa errada (ex.: o dono tentando `cancelled`) retorna **403**.
- `rejected`, `cancelled`, `left` e `removed` são estados **finais**.
- Pedidos **ativos** são os `pending` e `accepted`.

### Aninhamento de recursos

- **JoinRequests ficam aninhados em Rooms** (`/rooms/{room_id}/requests/`) porque um pedido não existe sem a sala. O contexto da sala já vem na URL, o que simplifica a criação e a checagem de permissão.
- **No máximo um nível de aninhamento.** Nada de `/rooms/{id}/requests/{id}/algo/`.
- **`/me/requests/`** lista os pedidos **feitos pelo usuário logado** em todas as salas. Fica sob `/me/` porque é uma visão do próprio usuário. Isso evita um `?user=` que alguém poderia trocar para o ID de outra pessoa.

### Representação de recursos relacionados

Recursos relacionados vêm sempre como **objetos resumidos** (`id` + os campos que uma tela precisa para exibir), nunca só como ID. Assim, nenhuma listagem obriga o cliente a fazer uma requisição extra por item para mostrar um título ou um nome, o que seria um N+1 do lado do cliente.

### Membros da sala

Não existe um endpoint de membros. O **detalhe da sala** (`GET /rooms/{room_id}/`) já inclui a lista de membros, porque é a única tela que precisa dela.

### Segurança da conta

- O login é feito por **username**. O e-mail é usado apenas para notificações.
- Trocar o e-mail exige o envio da **senha atual** (`current_password`) na mesma requisição. Isso impede que alguém com um access token roubado troque o e-mail da conta.
- Recuperação de senha e confirmação de e-mail estão **fora do escopo** desta versão.

### Performance de campos calculados

`players_count` e `slots_left` aparecem em todas as listagens de sala. Eles devem ser calculados **no banco, na mesma query da listagem**, e nunca com uma consulta extra por sala. O mesmo vale para os objetos relacionados: a listagem não pode fazer uma query por item.

---

## Endpoints

### Autenticação

| Método | Rota | Descrição | Permissão | Sucesso | Erros |
|---|---|---|---|---|---|
| POST | `/auth/register/` | Cria uma conta (`username`, `email`, `password`) | Público | 201 | 400 dados inválidos, username ou email já em uso, senha fraca |
| POST | `/auth/token/` | Login com `username` e `password`. Retorna `access` e `refresh` | Público | 200 | 400 campos faltando · 401 credenciais inválidas |
| POST | `/auth/token/refresh/` | Gera um novo `access` a partir do `refresh` | Público | 200 | 400 campo faltando · 401 refresh inválido, expirado ou na blacklist |
| POST | `/auth/logout/` | Invalida o `refresh` (blacklist) | Autenticado | 204 | 400 refresh faltando · 401 sem token ou refresh inválido |

### Usuário logado

| Método | Rota | Descrição | Permissão | Sucesso | Erros |
|---|---|---|---|---|---|
| GET | `/me/` | Dados do usuário logado | Autenticado | 200 | 401 |
| PATCH | `/me/` | Atualiza `bio` e/ou `email`. Trocar o `email` exige `current_password` | Autenticado | 200 | 400 dados inválidos, email já em uso, `current_password` ausente ou incorreta · 401 |
| GET | `/me/requests/` | Pedidos que **eu fiz**, em todas as salas, do mais recente ao mais antigo. Paginado. Aceita `?status=` | Autenticado | 200 | 400 status inválido no filtro · 401 |

`username` não pode ser alterado. Se enviado no PATCH, retorna 400.

### Catálogo

| Método | Rota | Descrição | Permissão | Sucesso | Erros |
|---|---|---|---|---|---|
| GET | `/platforms/` | Lista as plataformas (sem paginação) | Autenticado | 200 | 401 |
| GET | `/games/` | Lista os jogos. Paginado. Filtro `?platform=` e busca `?search=` (parcial, por nome) | Autenticado | 200 | 401 |
| GET | `/games/{game_id}/` | Detalhe do jogo, com as plataformas | Autenticado | 200 | 401 · 404 jogo não existe |

O cadastro de jogos e plataformas é feito pelo **Django Admin**. POST, PATCH ou DELETE nessas rotas retornam **405**.

### Rooms

| Método | Rota | Descrição | Permissão | Sucesso | Erros |
|---|---|---|---|---|---|
| GET | `/rooms/` | Lista as salas, com filtros, busca, ordenação e paginação | Autenticado | 200 | 400 filtro com formato inválido · 401 |
| POST | `/rooms/` | Cria uma sala. O usuário logado vira o dono, e a sala nasce `open` | Autenticado | 201 | 400 dados inválidos, horário no passado, `max_players` fora de 2 a 10, plataforma não suportada pelo jogo · 401 |
| GET | `/rooms/{room_id}/` | Detalhe da sala, com a lista de membros | Autenticado | 200 | 401 · 404 sala não existe |
| PATCH | `/rooms/{room_id}/` | Edita a sala, fecha ou reabre (ver máquina de estados da Room) | Dono | 200 | 400 dados inválidos ou envio de `game`/`platform` · 401 · 403 não é o dono · 404 · 409 transição inválida, reabrir sala com horário passado, `max_players` menor que o número atual de membros |

**Campos editáveis no PATCH:** `title`, `description`, `scheduled_at`, `max_players`, `status`.

- `game` e `platform` **não** podem ser alterados depois da criação, porque os membros entraram numa sala daquele jogo. Se forem enviados, a API retorna **400** em vez de ignorá-los em silêncio, para o cliente não achar que a alteração funcionou.
- Um novo `scheduled_at` também precisa estar no futuro (400).

Não existe DELETE de sala (ver "Histórico: nada é apagado"). DELETE nessa rota retorna **405**.

### JoinRequests

| Método | Rota | Descrição | Permissão | Sucesso | Erros |
|---|---|---|---|---|---|
| POST | `/rooms/{room_id}/requests/` | Pede para entrar na sala. Corpo opcional: `message`. O pedido nasce `pending` | Autenticado, exceto o dono | 201 | 400 mensagem inválida · 401 · 403 é o dono da sala · 404 sala não existe · 409 sala fechada, horário já passou, sala cheia ou já existe pedido ativo |
| GET | `/rooms/{room_id}/requests/` | Lista os pedidos da sala, do mais antigo ao mais recente. Paginado. Aceita `?status=` | Dono | 200 | 400 status inválido no filtro · 401 · 403 não é o dono · 404 sala não existe |
| GET | `/rooms/{room_id}/requests/{request_id}/` | Detalhe de um pedido | Dono ou autor do pedido | 200 | 401 · 404 não existe ou não pertence a você |
| PATCH | `/rooms/{room_id}/requests/{request_id}/` | Muda o status (ver máquina de estados do JoinRequest). Só o campo `status` é aceito | Dono ou autor, conforme a transição | 200 | 400 status ausente, inválido ou envio de outros campos · 401 · 403 transição não permitida para você · 404 não existe ou não pertence a você · 409 transição inválida, ou sala fechada, com horário passado ou cheia ao aceitar |

**Regra de concorrência:** ao aceitar um pedido, a checagem de vaga e a mudança de status precisam acontecer de forma atômica. Dois aceites simultâneos para a última vaga devem resultar em um 200 e um 409, nunca em dois 200. O mesmo vale para dois pedidos simultâneos do mesmo jogador na mesma sala: um 201 e um 409.

**Efeito colateral:** quando um pedido vira `accepted`, o jogador recebe um e-mail enviado de forma assíncrona. A resposta da API não espera o envio.

---

## Filtros, busca e ordenação de `/rooms/`

| Parâmetro | Tipo | Exemplo | Descrição |
|---|---|---|---|
| `game` | ID | `?game=3` | Salas do jogo |
| `platform` | ID | `?platform=1` | Salas da plataforma |
| `status` | `open`, `closed` | `?status=open` | Salas com esse status. Aceita vários valores separados por vírgula |
| `scheduled_after` | data ISO 8601 | `?scheduled_after=2026-12-10T00:00:00-03:00` | Salas marcadas a partir dessa data (inclusive) |
| `scheduled_before` | data ISO 8601 | `?scheduled_before=2026-12-20T00:00:00-03:00` | Salas marcadas até essa data (inclusive) |
| `has_slots` | `true` | `?has_slots=true` | Só salas com vaga |
| `search` | texto | `?search=ranked` | Busca **parcial**, sem diferenciar maiúsculas, em `title` |
| `ordering` | campo | `?ordering=-created_at` | `scheduled_at` ou `created_at`, com `-` para decrescente. Padrão: `scheduled_at` |

Os filtros podem ser combinados: `/rooms/?game=3&platform=1&has_slots=true&ordering=scheduled_at`

Sem filtros, a listagem retorna **todas** as salas, inclusive fechadas e com horário passado. Cabe ao cliente filtrar (ex.: `?status=open&scheduled_after=<agora>`).

---

## Representações

### Room (lista)

```json
{
  "id": 12,
  "title": "Ranked de sexta",
  "game": { "id": 3, "name": "Valorant" },
  "platform": { "id": 1, "name": "PC" },
  "owner": { "id": 7, "username": "lucas" },
  "scheduled_at": "2026-12-12T20:00:00-03:00",
  "max_players": 5,
  "players_count": 3,
  "slots_left": 2,
  "status": "open"
}
```

### Room (detalhe)

Os mesmos campos da lista, mais:

```json
{
  "description": "Só gente com mic. Rank ouro+.",
  "members": [
    { "id": 7, "username": "lucas", "is_owner": true },
    { "id": 9, "username": "ana", "is_owner": false },
    { "id": 15, "username": "pedro", "is_owner": false }
  ],
  "created_at": "2026-12-09T14:30:00-03:00"
}
```

`players_count` conta o dono. `slots_left` = `max_players` − `players_count`.

### JoinRequest

```json
{
  "id": 41,
  "room": {
    "id": 12,
    "title": "Ranked de sexta",
    "game": { "id": 3, "name": "Valorant" },
    "scheduled_at": "2026-12-12T20:00:00-03:00",
    "status": "open"
  },
  "player": { "id": 15, "username": "pedro" },
  "message": "Jogo de duelista, tenho mic",
  "status": "pending",
  "created_at": "2026-12-09T15:02:00-03:00",
  "updated_at": "2026-12-09T15:02:00-03:00"
}
```

### Usuário (`/me/`)

```json
{
  "id": 15,
  "username": "pedro",
  "email": "pedro@exemplo.com",
  "bio": "Main duelista",
  "date_joined": "2026-12-01T10:00:00-03:00"
}
```

---

## Formato de erro

Todos os erros seguem o mesmo formato:

```json
{
  "error": {
    "code": "room_full",
    "message": "A sala não tem mais vagas.",
    "details": {}
  }
}
```

Em erros de validação (400), `details` traz os erros por campo:

```json
{
  "error": {
    "code": "validation_error",
    "message": "Dados inválidos.",
    "details": {
      "scheduled_at": ["A data não pode estar no passado."],
      "max_players": ["Deve estar entre 2 e 10."]
    }
  }
}
```

### Códigos de erro

| `code` | Status | Quando |
|---|---|---|
| `validation_error` | 400 | Dados inválidos, incluindo valor único já em uso |
| `not_authenticated` | 401 | Sem token |
| `authentication_failed` | 401 | Token ou credenciais inválidos |
| `permission_denied` | 403 | Sem permissão para a ação |
| `not_found` | 404 | Recurso não existe ou não está acessível |
| `method_not_allowed` | 405 | Método HTTP não suportado pela rota |
| `room_full` | 409 | Sala sem vagas |
| `room_closed` | 409 | Sala fechada |
| `room_already_started` | 409 | O horário da sala já passou |
| `duplicate_request` | 409 | Já existe pedido ativo do jogador na sala |
| `invalid_transition` | 409 | Mudança de status não permitida a partir do status atual (Room ou JoinRequest) |
| `max_players_below_members` | 409 | Tentativa de reduzir `max_players` abaixo do número de membros |
| `throttled` | 429 | Rate limit excedido |