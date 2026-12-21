# Guia de nivelamento — Semana 0 (opcional)

> **Fora das 24 semanas · 4 a 10 h, conforme o resultado dos testes** · Versão 0.1, 21/12/2026.
> O PDI não presume conhecimento prévio. Faça os testes de bypass abaixo **antes da semana 1**. O que passar, você pula. O que não passar, estude aqui, ou logo antes do módulo que usa aquele conhecimento pela primeira vez.

------------------------------------------------------------------------

## 0. Como usar

1. Faça todos os testes da tabela, cronometrando e **sem consulta**.
2. Marque o resultado no [PROGRESS.md](../../PROGRESS.md) (linha M00).
3. Para cada teste que não passou, siga a trilha correspondente (seções 2 a 8).
4. Refaça o teste no fim da trilha. Passou, está nivelado.

| Pré-requisito | Usado a partir de | Teste de bypass (sem consulta) | Trilha |
|---|---|---|---|
| Terminal Linux/bash | S1 | Em 15 min: navegar por pastas, criar e editar um arquivo, definir uma variável de ambiente, encadear 2 comandos com pipe e achar o processo que usa uma porta. | 2 h |
| Git e GitHub | S1 | Em 30 min: criar um repositório, abrir uma branch, fazer commit, abrir um PR e resolver um conflito de merge. | 2 h |
| TypeScript e Node.js | S1 | Em 45 min: um script tipado que lê um JSON, chama uma API HTTP com `fetch`, usa `async/await`, trata erros e tem 1 teste com Vitest. | 3 h |
| HTTP, REST e JSON | S2 | Explicar métodos, status codes (2xx, 4xx, 5xx), headers e idempotência; fazer uma chamada com `curl` com header de autenticação. | 1 h |
| Docker básico | S4 | Em 20 min: subir um Postgres em contêiner com volume, conectar nele e escrever um `docker-compose.yml` com 2 serviços. | 1,5 h |
| SQL e PostgreSQL | S4 | Em 30 min: criar 2 tabelas relacionadas, inserir dados, fazer um JOIN com filtro e criar um índice. | 1,5 h |
| Python básico | S5 (opcional) e S21 | Em 30 min: um notebook que lê um CSV com pandas, filtra linhas e chama uma função de uma biblioteca instalada com pip. | 1,5 h |

------------------------------------------------------------------------

## 1. Regra da IA tutora

Vale aqui também: você escreve os comandos e o código. Use IA para explicar um conceito ou uma mensagem de erro e para gerar **exercícios** ("me dê 5 exercícios de JOIN com gabarito separado").

------------------------------------------------------------------------

## 2. Terminal Linux/bash

**O que saber:** sistema de arquivos e caminhos (absoluto vs relativo, `~`), comandos básicos (`ls`, `cd`, `pwd`, `mkdir`, `cp`, `mv`, `rm`, `cat`, `less`, `grep`, `find`), redirecionamento (`>`, `>>`, `|`), variáveis de ambiente (`export`, `env`, o arquivo de perfil do shell), permissões (`chmod`), processos (`ps`, `kill`, `lsof -i :PORTA` ou `ss -ltnp`).

**Material:** The Missing Semester of Your CS Education (MIT), aulas "The Shell" e "Shell Tools and Scripting" (missing.csail.mit.edu).

**Exercício:** um script que procura, em uma pasta de logs, as linhas com "ERROR", conta quantas há por arquivo e salva o resultado em `resumo.txt`.

------------------------------------------------------------------------

## 3. Git e GitHub

**O que saber:** o modelo de três áreas (diretório de trabalho, *staging*, histórico), `status`, `add`, `commit`, `log`, `diff`, branches (`switch -c`), `merge` e resolução de conflito, `remote`, `push`, `pull`, pull requests, `.gitignore`, e por que nunca commitar segredos.

**Material:** Pro Git (git-scm.com/book), capítulos 1 a 3; GitHub Docs — Get started (docs.github.com).

**Exercício:** no repositório do PDI, crie uma branch, altere o `PROGRESS.md`, abra um PR para você mesmo e faça o merge. Depois provoque um conflito de propósito e resolva.

------------------------------------------------------------------------

## 4. TypeScript e Node.js

**O que saber:** tipos básicos, interfaces e *type aliases*, *union types*, genéricos simples, `async/await` e Promises, módulos ESM (`import/export`), `package.json` e scripts, tratamento de erros com `try/catch`, `fetch`, leitura de arquivos com `node:fs/promises`, e testes com Vitest.

**Material:** TypeScript Handbook (https://www.typescriptlang.org/docs/handbook/intro.html) e MDN — JavaScript Guide (https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide), seções de Promises e async.

**Exercício:** o próprio teste de bypass, com uma API pública sem autenticação.

------------------------------------------------------------------------

## 5. HTTP, REST e JSON

**O que saber:** métodos (GET, POST, PUT, PATCH, DELETE), status codes por família, headers (`Content-Type`, `Authorization`), corpo JSON, idempotência (por que repetir um GET é seguro e repetir um POST pode não ser), timeouts.

**Material:** MDN — An overview of HTTP e HTTP response status codes (developer.mozilla.org).

**Exercício:** com `curl`, faça GET, POST com corpo JSON e uma chamada com header de autenticação a uma API pública de testes; explique cada status recebido.

------------------------------------------------------------------------

## 6. Docker básico

**O que saber:** imagem vs contêiner, `docker run` (portas, variáveis, volumes), `docker ps`, `logs`, `exec`, `docker compose up/down`, volumes nomeados vs bind mounts.

**Material:** Docker Docs — Get started (docs.docker.com/get-started).

**Exercício:** o próprio teste de bypass. Depois, apague o contêiner e mostre que os dados continuam no volume.

------------------------------------------------------------------------

## 7. SQL e PostgreSQL

**O que saber:** `CREATE TABLE` com chaves primárias e estrangeiras, `INSERT`, `SELECT` com `WHERE`, `ORDER BY`, `GROUP BY`, `JOIN`, índices e por que eles aceleram consultas, transações.

**Material:** PostgreSQL Tutorial oficial (postgresql.org/docs/current/tutorial.html).

**Exercício:** modele `services` e `incidents` do e-commerce fictício, insira 20 incidentes e responda: quantos incidentes por serviço no último mês? Qual serviço teve o incidente mais longo?

------------------------------------------------------------------------

## 8. Python básico

**O que saber:** ambientes virtuais (`venv`), `pip`, tipos básicos, funções, listas e dicionários, notebooks (Jupyter ou Colab) e pandas para ler e filtrar dados.

**Material:** The Python Tutorial oficial (docs.python.org/3/tutorial), capítulos 3 a 6.

**Exercício:** o próprio teste de bypass, com o CSV de incidentes exportado do exercício de SQL.
