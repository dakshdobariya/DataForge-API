# 📊 BizIntel API

A production-minded Business Intelligence REST API for sales, revenue, customers, products and business KPIs.

## ✨ Features

- REST API with `/api/v1` versioning
- PostgreSQL + Prisma
- Sales and revenue analytics
- Product and customer insights
- KPI and profit calculations
- API-key authentication
- Rate limiting
- Helmet security headers
- Zod request validation
- Swagger UI
- Docker Compose
- Demo seed data
- TypeScript
- Tests

## 🚀 Quick Start

### 1. Install

```bash
npm install
```

### 2. Configure

Copy `.env.example` to `.env`.

### 3. Start PostgreSQL

```bash
docker compose up -d db
```

### 4. Create database tables

```bash
npx prisma migrate dev --name init
```

### 5. Seed demo data

```bash
npm run db:seed
```

### 6. Run API

```bash
npm run dev
```

API: `http://localhost:4000`

Swagger: `http://localhost:4000/docs`

## 🔑 Authentication

Protected endpoints expect:

```text
x-api-key: change-me
```

`/health` is public.

## 📚 Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/health` | Health check |
| GET | `/api/v1/sales` | Paginated sales |
| POST | `/api/v1/sales` | Create sale |
| GET | `/api/v1/products` | Product catalog |
| GET | `/api/v1/products/top` | Products ranked by revenue |
| GET | `/api/v1/customers` | Customers |
| GET | `/api/v1/customers/value` | Customer revenue ranking |
| GET | `/api/v1/revenue` | Revenue summary |
| GET | `/api/v1/revenue/growth` | 7-day revenue growth |
| GET | `/api/v1/analytics/kpis` | Business KPI dashboard |
| GET | `/api/v1/analytics/profit` | Profit by sale |

## 🧪 Test

```bash
npm test
```

## 🐳 Docker

Run the complete stack:

```bash
docker compose up --build
```

## 📄 License

MIT