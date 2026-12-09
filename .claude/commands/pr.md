---
description: Faz commit, push e abre o PR seguindo as convenções do projeto
argument-hint: "[contexto extra para a descrição (opcional)]"
---

Prepare e abra o Pull Request da branch atual.

## 1. Conferências

- Se a branch atual for a `main`, PARE e me avise. Nunca faça commit direto na main.
- Pegue o número da issue no nome da branch (ex.: `feat/12-jwt-auth` → issue #12) e leia a issue: `gh issue view <número>`
- Se lint (`ruff check .`) e testes (`pytest`) já estiverem configurados, rode os dois. Se algo falhar, PARE e mostre o erro. Não corrija.

## 2. Commit

- Veja o que mudou: `git status` e `git diff`
- Se houver arquivos que não deveriam ir para o repositório (.env, __pycache__, arquivos do banco, segredos), PARE e me avise.
- Escreva a mensagem no padrão Conventional Commits:
  - `<tipo>(<escopo opcional>): <descrição no imperativo, em minúsculas>`
  - Tipos: feat, fix, test, refactor, docs, chore
  - Exemplo: `feat(auth): adiciona autenticação jwt com refresh token`
- Se as mudanças forem de naturezas diferentes, sugira dividir em mais de um commit.
- **Mostre a(s) mensagem(ns) de commit e os arquivos incluídos e espere minha confirmação antes de commitar.**

## 3. Push

- `git push -u origin <branch>`

## 4. Abrir o PR

- Título: igual à mensagem do commit principal.
- Descrição: preencha o template de `.github/pull_request_template.md`:
  - **O que muda:** lista objetiva das alterações
  - **Por quê:** o objetivo, com base na issue
  - **Como testar:** passos concretos (endpoints, comandos, exemplos de requisição)
  - **Checklist:** marque só o que foi realmente feito
  - `Closes #<número>` no final
- Use também o contexto extra, se foi informado: $ARGUMENTS
- Crie o PR: `gh pr create --base main --title "<título>" --body "<descrição>"`
- Se a issue tiver milestone, use o mesmo no PR (`--milestone`).

## 5. Finalizar

Mostre o link do PR e lembre-me de esperar o CI e revisar o diff antes de fazer o merge.

NÃO altere nenhum código da aplicação neste processo.