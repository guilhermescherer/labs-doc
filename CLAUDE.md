# CLAUDE.md

Instruções para o Claude ao trabalhar neste repositório.

## O que é este repositório

`labs-doc` é o repositório de estudos de arquitetura do Guilherme. Ele organiza os projetos de estudo, os temas que o mercado pede e as dependências entre eles. Este repositório não tem relação com outros repositórios do Guilherme: não referencie outros projetos nem seus documentos.

## Arquivos

- `README.md`: arquivo principal. Tem os projetos ativos, os pausados e as dependências entre projetos. É o índice do repositório.
- `CLAUDE.md`: este arquivo.

## Regras de conteúdo

- Escrever em português.
- Cada projeto tem uma tabela com três colunas: item, origem e status.
- Origem usa um destes valores: **estudo**, **mercado** ou **pedido do usuário**.
- Projetos pausados não são marcados como concluídos. Ficam como pausados, com os itens listados.
- Projetos pausados: Kafka (P-K), Saga (P-S) e OAuth2/Keycloak (P-A).
- Docker e REST não viram projetos de estudo, porque o Guilherme já domina os dois. Eles só entram como dependência, quando for o caso.
- Quando um item depende de outro projeto, a dependência vai na seção "Dependências entre projetos" do `README.md`.

## Regras de git

- Branch principal: `main`.
- Commit só quando o Guilherme pedir. Ao commitar, usar `tipo: título curto` em inglês, sem corpo, como `docs: update study map`.
- Antes de commitar, conferir o `git status` e incluir só os arquivos alterados na tarefa.
