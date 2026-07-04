# Catalog Service

Small Express + TypeScript service for managing catalog products.

## Stack

- Express 5
- TypeScript
- Prisma
- PostgreSQL
- Jest + Supertest

## Prerequisites

- Node.js 18+
- PostgreSQL database

## Setup

1. Install dependencies:

```bash
npm install
```

2. Configure your database connection and any required environment variables.

3. Generate Prisma client and apply migrations:

```bash
npx prisma generate
npx prisma migrate dev
```

## Run

Start the API in development mode:

```bash
npm run dev
```

Build the project:

```bash
npm run build
```

Run tests:

```bash
npm test
```

## REST Client in VS Code

This repository includes a sample request file at [request.http](/Users/anuroop/projects/order-catalog/catalog_service/request.http) that you can use with the [REST Client](https://marketplace.visualstudio.com/items?itemName=humao.rest-client) VS Code extension.

Use it like this:

1. Install the REST Client extension in VS Code.
2. Open [request.http](/Users/anuroop/projects/order-catalog/catalog_service/request.http) in the editor.
3. Click `Send Request` above the `POST http://localhost:8000/product` request.

The request file is useful for quickly testing the API without switching to a separate API client.

## API

### Create product

`POST /product`

Request body should match the product create DTO used by the service.

Example:

```json
{
	"name": "Sample Product",
	"description": "Optional description",
	"price": 100,
	"stock": 10
}
```

If validation fails, the API responds with `400`. On success, it returns `201` with the created product.
