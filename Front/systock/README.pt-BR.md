# SyStock Frontend

[English](README.md) | Português

![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![Material UI](https://img.shields.io/badge/Material%20UI-5-007FFF?logo=mui&logoColor=white)
![Redux](https://img.shields.io/badge/Redux-4-764ABC?logo=redux&logoColor=white)
![React Router](https://img.shields.io/badge/React%20Router-6-CA4245?logo=reactrouter&logoColor=white)

Interface web do SyStock, sistema de gerenciamento de estoque feito como TCC na FATEC Zona Leste. O backend fica na pasta [Server](../../Server), e a visão geral do projeto está no [README principal](../../README.pt-BR.md).

## Telas

| Rota | Tela |
| --- | --- |
| `/login` | Login, com recuperação de senha |
| `/reset/password/:token` | Redefinição de senha pelo link do e-mail |
| `/home` | Painel com os alertas de estoque |
| `/products` | Lista de produtos, cadastro, edição e lotes |
| `/categories` | Gerenciamento de categorias |
| `/suppliers` | Gerenciamento de fornecedores |
| `/sellRegisters` | Registro de vendas |
| `/history` | Histórico de alterações |
| `/settings` | Configurações do usuário |

Todas as telas, menos login e redefinição de senha, exigem autenticação. A barra lateral é a navegação principal.

## Capturas de tela

![Login](docs/screenshots/login.png)

*Login*

![Painel com avisos de estoque](docs/screenshots/dashboard-resumo.png)

*Painel com avisos de estoque*

![Movimentações no painel](docs/screenshots/dashboard-movimentacoes.png)

*Movimentações no painel*

![Lista de produtos](docs/screenshots/produtos.png)

*Lista de produtos*

![Novo produto](docs/screenshots/novo-produto.png)

*Novo produto*

![Detalhe do produto](docs/screenshots/produto-detalhe.png)

*Detalhe do produto*

![Movimentações de estoque](docs/screenshots/movimentacoes.png)

*Movimentações de estoque*

![Registros de venda](docs/screenshots/vendas.png)

*Registros de venda*

![Relatórios](docs/screenshots/relatorios.png)

*Relatórios*

## Tecnologias

| Tecnologia | Para que serve aqui |
| --- | --- |
| React 18 | Interface, criada com Create React App |
| Material UI 5 | Componentes, ícones e tema |
| Redux com redux-thunk | Estado global |
| React Router 6 | Navegação entre telas |
| styled-components e Emotion | Estilização |
| react-imask, react-input-mask, react-number-format | Máscaras de moeda, telefone e números |
| react-virtuoso e react-virtualized | Listas longas sem travar a tela |

## Estrutura do projeto

```
src/
  pages/       Uma pasta por tela
  components/  Componentes compartilhados, diálogos e tabelas
  Service/     Chamadas à API do backend, uma pasta por recurso
  classes/     Classes de domínio usadas pelas telas
  hooks/       Hooks próprios
  enums/       Enumerações compartilhadas
  utils/       Funções auxiliares
  Master.js    Rotas e proteção de autenticação
  apiBase.js   Endereço do backend
```

## Como rodar

O backend precisa estar rodando antes. Veja o [README do backend](../../Server/README.pt-BR.md).

```bash
cd Front/systock
npm install
npm start
```

O aplicativo abre em `http://localhost:3000`.

Antes de iniciar, confira o `src/apiBase.js`. Ele guarda o endereço do backend e precisa apontar para onde a API está rodando, por exemplo `localhost:3333` quando os dois rodam na mesma máquina.

## Autoria

Gabriel Akio

Front feito como parte do TCC do SyStock.
[GitHub](https://github.com/akio1g) | [LinkedIn](https://www.linkedin.com/in/gabriel-umebayashi/)
