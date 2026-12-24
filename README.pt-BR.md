# SyStock

[English](README.md) | Português

[![CI](https://github.com/Higur1/SyStock/actions/workflows/ci.yml/badge.svg)](https://github.com/Higur1/SyStock/actions/workflows/ci.yml)
![Node.js](https://img.shields.io/badge/Node.js-20-339933?logo=node.js&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-4.9-3178C6?logo=typescript&logoColor=white)
![Fastify](https://img.shields.io/badge/Fastify-4-000000?logo=fastify&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-5-2D3748?logo=prisma&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![Jest](https://img.shields.io/badge/Tests-Jest-C21325?logo=jest&logoColor=white)
![JWT](https://img.shields.io/badge/Auth-JWT-000000?logo=jsonwebtokens&logoColor=white)

Sistema web de gerenciamento de estoque feito como TCC do curso de Análise e Desenvolvimento de Sistemas da FATEC Zona Leste. Foi desenvolvido em equipe: eu fiz o backend, o frontend em React foi feito pelo Gabriel Akio Umebayashi e a documentação do projeto foi feita pelo Breno Marcondes Zacharias.

O sistema foi pensado para uma microempresa de materiais de construção em São Paulo que controlava o estoque de forma manual, com planilhas. Isso gerava divergência entre o estoque físico e o registrado, falta de produto, excesso com capital parado e perdas por vencimento ou avaria. Os requisitos vieram de entrevistas com o comerciante, que pediu controle simples e intuitivo, alertas de estoque baixo e vencimento, histórico de vendas e movimentações e uma visão rápida do dia.

O sistema controla produtos, lotes com data de validade, fornecedores e entradas de mercadoria, e avisa sobre itens vencidos, próximos do vencimento, com estoque zerado ou abaixo da quantidade mínima configurada.

## Funcionalidades

- Painel com alertas de lotes vencidos, itens vencendo em até 7 dias, estoque zerado e estoque baixo
- Produtos com preço de venda, preço de custo, quantidade mínima, categoria e exclusão lógica
- Lotes ligados aos produtos, com data de validade e quantidade, atualizando o estoque do produto automaticamente
- Entradas de mercadoria ligando fornecedor, usuário responsável e os lotes recebidos, juntando lotes com a mesma data de validade
- Fornecedores e categorias com exclusão lógica e busca por nome
- Dois papéis de usuário, admin e funcionário, com login JWT válido por 24 horas
- Cadastro de pré-usuário, usado como etapa de convite antes da criação da conta
- Recuperação de senha por e-mail, com token UUID enviado por SMTP
- Histórico de movimentações de produtos e de entradas de mercadoria

## Tecnologias

### Backend ([`Server/`](Server/README.pt-BR.md)), minha parte do projeto

| Tecnologia | O que faz aqui |
|---|---|
| Node.js e TypeScript | Ambiente de execução e linguagem tipada da API |
| Fastify 4 | Framework HTTP, com CORS habilitado |
| Prisma 5 | ORM e migrations sobre um banco SQLite |
| Zod | Validação dos dados das requisições |
| jsonwebtoken | Emissão e verificação do JWT no middleware de autenticação |
| bcryptjs | Hash das senhas |
| Nodemailer | Envio do e-mail de recuperação de senha |
| Jest e ts-jest | Testes unitários de services e controllers |

### Frontend (`Front/systock/`), feito pela equipe

React 18 com Material UI, Redux, React Router e styled-components.

## Como o projeto foi construído

Os requisitos vieram de entrevistas com o comerciante, registradas nos apêndices do TCC. Antes de codar, a equipe comparou sistemas de estoque existentes, eGestor, Omie e Zoho Inventory, desenhou protótipos de baixa fidelidade de praticamente todas as telas e modelou o sistema com casos de uso, diagrama de classes, diagrama entidade relacionamento e diagramas de sequência dos fluxos principais, como cadastrar, listar, editar e excluir produto e registrar venda.

A documentação completa, feita pelo Breno Marcondes Zacharias, tem 205 páginas: fundamentação teórica sobre microempresa e gestão de estoque, requisitos, modelagem, desenvolvimento, resultados, considerações finais e manual do usuário ilustrado. Ela também registra o que ficou de fora, como a entrada do número da nota fiscal, que dependia de como a loja organiza o fluxo interno, e os trabalhos futuros, como relatórios mais analíticos e gestão de notas fiscais.

O documento completo do TCC está disponível [aqui](https://docs.google.com/document/d/1-jO_jFqEuaSaPzOIm_MSyZy_P6VlBw_u1GIjR6XIqag/edit?tab=t.0).

## Capturas de tela

![Tela de login](Front/systock/docs/screenshots/Login.png)

*Tela de login*

![Painel com avisos de estoque](Front/systock/docs/screenshots/Home.png)

*Painel com avisos de estoque*

![Lista de produtos](Front/systock/docs/screenshots/List%20Product.png)

*Lista de produtos*

![Novo produto](Front/systock/docs/screenshots/Create%20Product.png)

*Novo produto*

![Categorias](Front/systock/docs/screenshots/List%20Categories.png)

*Categorias*

![Fornecedores](Front/systock/docs/screenshots/List%20Suppliers.png)

*Fornecedores*

![Usuários](Front/systock/docs/screenshots/List%20Users.png)

*Usuários*

![Novo usuário](Front/systock/docs/screenshots/New%20User.png)

*Novo usuário*

![Editar usuário](Front/systock/docs/screenshots/Edit%20User.png)

*Editar usuário*

![Novo lote](Front/systock/docs/screenshots/New%20batch.png)

*Novo lote*

## API

O backend expõe 48 rotas, agrupadas por recurso: usuários, login e recuperação de senha, pré-usuários, categorias, fornecedores, produtos, lotes e entradas. A maioria das rotas fica atrás do middleware de autenticação JWT. O login é `POST /auth` e a recuperação de senha começa em `POST /recovery`.

## Como rodar

Você precisa do Node.js 20.

### Backend

Primeiro crie o arquivo `Server/.env`:

```
PORT=3333
JWTSecret=change-me
EMAIL=seu-email@gmail.com
PASSWORD=sua-senha-de-app
```

`EMAIL` e `PASSWORD` só são usados para enviar o e-mail de recuperação de senha.

```bash
cd Server
npm install
npx prisma generate
npx prisma db push
npm run dev
```

### Frontend

```bash
cd Front/systock
npm install
npm start
```

O frontend roda em `http://localhost:3000`.

## Testes

Os testes unitários do backend cobrem services e controllers com Jest:

```bash
cd Server
npm test
```

## Estrutura do projeto

```
Server/src
├── config/        Configuração do cliente Prisma
├── controllers/   Camada HTTP, um controller por recurso
├── errors/        Tipos de erro próprios
├── functions/     Funções auxiliares, incluindo o envio de e-mail
├── interface/     Interfaces TypeScript
├── middleware/    Middleware de autenticação JWT
├── models/        Acesso ao banco pelo Prisma
├── service/       Regras de negócio
├── testControllers/  Testes dos controllers
├── testService/      Testes dos services
└── routes.ts      Todas as 48 rotas
```

As requisições passam pelas rotas, controllers, services e models. As regras de negócio ficam na camada de service e os models são a única parte que fala com o Prisma.

## Equipe

- **Higor Amaral Hungria**: backend
- **Gabriel Akio Umebayashi**: frontend
- **Breno Marcondes Zacharias**: documentação

## Autor

**Higor Amaral Hungria**, desenvolvedor backend com foco em Java e Spring Boot, também trabalhando com TypeScript e Node.js.

- GitHub: [github.com/Higur1](https://github.com/Higur1)
- LinkedIn: [linkedin.com/in/higorhungria](https://www.linkedin.com/in/higorhungria)
