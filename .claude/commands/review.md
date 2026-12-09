---
description: Revisa o código da branch atual sem corrigir nada
argument-hint: "[foco da revisão (opcional), ex.: permissões]"
---

Revise as alterações da branch atual como um desenvolvedor sênior revisando o PR de alguém que está aprendendo.

## 1. Coletar o contexto

- Diff da branch: `git diff main...HEAD`
- Arquivos ainda não commitados: `git status` e `git diff`
- Se o nome da branch tiver o número de uma issue, leia a issue (`gh issue view <número>`) e confira os critérios de aceite.
- Se um foco foi informado ($ARGUMENTS), dê atenção especial a ele.

## 2. Rodar as verificações (se já estiverem configuradas no projeto)

- Lint: `ruff check .`
- Testes: `pytest`
Informe o resultado. Se algo não estiver configurado ainda, só diga isso e siga.

## 3. Avaliar

- **Critérios de aceite:** a issue foi atendida por completo?
- **REST:** verbos, status codes, URLs e formato das respostas estão corretos?
- **DRF:** uso adequado de serializers, views/viewsets, routers, validações e permissões.
- **Segurança:** dados de outros usuários vazando, permissões faltando, segredos no código.
- **Banco e performance:** queries N+1, falta de select_related/prefetch_related, constraints e índices.
- **Testes:** o que ficou sem teste, principalmente os casos de erro e de acesso negado.
- **Legibilidade:** nomes, organização e código duplicado.

## 4. Responder

Agrupe por gravidade:
- 🔴 **Precisa corrigir** (bug, falha de segurança, critério de aceite não atendido)
- 🟡 **Deveria melhorar** (boa prática, performance, teste faltando)
- 🟢 **Sugestão** (estilo, legibilidade)

Para cada ponto, informe:
1. **Onde:** arquivo e linha
2. **O quê:** o problema
3. **Por quê:** a consequência e o conceito por trás
4. **Dica:** uma pista do caminho e o link da documentação oficial

Termine com um resumo curto do que ficou bom.

## Regras

- NÃO escreva a correção e não mostre o código corrigido. Dê dicas, não respostas.
- NÃO altere nenhum arquivo.
- Se eu pedir explicitamente para ver um exemplo, mostre um exemplo genérico de outro contexto, não a solução para o meu código.