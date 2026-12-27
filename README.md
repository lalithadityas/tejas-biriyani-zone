# Tejas Biryani Zone

Full-stack restaurant ordering, kitchen (KOT) management, multi-role authentication, delivery tracking, Razorpay payment verification, catering/table bookings, and month-wise Excel/CSV ledger platform.

---

## Architecture & Tech Stack

| Layer | Technology |
| --- | --- |
| **Backend** | Java 21, Spring Boot 4.2.0 (`spring-boot-starter-webmvc`, `data-jpa`, `validation`), Maven Wrapper |
| **Database** | PostgreSQL (`org.postgresql:postgresql`) with Hibernate JPA |
| **Payments** | Razorpay Java SDK (`1.4.6`) + webhook verification + cash-counter confirmation |
| **Reporting** | Apache POI (`poi-ooxml 5.3.0`) for month-wise `.xlsx` and `.csv` ledger exports |
| **Utilities** | Lombok (parent-managed `1.18.48`) |
| **Frontend** | React 19, Vite 8, Tailwind CSS v4, Axios, Lucide React, Oxlint |

```text
tejas-biriyani-zone/
├── backend/                          # Spring Boot REST API (com.tejasbiryani)
│   ├── .env.example                  # Required env variable keys (template)
│   ├── mvnw / mvnw.cmd / .mvn/       # Bundled Maven Wrapper (3.9.9)
│   ├── pom.xml                       # Maven build & dependency config
│   └── src/
│       ├── main/java/com/tejasbiryani/
│       │   ├── config/               # CORS configuration & initial data seeder
│       │   ├── controller/           # 12 REST controllers (/api/*)
│       │   ├── dto/                  # Request/response DTOs per domain
│       │   ├── entity/               # 12 JPA entities
│       │   ├── exception/            # Custom exceptions & global handler
│       │   ├── repository/           # 10 Spring Data JPA repositories
│       │   ├── service/              # 11 domain services
│       │   └── TejasBiryaniZoneApplication.java
│       ├── main/resources/
│       │   └── application.properties
│       └── test/java/com/tejasbiryani/
│           └── TejasBiryaniZoneApplicationTests.java
└── frontend/                         # React + Vite client
    ├── .env.example                  # Frontend env template
    └── src/
        ├── api/                      # Axios client + domain API modules
        ├── components/               # Storefront, cart, tracker, owner & delivery portals
        └── data/                     # Fallback menu data
```

---

## Key Features

- **Customer Ordering & Storefront:** Browse categorized menu items with variants, dynamic cart quoting, promo codes, order placement, order lookup (by ID, order code, or phone), receipts, repeat orders, and cancellations.
- **Multi-Role Authentication:** Customer registration/login, saved addresses, token-based auth (`Bearer`), and dedicated owner/kitchen PIN verification.
- **Kitchen Operations (KOT):** Live KOT queue, order prep status and ETA updates, handi availability banner, store hours management, and kitchen summary.
- **Payments & Billing:** Razorpay order creation, signature verification, webhook handling, cash-counter confirmation, simulated test payments, refunds, and manual walk-in billing.
- **Delivery Tracking:** Delivery boy roster, assigned orders feed, live rider location updates, delivery stage transitions, and customer tracking view.
- **Live Alerts & Notifications:** Real-time order alerts feed, stored notifications, and read-status tracking.
- **Catering & Table Reservations:** Catering cost estimator, booking requests/status workflow, and date-filtered table reservations.
- **Monthly Ledger & Analytics:** Automatic order-to-ledger sync, monthly/yearly summaries, audit checks, owner dashboard KPIs, top items, payment breakdown, order-type analytics, and `.xlsx`/`.csv` exports.

---

## Backend Domain Model (JPA Entities)

| Entity | Purpose |
| --- | --- |
| `AppUser` | Customer, owner, kitchen, and delivery accounts with saved addresses |
| `MenuItem` / `MenuVariant` | Catalog dishes, categories, availability flags, and portion pricing |
| `ChargesConfig` | Configurable packaging, tax, and delivery fee rules |
| `CustomerOrder` / `OrderItem` | Orders, status lifecycle, payment state, promo totals, and line items |
| `KitchenOperationState` | Live handi status banner and store hours state |
| `CateringBooking` | Event catering inquiries, guest counts, estimates, and approval status |
| `TableReservation` | Dine-in table reservations by date and party size |
| `RiderLocationHistory` | Timestamped rider coordinates for active delivery tracking |
| `OrderNotification` | Owner/admin notification log and live alert feed entries |
| `MonthlyLedgerEntry` | Denormalized month-wise accounting entries for reporting and exports |

---

## Backend API Overview

All endpoints are served under `/api`:

| Module | Base Path | Key Endpoints |
| --- | --- | --- |
| **Auth** | `/api/auth` | `POST /register`, `POST /login`, `GET /me`, `POST /me/addresses`, `GET /users/delivery-boys` |
| **Menu** | `/api/menu` | `GET /`, `GET /categories`, `GET /grouped`, `GET /test-item`, `GET /{id}`, `POST /`, `PUT /{id}`, `PATCH /{id}/availability`, `DELETE /{id}` |
| **Cart & Charges** | `/api/cart` | `POST /quote`, `POST /validate`, `POST /apply-promo`, `GET /charges-config`, `PUT /charges-config`, `POST /quick-test-chocolate` |
| **Orders** | `/api/orders` | `POST /`, `GET /`, `GET /months`, `GET /code/{orderCode}`, `GET /by-phone/{phone}`, `GET /{id}`, `PATCH /{id}/cancel`, `POST /{id}/repeat`, `GET /{id}/receipt`, `PATCH /{id}/delivery-stage`, `DELETE /{id}` |
| **Billing** | `/api/billing` | `POST /manual-bills` |
| **Payments** | `/api/payments` | `POST /razorpay/create-order`, `POST /razorpay/verify`, `POST /simulate-success`, `POST /cash-counter/confirm`, `GET /{orderId}/status`, `POST /{orderId}/refund`, `POST /webhook/razorpay`, `PATCH /{orderId}/verify` |
| **Kitchen (KOT)** | `/api/kitchen` | `GET /queue`, `PATCH /orders/{id}/status`, `PATCH /orders/{id}/prep-time`, `GET/PUT /handi-status`, `GET/PUT /store-hours`, `GET /summary` |
| **Delivery** | `/api/delivery` | `POST /orders/{orderId}/location`, `GET /orders/{orderId}/tracking`, `GET /my-orders` |
| **Alerts** | `/api/alerts` | `GET /live-feed`, `GET /notifications`, `PATCH /{orderId}/read` |
| **Bookings** | `/api/bookings` | `POST /catering/estimate`, `POST/GET /catering`, `PATCH /catering/{id}/status`, `POST/GET /tables`, `PATCH /tables/{id}/status`, `DELETE /tables/{id}` |
| **Ledger** | `/api/ledger` | `GET /months`, `GET /month/{monthKey}`, `GET /month/{monthKey}/summary`, `GET /export/xlsx`, `GET /export/xlsx/{monthKey}`, `GET /export/csv/{monthKey}`, `POST /sync/{orderId}`, `GET /yearly/{year}`, `GET /audit-check` |
| **Owner & Health** | `/api` | `POST /owner/auth/verify-pin`, `GET /owner/dashboard/overview`, `GET /owner/analytics/top-items`, `GET /owner/analytics/payment-breakdown`, `GET /owner/analytics/order-types`, `GET /owner/branch-info`, `GET /health` |

---

## Prerequisites

- **Java 21** (uses the bundled Maven Wrapper `mvnw` / `mvnw.cmd`)
- **Node.js 20+** and `npm`
- **PostgreSQL** running locally with a database named `tejas_biryani_db`

---

## Backend Setup (`backend/`)

1. Copy `backend/.env.example` to `backend/.env` and fill in your values (do **not** wrap values in quotes — Spring Boot loads it via `[.properties]` import):

   ```powershell
   Copy-Item backend\.env.example backend\.env
   ```

   `backend/.env` is gitignored and loaded automatically whether launched from `backend/` or the repo root. No hardcoded fallback values exist in `application.properties` or Java `@Value` annotations.

2. Compile and start the backend:

   ```powershell
   cd backend
   .\mvnw.cmd test-compile
   .\mvnw.cmd spring-boot:run
   ```

### Required Backend Environment Variables (`backend/.env`)

| Variable | Description |
| --- | --- |
| `SERVER_PORT` | HTTP port (e.g. `8080`) |
| `DB_URL` | PostgreSQL JDBC URL |
| `DB_USERNAME` | Database username |
| `DB_PASSWORD` | Database password |
| `JPA_DDL_AUTO` | Hibernate schema strategy (`update`, `validate`, etc.) |
| `CORS_ALLOWED_ORIGINS` | Comma-separated allowed frontend origins |
| `JWT_SECRET` | Signing secret for auth tokens |
| `OWNER_PIN` | Owner portal PIN |
| `KITCHEN_PIN` | Kitchen portal PIN |
| `RAZORPAY_KEY_ID` | Razorpay API key ID |
| `RAZORPAY_KEY_SECRET` | Razorpay API key secret |
| `RAZORPAY_WEBHOOK_SECRET` | Razorpay webhook verification secret |
| `OWNER_PHONE` / `ADMIN_PHONE` | Notification target phone numbers |
| `BRANCH_NAME` / `BRANCH_ADDRESS` / `BRANCH_PHONE` / `BRANCH_GSTIN` | Restaurant branch metadata shown on receipts and dashboard |

---

## Frontend Setup (`frontend/`)

1. Copy `.env.example` to `.env` if you need to override the backend API URL:

   ```powershell
   Copy-Item frontend\.env.example frontend\.env
   ```

2. Install dependencies and run:

   ```powershell
   cd frontend
   npm install
   npm run dev
   ```

3. Lint and production build:

   ```powershell
   npm run lint
   npm run build
   ```

---

## Development Status & Roadmap

- [x] Refactor backend package structure (`com.example.demo` → `com.tejasbiryani`) and Maven coordinates (`tejas-biryani-zone-backend`)
- [x] Remove hardcoded fallbacks and migrate backend configuration to strict `.env` / `.env.example`
- [x] Align Lombok version with Spring Boot `4.2.0` (`1.18.48`)
- [x] Consolidate frontend API client wrapper (`apiClient.js`)
- [ ] Frontend feature development, UX polish, and lint warning cleanup
- [ ] Expand automated backend unit/integration test coverage
- [ ] Add production deployment configuration (Docker / CI)
