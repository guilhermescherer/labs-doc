# CLAUDE.md

Instruções para o Claude ao trabalhar neste repositório.

## O que é este repositório

`labs-doc` é o repositório de estudos de arquitetura do Guilherme. Ele organiza os projetos de estudo derivados do backlog do `mercatus-doc`, mais os temas que o mercado pede.

## Arquivos

- `README.md`: arquivo principal. Tem os projetos ativos, os pausados e as dependências entre projetos. É o índice do repositório.
- `cloud.md`: notas do projeto 8, Nuvem, IaC e operação.
- `CLAUDE.md`: este arquivo.

## Regras de conteúdo

- Escrever em português.
- Cada projeto tem uma tabela com três colunas: item, origem e status.
- Origem usa um destes valores: **backlog**, **roadmap** (com a fase), **tecnologia**, **mercado** ou **pedido do usuário**.
- Projetos pausados não são marcados como concluídos. Ficam como pausados, com os itens listados.
- Projetos pausados: Kafka (P-K), Saga (P-S) e OAuth2/Keycloak (P-A).
- Docker e REST não viram projetos de estudo, porque o Guilherme já domina os dois. Eles só entram como dependência, quando for o caso.
- Quando um item depende de outro projeto, a dependência vai na seção "Dependências entre projetos" do `README.md`.

## Regras de git

- Branch principal: `main`.
- Commit só quando o Guilherme pedir. Ao commitar, usar `tipo: título curto` em inglês, sem corpo, como `docs: add cloud notes`.
- Antes de commitar, conferir o `git status` e incluir só os arquivos alterados na tarefa.
