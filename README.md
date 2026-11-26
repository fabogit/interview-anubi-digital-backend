# interview-anubi-digital-backend

> A NestJS 8 REST API microservice implementing in-memory cryptocurrency transaction querying, multi-currency ledger balance aggregation, and Swagger UI OpenAPI documentation.

**Inception (First Commit):** `2022-05-11` • **Batch / Horizon:** `batch-2021-2022` • **Architecture Domain:** `Backend Architecture / Swagger REST Services`

---

## 📌 Architecture & Overview

`JobInterview_anubi-backend` was engineered as a technical assessment backend service for Anubi Digital. It encapsulates financial transaction records (deposits, withdrawals, fees) across multiple digital asset classes (BTC, ETH, DOT) and exposes structured HTTP REST endpoints for client applications.

The application follows NestJS modular architecture principles, isolating concerns into controllers, services, validation transfer objects (DTOs), and repository layers. It serves as the primary data supplier for its companion frontend service, [`interview-anubi-digital-frontend`](https://github.com/fabogit/interview-anubi-digital-frontend).

```
                                  +-----------------------------------------------+
                                  |         JobInterview_anubi-backend            |
                                  |                  (Port: 3081)                 |
                                  |                                               |
[ Next.js Client ]                |  +---------------------+                      |
(JobInterview_anubi-frontend)     |  | SwaggerModule (/api)|                      |
        |                         |  +---------------------+                      |
        | HTTP (GET /v1/...)      |                                               |
        v                         |  +-----------------------------------------+  |
+-------------------------------+ |  | ValidationPipe (Transform: true)        |  |
| Express Adapter (Port: 3081)  +-+->+--------------------+--------------------+  |
+-------------------------------+ |                       |                       |
                                  |                       v                       |
                                  |             +-------------------+             |
                                  |             |   AppController   |             |
                                  |             +---------+---------+             |
                                  |                       |                       |
                                  |                       v                       |
                                  |             +-------------------+             |
                                  |             |    AppService     |             |
                                  |             +---------+---------+             |
                                  |                       |                       |
                                  |                       v                       |
                                  |             +-------------------+             |
                                  |             | TransactionsRepo  |             |
                                  |             | (In-Memory JSON)  |             |
                                  |             +-------------------+             |
                                  +-----------------------------------------------+
```

* **Context:** Technical recruitment assignment for Anubi Digital, designed to test domain-driven transaction pagination, ledger balance aggregation algorithms, and clean API contract authoring.
* **Key Patterns:**
  * **Layered Architecture:** Clear decoupling between the HTTP transport layer (`AppController`), core aggregation business logic (`AppService`), and mock persistence (`TransactionsRepo`).
  * **DTO Input Validation:** Request payload transformation and boundary validation using `class-validator` and `class-transformer` pipes.
  * **OpenAPI / Swagger Integration:** Self-documenting API interface generated dynamically via `@nestjs/swagger` at the `/api` endpoint.
  * **Paired Client-Server Contract:** Designed to supply normalized transaction data consumed by [`interview-anubi-digital-frontend`](https://github.com/fabogit/interview-anubi-digital-frontend).

---

## 🛠 Tech Stack

* **Runtime & Framework:** Node.js (>= 16), NestJS 8.0, `@nestjs/platform-express` 8.0, TypeScript 4.3.5
* **API Documentation:** `@nestjs/swagger` 5.1.5, `swagger-ui-express` 4.1.6
* **Validation & Utilities:** `class-validator` 0.13.2, `class-transformer` 0.5.1, `rxjs` 7.2.0
* **Testing & Tooling:** Jest 27.2.5, Supertest 6.1.3, Prettier, ESLint

---

## ✨ Features & Endpoints

* **Transaction Ledger Querying:** Retrieval of complete historical transaction records.
* **Pagination Subsystem:** Chronological transaction sorting by creation timestamp with pagination offsets.
* **Per-User Balance Aggregation:** Dynamic summation of asset balances grouped by user and digital currency.
* **Global System Balances:** Aggregated account overview displaying balances across all active customer accounts.
* **Interactive Swagger UI:** Visual exploration and schema testing via Swagger documentation.

### Key API Routes / Interfaces

| Method | Route | Description |
|---|---|---|
| `GET` | `/api` | Interactive Swagger UI API documentation. |
| `GET` | `/v1/transactions` | Retrieve complete unpaginated ledger of transactions. |
| `GET` | `/v1/transactions/:page` | Retrieve paginated transactions (5 items per page) sorted by date. |
| `GET` | `/v1/balances/:userId` | Retrieve asset balances grouped by cryptocurrency for a specific user ID. |
| `GET` | `/v1/balances` | Retrieve consolidated multi-asset balances for all users. |

---

## 🚀 Getting Started

### Prerequisites

* Node.js `>= 16.0.0` (LTS recommended)
* npm `>= 7.0.0` or Yarn `>= 1.22.0`

### Installation

```bash
# Clone the repository
git clone https://github.com/fabogit/interview-anubi-digital-backend.git
cd interview-anubi-digital-backend

# Install dependencies
npm install
```

### Running the Application

```bash
# Development mode with hot-reload (listens on port 3081)
npm run start:dev

# Production build and execution
npm run build
npm run start:prod
```

### Accessing the API & Documentation

* **Swagger API Documentation:** [http://localhost:3081/api](http://localhost:3081/api)
* **Transactions Endpoint:** [http://localhost:3081/v1/transactions](http://localhost:3081/v1/transactions)
* **User Balance Endpoint:** [http://localhost:3081/v1/balances/u1](http://localhost:3081/v1/balances/u1)

### Running Tests

```bash
# Unit tests
npm run test

# End-to-end (E2E) tests
npm run test:e2e

# Test coverage
npm run test:cov
```

---

## 📄 License & Author

Developed by [@fabogit](https://github.com/fabogit).
