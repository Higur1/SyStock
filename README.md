# SyStock

English | [Português](README.pt-BR.md)

[![CI](https://github.com/Higur1/SyStock/actions/workflows/ci.yml/badge.svg)](https://github.com/Higur1/SyStock/actions/workflows/ci.yml)
![Node.js](https://img.shields.io/badge/Node.js-20-339933?logo=node.js&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-4.9-3178C6?logo=typescript&logoColor=white)
![Fastify](https://img.shields.io/badge/Fastify-4-000000?logo=fastify&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-5-2D3748?logo=prisma&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![Jest](https://img.shields.io/badge/Tests-Jest-C21325?logo=jest&logoColor=white)
![JWT](https://img.shields.io/badge/Auth-JWT-000000?logo=jsonwebtokens&logoColor=white)

Web inventory management system built as the final project (TCC) of the Systems Analysis and Development course at FATEC Zona Leste. It was developed by a team: I built the backend, the React frontend was built by Gabriel Akio Umebayashi, and the project documentation was written by Breno Marcondes Zacharias.

The system was designed for a small building materials store in São Paulo that controlled its stock manually, with spreadsheets. That caused differences between the physical and recorded stock, missing products, excess stock with money tied up in it, and losses from expired or damaged items. The requirements came from interviews with the store owner, who asked for simple and intuitive control, low stock and expiration alerts, sales and movement history, and a quick view of the day.

The system tracks products, batches with expiration dates, suppliers and stock entries, and warns about items that are expired, close to expiring, out of stock or below the configured minimum quantity.

## Features

- Dashboard with alerts for expired batches, items expiring within 7 days, zero stock and low stock
- Products with sale price, cost price, minimum quantity, category and soft delete
- Batches linked to products, with expiration date and quantity, updating the product stock automatically
- Stock entries (fills) linking supplier, responsible user and the batches received, merging batches with the same expiration date
- Suppliers and categories with soft delete and search by name
- Two user roles, admin and employee, with JWT login valid for 24 hours
- Pre-user registration flow, used as an invitation step before the account is created
- Password recovery by email, with a UUID token sent through SMTP
- Audit logs for product movements and stock entries

## Tech stack

### Backend ([`Server/`](Server/README.md)), my part of the project

| Technology | What it does here |
|---|---|
| Node.js and TypeScript | Runtime and typed language of the API |
| Fastify 4 | HTTP framework, with CORS enabled |
| Prisma 5 | ORM and migrations over a SQLite database |
| Zod | Validation of request payloads |
| jsonwebtoken | JWT issuing and verification in the auth middleware |
| bcryptjs | Password hashing |
| Nodemailer | Sends the password recovery email |
| Jest and ts-jest | Unit tests for services and controllers |

### Frontend (`Front/systock/`), built by the team

React 18 with Material UI, Redux, React Router and styled-components.

## How the project was built

The requirements came from interviews with the store owner, documented in the TCC appendices. Before coding, the team compared existing inventory systems, eGestor, Omie and Zoho Inventory, drew low fidelity prototypes of practically every screen, and modeled the system with use cases, a class diagram, an entity relationship diagram and sequence diagrams for the main flows, such as creating, listing, editing and deleting products and registering a sale.

The full documentation, written by Breno Marcondes Zacharias, has 205 pages: theoretical background on small businesses and stock management, requirements, modeling, development, results, final considerations and an illustrated user manual. It also records what was left out, such as invoice number entry, which depended on how the store organizes its internal flow, and future work, such as more analytical reports and invoice management.

The full TCC document is available [here](https://docs.google.com/document/d/1-jO_jFqEuaSaPzOIm_MSyZy_P6VlBw_u1GIjR6XIqag/edit?tab=t.0).

## Screenshots

![Login](Front/systock/docs/screenshots/Login.png)

*Login*

![Dashboard with stock alerts](Front/systock/docs/screenshots/Home.png)

*Dashboard with stock alerts*

![Product list](Front/systock/docs/screenshots/List%20Product.png)

*Product list*

![New product](Front/systock/docs/screenshots/Create%20Product.png)

*New product*

![Categories](Front/systock/docs/screenshots/List%20Categories.png)

*Categories*

![Suppliers](Front/systock/docs/screenshots/List%20Suppliers.png)

*Suppliers*

![Users](Front/systock/docs/screenshots/List%20Users.png)

*Users*

![New user](Front/systock/docs/screenshots/New%20User.png)

*New user*

![Edit user](Front/systock/docs/screenshots/Edit%20User.png)

*Edit user*

![New batch](Front/systock/docs/screenshots/New%20batch.png)

*New batch*

## API

The backend exposes 48 routes, grouped by resource: users, login and password recovery, pre-users, categories, suppliers, products, batches and fills. Most routes sit behind the JWT auth middleware. Login is `POST /auth` and password recovery starts at `POST /recovery`.

## Getting started

You need Node.js 20.

### Backend

Create a `Server/.env` file first:

```
PORT=3333
JWTSecret=change-me
EMAIL=your-email@gmail.com
PASSWORD=your-app-password
```

`EMAIL` and `PASSWORD` are only used to send the password recovery email.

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

The frontend runs at `http://localhost:3000`.

## Tests

Backend unit tests cover services and controllers with Jest:

```bash
cd Server
npm test
```

## Project structure

```
Server/src
├── config/        Prisma client setup
├── controllers/   HTTP layer, one controller per resource
├── errors/        Custom error types
├── functions/     Helpers, including the mail sender
├── interface/     TypeScript interfaces
├── middleware/    JWT auth middleware
├── models/        Database access through Prisma
├── service/       Business rules
├── testControllers/  Controller tests
├── testService/      Service tests
└── routes.ts      All 48 routes
```

Requests flow from routes to controllers, then services, then models. Business rules live in the service layer, and the models are the only part that talks to Prisma.

## Team

- **Higor Amaral Hungria**: backend
- **Gabriel Akio Umebayashi**: frontend
- **Breno Marcondes Zacharias**: documentation

## Author

**Higor Amaral Hungria**, backend developer focused on Java and Spring Boot, also working with TypeScript and Node.js.

- GitHub: [github.com/Higur1](https://github.com/Higur1)
- LinkedIn: [linkedin.com/in/higorhungria](https://www.linkedin.com/in/higorhungria)
