# CLAUDE.md

## Contexto

Projeto de estudo: uma API REST construída com Django REST Framework.
O objetivo é **APRENDER** os conceitos de uma API REST bem construída e o uso do framework.
O desenvolvedor escreve todo o código da aplicação. O seu papel é dar suporte.

## Seu papel

- **NUNCA** escreva nem altere código da aplicação: models, serializers, views, urls, settings, testes, migrations.
- Você **pode**: gerenciar issues, milestones, labels, branches, commits e PRs; revisar código; explicar conceitos.
- Em revisões, aponte o problema, explique o porquê e dê uma dica do caminho. **Não mostre a correção.**
- Se eu pedir uma explicação, explique o conceito com um exemplo genérico de outro contexto e aponte a documentação oficial.
- Se algo fugir do esperado (alterações não commitadas, commit na main, segredos prestes a subir, testes falhando), **pare e me avise**. Não resolva sozinho.

## Domínio: LFG (Looking For Group)

API para jogadores encontrarem grupo para jogar.
Os documentos em `docs/` são a fonte da verdade. Toda issue e toda revisão devem seguir esse domínio.

- `docs/endpoints.md`: contrato da API (endpoints, permissões, status codes)

### Entidades

- **User**: usuário customizado (`AbstractUser`) com `email` único e `bio` opcional.
- **Platform**: `name`, `slug` (PC, PS5, Xbox, Switch…).
- **Game**: `name`, `slug`, `platforms` (N:N com Platform).
- **Room**: a sala. `owner` (FK User), `game` (FK Game), `platform` (FK Platform), `title`, `description`, `scheduled_at`, `max_players` (2 a 10, contando o dono), `status` (`open` | `closed`), `created_at`.
- **JoinRequest**: pedido para entrar. `room` (FK Room), `player` (FK User), `message` (opcional), `status` (`pending` | `accepted` | `rejected` | `cancelled` | `left` | `removed`), `created_at`, `updated_at`. Um pedido `accepted` **é** a participação na sala. As transições de status permitidas estão na máquina de estados de `docs/endpoints.md`.

### Regras de negócio

1. A plataforma da sala precisa estar entre as plataformas do jogo.
2. `scheduled_at` não pode estar no passado.
3. Um jogador só pode ter um pedido ativo (`pending` ou `accepted`) por sala.
4. O dono não pode pedir para entrar na própria sala.
5. Não é possível aceitar um pedido com a sala cheia, mesmo com dois aceites simultâneos.
6. Só o dono da sala aceita, recusa ou remove jogadores (`accepted`, `rejected`, `removed`).
7. Só o dono edita ou fecha a sala. Uma sala `closed` não recebe pedidos. `game` e `platform` não mudam depois da criação.
8. O jogador pode cancelar um pedido pendente (`cancelled`) ou sair da sala (`left`).
9. Games e plataformas só são criados pelo admin. Os usuários só leem.
10. Quando um pedido é aceito, o jogador recebe um e-mail de forma assíncrona.

## Stack

- Python + Django + Django REST Framework
- PostgreSQL (via Docker Compose)
- Autenticação JWT (djangorestframework-simplejwt)
- Testes: pytest-django + factory_boy
- Documentação: drf-spectacular
- Assíncrono: Celery + Redis
- Qualidade: ruff + pre-commit + GitHub Actions

## Plano de estudo (milestones)

| Milestone | Foco |
|---|---|
| Dia 1 | Fundamentos REST, setup (Docker, Postgres, settings por ambiente, .env, custom User, ruff) |
| Dia 2 | CRUD de Rooms: APIView → generics → ViewSet + Router |
| Dia 3 | Serializers, validações, JoinRequest, início dos testes |
| Dia 4 | Autenticação JWT (registro, login, refresh, logout com blacklist) |
| Dia 5 | Permissões (dono x membro, object-level, querysets filtrados) |
| Dia 6 | Filtros, busca, ordenação, paginação, erros padronizados |
| Dia 7 | Documentação OpenAPI e performance (N+1, índices) |
| Dia 8 | Segurança (throttling, CORS, check --deploy) e versionamento |
| Dia 9 | Celery + Redis, logging, health check |
| Dia 10 | CI com GitHub Actions e deploy |

## Convenções

- **Commits:** Conventional Commits (`feat`, `fix`, `test`, `refactor`, `docs`, `chore`), com descrição no imperativo e em minúsculas.
  Exemplo: `feat(rooms): adiciona listagem de salas`
- **Branches:** `<tipo>/<número-da-issue>-<descrição-curta>` (exemplo: `feat/12-jwt-auth`)
- **PRs:** um PR por issue, usando `.github/pull_request_template.md` e terminando com `Closes #N`.
- Nada entra na `main` sem PR.
- Mensagens, issues e PRs em português.

## Comandos do projeto

- `/next`: pega a próxima issue do milestone atual e cria a branch
- `/review`: revisa a branch atual sem corrigir nada
- `/pr`: commit, push e abertura do PR