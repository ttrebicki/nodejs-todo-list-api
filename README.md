# Todo List API (Node.js + TypeScript)

**Project URL:** https://roadmap.sh/projects/todo-list-api

Solution for the [Todo List API project](https://roadmap.sh/projects/todo-list-api) on [roadmap.sh](https://roadmap.sh/).

A REST API for to-do lists. People register and log in, and each user manages only their own to-do items. The data is kept in a PostgreSQL database.

## What it should do

| Request | Success | Errors |
|---|---|---|
| `POST /register` creates a user | a token | an error when the details are invalid or the email is already used |
| `POST /login` logs a user in | a token | an error when the email or password is wrong |
| `POST /todos` creates a to-do item | the new item | 401 without a valid token |
| `PUT /todos/:id` updates a to-do item | the updated item | 401 without a valid token, 403 when the item belongs to another user |
| `DELETE /todos/:id` deletes a to-do item | 204 without a body | 401 without a valid token, 403 when the item belongs to another user |
| `GET /todos?page=1&limit=10` returns the user's to-do items in pages | the items with `page`, `limit` and `total` | 401 without a valid token |

It should also:

- hash passwords before storing them
- validate the data it receives
- filter the to-do list

### Bonus

- Sorting
- Unit tests
- Rate limiting and throttling
- Refresh tokens

### Constraints

- The token can be a JWT or a random string. The client sends it in the `Authorization` header.
- Any database is allowed. This repo uses **Node.js** with **TypeScript**, Express and **PostgreSQL**.

## Data

A user:

| Field | Type | Notes |
|---|---|---|
| `name` | string | |
| `email` | string | unique |
| `password` | string | stored only as a hash |

A to-do item:

| Field | Type | Set by |
|---|---|---|
| `id` | number | server |
| `title` | string | client |
| `description` | string | client |

## Examples

```
POST /register
{
  "name": "John Doe",
  "email": "john@doe.com",
  "password": "password"
}
```

Response:

```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9"
}
```

```
GET /todos?page=1&limit=10
```

Response:

```json
{
  "data": [
    {
      "id": 1,
      "title": "Buy groceries",
      "description": "Buy milk, eggs, bread"
    },
    {
      "id": 2,
      "title": "Pay bills",
      "description": "Pay electricity and water bills"
    }
  ],
  "page": 1,
  "limit": 10,
  "total": 2
}
```

## Requirements

- [Node.js](https://nodejs.org/) **22.18 or newer**. It runs the TypeScript files directly, without a build step. TypeScript itself is a dev dependency, used only for `pnpm typecheck`.
- [pnpm](https://pnpm.io/installation), the package manager used in this project.
- [PostgreSQL](https://www.postgresql.org/), for example in [Docker](https://docs.docker.com/get-started/get-docker/)

## Setup

```bash
pnpm install
```

## Usage

```bash
pnpm start
```

To check the types:

```bash
pnpm typecheck
```
