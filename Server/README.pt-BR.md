# SyStock Backend

[English](README.md) | Português

[![CI](https://github.com/Higur1/SyStock/actions/workflows/ci.yml/badge.svg)](https://github.com/Higur1/SyStock/actions/workflows/ci.yml)
![Node.js](https://img.shields.io/badge/Node.js-20-339933?logo=node.js&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-4.9-3178C6?logo=typescript&logoColor=white)
![Fastify](https://img.shields.io/badge/Fastify-4-000000?logo=fastify&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-5-2D3748?logo=prisma&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)
![Jest](https://img.shields.io/badge/Jest-29-C21325?logo=jest&logoColor=white)

API REST do SyStock, sistema de gerenciamento de estoque feito como TCC na FATEC Zona Leste. Este backend foi a minha parte do projeto. O front em React, feito pela equipe, fica na pasta [Front](../Front), e a visão geral do projeto está no [README principal](../README.pt-BR.md).

## O que ele faz

- Produtos, categorias, fornecedores e lotes, com exclusão lógica em tudo
- Alertas de estoque: produtos vencidos, perto do vencimento, com quantidade baixa e zerados
- Controle de lotes com data de validade e entrada e saída de quantidade
- Fluxo de convite com pré-usuários, para só quem foi convidado conseguir se cadastrar
- Autenticação com JWT e recuperação de senha por e-mail com token
- Logs de auditoria das alterações em produtos

## Tecnologias

| Tecnologia | Para que serve aqui |
| --- | --- |
| Node.js 20 e TypeScript | Ambiente de execução e linguagem |
| Fastify 4 | Servidor HTTP e rotas |
| Prisma 5 | ORM e acesso ao banco |
| SQLite | Banco de dados, em um arquivo só |
| Zod | Validação das requisições |
| JWT e bcryptjs | Autenticação e hash de senha |
| Nodemailer | E-mails de recuperação de senha |
| Jest | Suíte de testes, 189 testes |

## Estrutura do projeto

```
src/
  controllers/   Camada HTTP, um controller por recurso
  service/       Regras de negócio
  models/        Acesso ao banco pelo Prisma
  middleware/    Verificações de autenticação
  routes.ts      As 48 rotas
  testControllers/ e testService/   Suítes de teste do Jest
prisma/
  schema.prisma  Schema do banco
  seed.ts        Dados iniciais
```

## Como rodar

```bash
cd Server
npm install
npx prisma generate
npx prisma db push
npx prisma db seed
npm run dev
```

Antes, crie um arquivo `.env` nesta pasta:

```
PORT=3333
JWTSecret=sua-chave-aqui
EMAIL=seu-email@exemplo.com
PASSWORD=sua-senha-de-email
```

`EMAIL` e `PASSWORD` servem só para enviar os e-mails de recuperação de senha.

## Testes

```bash
npm test
```

189 testes em 13 suítes, cobrindo controllers e services. Os testes de service rodam contra um banco SQLite de verdade, então as tabelas e o seed precisam existir antes, o que os comandos acima já deixam pronto. O GitHub Actions roda a suíte inteira a cada push e pull request.

## Rotas principais

| Recurso | Rotas |
| --- | --- |
| Usuários | `GET /users`, `POST /user`, `PATCH /user`, `DELETE /user/:id`, `POST /auth`, `POST /recovery`, `PUT /reset/password` |
| Pré-usuários | `GET /preusers`, `POST /preuser` |
| Categorias | `GET /categories`, `POST /category`, `PUT /category`, `DELETE /category/:id` |
| Fornecedores | `GET /suppliers`, `POST /supplier`, `PATCH /supplier`, `DELETE /supplier/:id` |
| Produtos | `GET /products`, `POST /product`, `PUT /product`, `DELETE /product/:id` |
| Alertas | `GET /products/expired`, `GET /products/closeToExpiration`, `GET /products/lowQuantity`, `GET /products/zeroStock` |
| Lotes | `GET /batchs`, `POST /batch`, `POST /batch/addQuantity`, `POST /batch/subQuantity`, `DELETE /batch/:id` |
| Entradas | `GET /fill`, `POST /fill` |

48 rotas no total, todas declaradas em `src/routes.ts`.

## Autor

Higor Amaral Hungria
[GitHub](https://github.com/Higur1) | [LinkedIn](https://www.linkedin.com/in/higorhungria)
