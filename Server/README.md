# SyStock Backend

English | [Português](README.pt-BR.md)

[![CI](https://github.com/Higur1/SyStock/actions/workflows/ci.yml/badge.svg)](https://github.com/Higur1/SyStock/actions/workflows/ci.yml)
![Node.js](https://img.shields.io/badge/Node.js-20-339933?logo=node.js&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-4.9-3178C6?logo=typescript&logoColor=white)
![Fastify](https://img.shields.io/badge/Fastify-4-000000?logo=fastify&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-5-2D3748?logo=prisma&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)
![Jest](https://img.shields.io/badge/Jest-29-C21325?logo=jest&logoColor=white)

REST API for the SyStock inventory management system, built as a college final project at FATEC Zona Leste. This backend was my part of the project. The React frontend, built by the team, lives in the [Front](../Front) folder, and the full project overview is in the [main README](../README.md).

## What it does

- Products, categories, suppliers and batches, with soft delete across the board
- Stock alerts: expired products, products close to expiration, low quantity and zero stock
- Batch control with expiration dates and quantity in and out
- User invite flow with pre-users, so only invited people can register
- JWT authentication and password recovery by email with a token
- Audit logs for product changes

## Tech stack

| Technology | What it does here |
| --- | --- |
| Node.js 20 and TypeScript | Runtime and language |
| Fastify 4 | HTTP server and routing |
| Prisma 5 | ORM and database access |
| SQLite | Database, in a single file |
| Zod | Request validation |
| JWT and bcryptjs | Authentication and password hashing |
| Nodemailer | Password recovery emails |
| Jest | Test suite, 189 tests |

## Project structure

```
src/
  controllers/   HTTP layer, one controller per resource
  service/       Business rules
  models/        Database access through Prisma
  middleware/    Authentication checks
  routes.ts      All 48 routes
  testControllers/ and testService/   Jest test suites
prisma/
  schema.prisma  Database schema
  seed.ts        Initial data
```

## How to run

```bash
cd Server
npm install
npx prisma generate
npx prisma db push
npx prisma db seed
npm run dev
```

Create a `.env` file in this folder first:

```
PORT=3333
JWTSecret=your-secret-here
EMAIL=your-email@example.com
PASSWORD=your-email-password
```

`EMAIL` and `PASSWORD` are only used to send password recovery emails.

## Tests

```bash
npm test
```

189 tests in 13 suites, covering controllers and services. The service tests run against a real SQLite database, so the tables and the seed need to exist first, which the commands above already set up. GitHub Actions runs the whole suite on every push and pull request.

## Main routes

| Resource | Routes |
| --- | --- |
| Users | `GET /users`, `POST /user`, `PATCH /user`, `DELETE /user/:id`, `POST /auth`, `POST /recovery`, `PUT /reset/password` |
| Pre-users | `GET /preusers`, `POST /preuser` |
| Categories | `GET /categories`, `POST /category`, `PUT /category`, `DELETE /category/:id` |
| Suppliers | `GET /suppliers`, `POST /supplier`, `PATCH /supplier`, `DELETE /supplier/:id` |
| Products | `GET /products`, `POST /product`, `PUT /product`, `DELETE /product/:id` |
| Alerts | `GET /products/expired`, `GET /products/closeToExpiration`, `GET /products/lowQuantity`, `GET /products/zeroStock` |
| Batches | `GET /batchs`, `POST /batch`, `POST /batch/addQuantity`, `POST /batch/subQuantity`, `DELETE /batch/:id` |
| Fills | `GET /fill`, `POST /fill` |

48 routes in total, all declared in `src/routes.ts`.

## Author

Higor Amaral Hungria
[GitHub](https://github.com/Higur1) | [LinkedIn](https://www.linkedin.com/in/higorhungria)
