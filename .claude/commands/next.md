---
description: Pega a próxima issue do milestone atual e cria a branch dela
argument-hint: "[número da issue (opcional)]"
---

Prepare o início da próxima tarefa do projeto.

## 1. Escolher a issue

- Se um número de issue foi passado ($ARGUMENTS), use essa issue.
- Caso contrário:
  1. Liste os milestones abertos: `gh api repos/{owner}/{repo}/milestones --jq '.[] | {title, number, open_issues}'`
  2. Escolha o milestone de menor número ("Dia N") que ainda tenha issues abertas.
  3. Liste as issues abertas desse milestone: `gh issue list --milestone "<título>" --state open`
  4. Escolha a de menor número que ainda não tenha responsável.

## 2. Conferir o ambiente

- Rode `git status`. Se houver alterações não commitadas, PARE e me avise. Não descarte nada.
- Vá para a main e atualize: `git checkout main && git pull`

## 3. Criar a branch

- Padrão: `<tipo>/<número>-<descrição-curta>`
  - `<tipo>` vem da label da issue: feat, fix, test, docs, chore ou infra (use feat se não houver label).
  - `<descrição-curta>`: 2 a 4 palavras do título, em minúsculas, separadas por hífen, sem acentos.
  - Exemplo: `feat/12-jwt-auth`
- Crie a branch: `git checkout -b <nome>`

## 4. Marcar a issue como em andamento

- Atribua a issue a mim: `gh issue edit <número> --add-assignee @me`
- Se a issue estiver num GitHub Project, mova-a para "In Progress".

## 5. Mostrar a tarefa

Mostre de forma resumida:
- Número, título e milestone da issue
- Os critérios de aceite
- O nome da branch criada
- Quais conceitos de DRF/REST essa tarefa exercita e o link da documentação oficial de cada um

NÃO escreva nenhum código da aplicação e não sugira implementação. Só prepare o terreno.