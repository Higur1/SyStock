# SyStock Frontend

English | [Português](README.pt-BR.md)

![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![Material UI](https://img.shields.io/badge/Material%20UI-5-007FFF?logo=mui&logoColor=white)
![Redux](https://img.shields.io/badge/Redux-4-764ABC?logo=redux&logoColor=white)
![React Router](https://img.shields.io/badge/React%20Router-6-CA4245?logo=reactrouter&logoColor=white)

Web interface for the SyStock inventory management system, built as a college final project at FATEC Zona Leste. This frontend was built by the team. The backend, my part of the project, lives in the [Server](../../Server) folder, and the full project overview is in the [main README](../../README.md).

## Screens

| Route | Screen |
| --- | --- |
| `/login` | Login, with password recovery |
| `/reset/password/:token` | Password reset from the email link |
| `/home` | Dashboard with stock alerts |
| `/products` | Product list, creation, editing and batches |
| `/categories` | Category management |
| `/suppliers` | Supplier management |
| `/sellRegisters` | Sales records |
| `/history` | Change history |
| `/settings` | User settings |

Every screen except login and password reset requires authentication. The sidebar is the main navigation.

## Tech stack

| Technology | What it does here |
| --- | --- |
| React 18 | Interface, created with Create React App |
| Material UI 5 | Components, icons and theme |
| Redux with redux-thunk | Global state |
| React Router 6 | Screen navigation |
| styled-components and Emotion | Styling |
| react-imask, react-input-mask, react-number-format | Input masks for currency, phone and numbers |
| react-virtuoso and react-virtualized | Long lists without freezing the screen |

## Project structure

```
src/
  pages/       One folder per screen
  components/  Shared components, dialogs and tables
  Service/     Calls to the backend API, one folder per resource
  classes/     Domain classes used by the screens
  hooks/       Custom hooks
  enums/       Shared enumerations
  utils/       Helper functions
  Master.js    Routes and authentication guard
  apiBase.js   Backend address
```

## How to run

The backend needs to be running first. See the [backend README](../../Server/README.md).

```bash
cd Front/systock
npm install
npm start
```

The app opens at `http://localhost:3000`.

Before starting, check `src/apiBase.js`. It holds the backend address and needs to point to where the API is running, for example `localhost:3333` when both run on the same machine.

## Author

Built by the SyStock team as a college final project. Backend by Higor Amaral Hungria.
[GitHub](https://github.com/Higur1) | [LinkedIn](https://www.linkedin.com/in/higorhungria)
