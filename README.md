# Embr Test App — Drizzle ORM + PostgreSQL

A template app ready to deploy on [Embr](https://aka.ms/embr). Express backend with Drizzle ORM serves a plain HTML/JS frontend on a single port — no frontend build step needed.

## Deploy to Embr

This repo includes a [`build.yaml`](build.yaml) that tells Embr how to build and run the app:

```yaml
version: 1
platform: nodejs
platformVersion: "20"
run:
  port: 3000
database:
  enabled: true
  engine: postgres
  framework: drizzle
  seed: node db/seed.js
```

Connect this repo in the [Embr Portal](https://aka.ms/embr), and Embr will install dependencies from `package.json`, provision a PostgreSQL database, run migrations, seed it, and start the server automatically.

## Run Locally

```bash
npm install
DATABASE_URL=postgres://user:pass@localhost:5432/mydb node server.js
```
Open http://localhost:3000

## Features

- **Todos CRUD** — create, toggle, delete todos via REST API
- **Users & Posts** — relational data with foreign keys and seeded sample data
- **Health check** — `/health` endpoint reports server and database status
- **Drizzle ORM** — type-safe schema in `drizzle/schema.js` with migrations via `drizzle-kit`
- **Managed Postgres** — Embr provisions and connects the database automatically via `DATABASE_URL`
