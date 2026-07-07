# Projeto Prisma ORM

Projeto desenvolvido para a disciplina utilizando Node.js, Prisma ORM, PostgreSQL e Docker.

## Tecnologias utilizadas

- Node.js
- Prisma ORM
- PostgreSQL
- Docker

## Modelos

### Course

- id
- name
- description
- createdAt

### Module

- id
- title
- duration
- courseId

## Como executar

Instalar as dependências:

```bash
npm install
```

Iniciar o PostgreSQL:

```bash
docker compose up -d
```

Executar as migrações:

```bash
npx prisma migrate dev --name init
```

Abrir o Prisma Studio:

```bash
npx prisma studio
```