# User Login: Node.js + Sequelize + React + Material UI

![Node.js](https://img.shields.io/badge/Node.js-18-339933?logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-4-000000?logo=express&logoColor=white)
![Sequelize](https://img.shields.io/badge/Sequelize-6-52B0E7?logo=sequelize&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![MUI](https://img.shields.io/badge/Material%20UI-5-007FFF?logo=mui&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)

Aplicação **full stack** de **autenticação de usuários** com API REST em **Node.js + Express**, ORM **Sequelize** com **PostgreSQL**, autenticação via **JWT** e front-end em **React 18** com **Material UI**. Todo o ambiente (API, front-end e banco) sobe com **Docker Compose**.

## Funcionalidades

- **CRUD completo de usuários** (criar, listar, buscar, atualizar e remover).
- **Filtro de usuários por nome** (`GET /users?name=...`).
- **Login** com geração de token **JWT**.
- **Senhas criptografadas** com bcrypt.
- **Middleware de autenticação** que valida o token JWT nas rotas protegidas.
- **Respostas padronizadas** em toda a API (`success`, `status`, `message`, `data`).
- **Configuração por variáveis de ambiente** (`dotenv`).
- **Migrations** com Sequelize CLI e sincronização automática dos models.
- No front-end:
  - Tela de **login** com Material UI e validação de erros.
  - **Layout** com TopBar, SideBar (Drawer responsivo) e tema customizado.
  - **Rotas privadas** com React Router v6 e token salvo no `localStorage`.
  - **Camada de serviços** (`GenericService` / `AuthService`) centralizando as chamadas HTTP com Axios.

## Arquitetura

```
┌─────────────────────────┐   HTTP + JWT   ┌───────────────────────────┐   Sequelize   ┌──────────────┐
│ Front-end (React + MUI) │ ─────────────► │ API (Node.js + Express)   │ ────────────► │ PostgreSQL   │
│ :3000                   │                │ :3001                     │               │ :5432        │
│ • Login / Layout        │                │ • Routers / Controllers   │               └──────────────┘
│ • Rotas privadas        │                │ • Middleware JWT          │
│ • Services (Axios)      │                │ • Models / Migrations     │
└─────────────────────────┘                └───────────────────────────┘
```

## Estrutura

```
.
├── docker-compose.yml           # backend, frontend e PostgreSQL
├── backend
│   ├── .env.example             # Variáveis de ambiente
│   ├── .sequelizerc             # Caminhos do Sequelize CLI
│   ├── api/                     # Requisições de exemplo (REST Client)
│   └── src
│       ├── config/              # Configuração do banco e do servidor
│       ├── controllers/         # AuthController, UserController
│       ├── database/migrations/ # Migrations
│       ├── middlewares/auth.js  # Validação do JWT
│       ├── models/              # Models do Sequelize
│       ├── router/              # Rotas /login e /users
│       ├── server/index.js      # Bootstrap do Express
│       └── utils/response.js    # Respostas padronizadas
└── frontend
    └── src
        ├── components/layout/   # TopBar, SideBar, Content
        ├── components/theme/    # Tema do Material UI
        ├── pages/               # Login, Home
        ├── router/              # Rotas públicas e privadas
        └── services/            # AuthService, GenericService
```

## Como executar

### Pré-requisitos

- [Docker](https://docs.docker.com/get-docker/) e Docker Compose

### 1. Clonar o repositório

```bash
git clone https://github.com/JoaoLucasXavier/user-login-node-sequelize-react-mui.git
cd user-login-node-sequelize-react-mui
```

### 2. Configurar as variáveis de ambiente

```bash
cp backend/.env.example backend/.env
```

Os valores padrão já apontam para o container do PostgreSQL definido no `docker-compose.yml`:

```dotenv
APP_PORT=3001
DATABASE_HOST=db
DATABASE_PORT=5432
DATABASE_DATABASE=db85c4
DATABASE_USERNAME=postgres
DATABASE_PASSWORD=passwd
TOKEN_SECRET=d41d8cd98f00b204e9800998ecf8427e
TOKEN_EXPIRATION=7d
```

> Em qualquer ambiente fora do local, troque o `TOKEN_SECRET` por um valor forte e secreto.

### 3. Subir os containers

```bash
docker compose up -d
```

Na primeira execução as dependências são instaladas dentro dos containers, então pode levar alguns minutos. A tabela `users` é criada automaticamente na inicialização da API.

### 4. Acessar

| Serviço    | URL                   |
| ---------- | --------------------- |
| Front-end  | http://localhost:3000 |
| API        | http://localhost:3001 |
| PostgreSQL | `localhost:5432` (user: `postgres` / senha: `passwd`) |

### 5. Criar um usuário e fazer login

```bash
curl -X POST http://localhost:3001/users \
  -H "Content-Type: application/json" \
  -d '{"name": "John", "username": "john", "password": "123", "active": true}'
```

Depois acesse http://localhost:3000 e entre com `john` / `123`.

## Endpoints

Exemplos completos em [backend/api](backend/api), executáveis no VS Code com a extensão [REST Client](https://marketplace.visualstudio.com/items?itemName=humao.rest-client).

| Método | Rota          | Autenticação | Descrição                                 |
| ------ | ------------- | ------------ | ----------------------------------------- |
| POST   | `/login`      | Pública      | Autentica o usuário e retorna o token JWT |
| GET    | `/users`      | Token JWT    | Lista usuários (filtro opcional `?name=`) |
| GET    | `/users/:id`  | Pública      | Busca um usuário pelo ID                  |
| POST   | `/users`      | Pública      | Cadastra um usuário                       |
| PUT    | `/users/:id`  | Pública      | Atualiza um usuário                       |
| DELETE | `/users/:id`  | Pública      | Remove um usuário                         |
| DELETE | `/users`      | Pública      | Remove todos os usuários                  |

**Exemplo de resposta**

```json
{
  "success": true,
  "status": 200,
  "message": "Request proccessed successfully.",
  "data": { "user": { "id": 1, "name": "John", "username": "john" }, "token": "eyJhbGciOi..." }
}
```

## Tecnologias

**Back-end:** Node.js 18, Express, Sequelize, Sequelize CLI, PostgreSQL, JWT (jsonwebtoken), bcryptjs, dotenv, Nodemon

**Front-end:** React 18, Material UI 5, React Router 6, Axios, Lodash

**Infra:** Docker, Docker Compose

## Autor

**João Lucas Xavier Gonçalves**, Desenvolvedor Full Stack

[LinkedIn](https://www.linkedin.com/in/joaolucasxaviergoncalves/) · [GitHub](https://github.com/JoaoLucasXavier)

## Licença

Distribuído sob a licença MIT. Veja [LICENSE](LICENSE).
