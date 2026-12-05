# Library Management System (`Stacks`)

A full-stack Library Management System built with **PostgreSQL 16** (using native PL/pgSQL triggers, cursor-based stored procedures, views, and check constraints), **Node.js / Express / Prisma** on the backend, and **React / Vite / Tailwind CSS / TanStack Query** on the frontend.

---

## 1. Project Overview (Non-Technical)

**Stacks** is a web-based workspace for managing day-to-day operations of an institutional or campus library (such as a university, academic, or boarding house library). Instead of tracking books, borrowers, and fees in spreadsheets, staff sign in to a centralized dashboard where inventory, loans, fines, software licenses, and financial reports stay synchronized automatically.

### Core Workflows
1. **Book Catalog & ISBN Lookup**: Staff add books manually or auto-fill title, author, publisher, category, and publication date by entering an ISBN-10 or ISBN-13 (fetched from Google Books with an Open Library fallback). Copy counts (`totalCopies` and `avlCopies`) are tracked automatically.
2. **Member Management & Renewals**: Members are registered under one of three tiers—**Student**, **Regular**, or **Premium**—with optional registration payment tracking. Staff can search, update status (`Active`, `Suspended`, `Expired`), and renew memberships for one year.
3. **Circulation Desk (Issue, Return, Renew)**:
   - **Issue**: Staff issue a book to an active member. The database automatically checks that copies are available, the member is active and not expired, their tier borrowing limit is not exceeded (**Student**: 3 books / 14 days, **Regular**: 5 books / 14 days, **Premium**: 10 books / 21 days), and their unpaid fines do not exceed Rs. 100.
   - **Renew**: An active, non-overdue loan can be extended once (+14 days for Student/Regular, +21 days for Premium).
   - **Return**: Returning a book increments available copies automatically and calculates an overdue fine if returned past the due date.
4. **Fine Calculation & Settlement**: Overdue fines accrue at a configurable daily rate (default Rs. 2/day), capped at the book's replacement cost. Staff can run batch fine calculations, record payments, or (for Admins) waive fines with a required reason.
5. **Software Licenses & Dealers**: Tracks institutional software subscriptions (e.g., Koha, EBSCOhost, JSTOR, antivirus) linked to vendor/dealer contacts, highlighting licenses that are `Active`, `ExpiringSoon` (within 30 days), or `Expired`.
6. **Reports & Analytics**: Generates daily defaulter snapshots, upcoming membership/software expiry reports, monthly circulation summaries, most popular books, and (for Admins) monthly financial revenue combining membership payments and paid fines.

### User Roles
- **Admin**: Full access across the workspace, including deleting books/members, waiving fines, managing the Staff Directory (`/staff`), creating/updating/deleting dealers and software, and viewing monthly financial revenue reports.
- **Librarian**: Can view catalog/members/dealers/software/reports, add/edit books and members, issue/return/renew books, calculate/collect fines, and update their own profile. Cannot delete books/members, waive fines, manage staff, or view financial revenue reports.

---

## 2. Tech Stack & Dependencies

### Backend (`server/`)
- **Runtime**: Node.js 20 (as configured in `.github/workflows/ci.yml`)
- **Framework**: `express` (`^4.19.2`)
- **Database & ORM**: PostgreSQL 16 (`pg` `^8.11.5`), `prisma` / `@prisma/client` (`^5.14.0`)
- **Validation & Security**: `zod` (`^3.23.8`), `jsonwebtoken` (`^9.0.2`), `bcrypt` (`^5.1.1`), `helmet` (`^7.1.0`), `cors` (`^2.8.5`), `dotenv` (`^16.4.5`)
- **Testing & Tooling**: `jest` (`^29.7.0`), `supertest` (`^7.0.0`), `@faker-js/faker` (`^8.4.1`), `nodemon` (`^3.1.0`)

### Frontend (`client/`)
- **UI Library**: `react` (`^18.3.1`), `react-dom` (`^18.3.1`)
- **Routing & State**: `react-router-dom` (`^6.23.1`), `@tanstack/react-query` (`^5.37.1`)
- **HTTP & Icons**: `axios` (`^1.7.0`), `lucide-react` (`^0.378.0`)
- **Build & Styling**: `vite` (`^5.2.11`), `@vitejs/plugin-react` (`^4.2.1`), `tailwindcss` (`^3.4.3`), `autoprefixer` (`^10.4.19`), `postcss` (`^8.4.38`)

### Infrastructure & CI
- **Containerized DB**: Docker Compose (`postgres:16` in `docker-compose.yml`)
- **CI Pipeline**: GitHub Actions (`.github/workflows/ci.yml`) running on `ubuntu-latest` with `postgres:16` service and Node.js 20.

---

## 3. System Architecture & Data Flow

The application follows a three-tier architecture where **PostgreSQL 16 acts as the authoritative enforcer of domain invariants** (via triggers, check constraints, partial unique indexes, and stored procedures), while **Express** handles JWT authentication, Zod input validation, service orchestration, and error mapping.

```mermaid
flowchart TD
    UI["React SPA (client/src/App.jsx)"] -->|"Axios /api/* + Bearer JWT"| Vite["Vite Dev Proxy (port 5173 -> 4000)"]
    Vite --> API["Express App (server/src/app.js)"]
    API --> MW["Middlewares: helmet, cors, auth, roleGuard, validate"]
    MW --> Ctrl["Controllers (server/src/controllers/*)"]
    Ctrl --> Svc["Services (server/src/services/*)"]
    Svc -->|"Google Books / Open Library"| Ext["External ISBN APIs"]
    Svc -->|"Prisma Client & Raw SQL"| DB["PostgreSQL 16 (library_dev / library_test)"]
    DB --> Trig["PL/pgSQL Triggers: fn_txn_before_issue, fn_txn_before_return, fn_txn_after_return, fn_book_guard"]
    DB --> Proc["Stored Procedures: sp_calculate_fines, sp_generate_defaulter_report, sp_expiry_report, sp_pay_fine"]
    DB --> Views["Views: v_overdue_loans, v_member_outstanding_fines, v_license_status"]
    Ctrl -->|"Errors via next(err)"| Err["errorHandler (server/src/middlewares/errorHandler.js)"]
```

### Request Lifecycle
1. **Frontend (`client/src/api/http.js`)**: Attaches `Authorization: Bearer <token>` from `localStorage` and unwraps `response.data`. On `401`, clears `token` and `user` from `localStorage` and redirects to `/`.
2. **Routing & Guards (`server/src/routes/`)**: Every protected route passes through `auth` (verifies JWT and sets `req.user`), optionally `roleGuard(['Admin'])` or `roleGuard(['Admin', 'Librarian'])`, and `validate(schema, source)` (parses `body`, `query`, or `params` with Zod).
3. **Services & Database (`server/src/services/`)**: Services use Prisma queries, interactive transactions (`prisma.$transaction` with `FOR UPDATE` row locks), or `prisma.$executeRaw` / `prisma.$queryRaw` to invoke stored procedures.
4. **Error Mapping (`server/src/utils/dbErrors.js` & `errorHandler.js`)**: Custom PL/pgSQL `RAISE EXCEPTION` codes (e.g., `NO_COPIES_AVAILABLE`, `LOAN_LIMIT_REACHED`, `UNPAID_FINES_EXCEED_LIMIT`) and Prisma `P2002`/`P2003` errors are mapped by `mapDbError` into `AppError` instances and returned as `{ success: false, error: { code, message, details? } }`.

---

## 4. Complete Codebase Map (File-by-File Reference)

### Directory Tree

```text
library_management_system/
├── .env.example                          # Root environment variable template
├── .gitignore                            # Git ignore rules
├── docker-compose.yml                    # PostgreSQL 16 Docker service (library_postgres_16)
├── setup_pg.sh                           # Linux shell script to initialize PostgreSQL 16 DBs
├── README.md                             # This documentation
├── .github/
│   └── workflows/
│       └── ci.yml                        # GitHub Actions CI: Postgres 16 + Prisma migrate + TDD gate
├── client/                               # React + Vite frontend
│   ├── index.html                        # HTML entry point (#root)
│   ├── package.json                      # Frontend scripts & dependencies
│   ├── postcss.config.cjs                # PostCSS config (tailwindcss, autoprefixer)
│   ├── tailwind.config.cjs               # Tailwind theme (DM Sans, Manrope, brand/ink/canvas colors)
│   ├── vite.config.js                    # Vite dev server (port 5173) & /api -> localhost:4000 proxy
│   └── src/
│       ├── App.jsx                       # Auth gate & React Router routes
│       ├── main.jsx                      # ReactDOM root + QueryClientProvider + BrowserRouter
│       ├── index.css                     # Tailwind layers & reusable .input-field/.primary-button classes
│       ├── api/
│       │   ├── http.js                   # Axios instance, JWT interceptor, 401 redirect
│       │   └── endpoints.js              # Typed API client objects (authApi, booksApi, etc.)
│       ├── components/
│       │   ├── Badge.jsx                 # Status pill component (default, success, warning, danger, info)
│       │   ├── Layout.jsx                # Sidebar + mobile drawer + top bar shell
│       │   └── Modal.jsx                 # Reusable dialog overlay
│       ├── hooks/
│       │   ├── useAuth.js                # Auth state & role helpers (isAdmin, isLibrarian)
│       │   └── useBooks.js               # React Query hook for books CRUD
│       └── pages/
│           ├── LoginPage.jsx             # Staff sign-in & librarian signup view
│           ├── BooksPage.jsx             # Book catalog, search, ISBN lookup, CRUD
│           ├── MembersPage.jsx           # Member directory, registration, 1-year renewal
│           ├── IssueReturnPage.jsx       # Circulation desk: issue, return, renew, active/overdue lists
│           ├── FinesPage.jsx             # Fine list, batch calculation, pay, waive (Admin)
│           ├── StaffPage.jsx             # Admin-only staff directory & shift management
│           ├── DealersPage.jsx           # Vendor/dealer directory CRUD
│           ├── SoftwarePage.jsx          # Software license inventory & expiry tracking
│           ├── ReportsPage.jsx           # Defaulters, expiries, circulation, popular, financial reports
│           └── ProfilePage.jsx           # Logged-in staff profile & password update
└── server/                               # Node.js + Express + Prisma backend
    ├── .env.example                      # Server environment variable template
    ├── jest.config.js                    # Jest config (globalSetup, 90%/95% coverage thresholds)
    ├── package.json                      # Backend scripts & dependencies
    ├── prisma/
    │   ├── schema.prisma                 # Prisma models mapped to PostgreSQL tables
    │   ├── seed.js                       # Idempotent seed script (staff, dealers, software, members, books, txns)
    │   └── migrations/
    │       ├── 20261101_init/migration.sql
    │       ├── 20261102_triggers/migration.sql
    │       ├── 20261103_procedures/migration.sql
    │       ├── 20261104_views_indexes/migration.sql
    │       ├── 20261105_txn_default_status/migration.sql
    │       ├── 20261106_book_guard_error_order/migration.sql
    │       └── 20261107_membership_revenue_and_domain_guards/migration.sql
    ├── scripts/
    │   ├── reset-test-db.js              # Drops/recreates library_test and runs prisma migrate deploy
    │   ├── run-nightly-fines.js          # CLI runner for sp_calculate_fines + sp_generate_defaulter_report
    │   └── tdd-gate.js                   # Strict CI/TDD gate (retries failures, bans flaky/skipped tests)
    ├── src/
    │   ├── server.js                     # Connects Prisma & starts Express HTTP listener
    │   ├── app.js                        # Configures helmet, cors, JSON parser, /health, /api, errorHandler
    │   ├── config/
    │   │   ├── env.js                    # Zod-validated environment loader
    │   │   └── db.js                     # PrismaClient singleton (switches URL on NODE_ENV=test)
    │   ├── middlewares/
    │   │   ├── auth.js                   # Bearer JWT verification middleware
    │   │   ├── roleGuard.js              # Designation-based RBAC middleware
    │   │   ├── validate.js               # Zod request validator (body/query/params)
    │   │   └── errorHandler.js           # Global JSON error formatter
    │   ├── routes/
    │   │   ├── index.js                  # Mounts all /api/* sub-routers
    │   │   ├── auth.routes.js            # /api/auth
    │   │   ├── book.routes.js            # /api/books
    │   │   ├── member.routes.js          # /api/members
    │   │   ├── txn.routes.js             # /api/txns
    │   │   ├── fine.routes.js            # /api/fines
    │   │   ├── staff.routes.js           # /api/staff
    │   │   ├── dealer.routes.js          # /api/dealers
    │   │   ├── software.routes.js        # /api/software
    │   │   └── report.routes.js          # /api/reports
    │   ├── controllers/                  # Express route handlers (one per resource)
    │   ├── services/                     # Business logic & DB calls (one per resource + googleBooks.service.js)
    │   ├── utils/
    │   │   ├── AppError.js               # Custom operational error class
    │   │   ├── dates.js                  # UTC date helpers (toUtcMidnight, isLeapYear, daysBetween, addDays)
    │   │   ├── dbErrors.js               # Maps PL/pgSQL & Prisma error codes to AppError
    │   │   ├── fineCalculator.js         # Calculates fine capped at book cost
    │   │   └── isbn.js                   # ISBN-10 & ISBN-13 checksum validator
    │   └── validators/                   # Zod schemas (common, auth, book, member, txn, fine, staff, dealer, software, report)
    └── tests/
        ├── helpers/                      # globalSetup.js, testDb.js, factories.js, tokens.js
        ├── unit/                         # Service & utility unit tests
        ├── integration/                  # Supertest API & workflow integration tests
        └── db/                           # PostgreSQL constraints, triggers, and procedures tests
```

*(Note: Subdirectories also contain local `readme.md` and `implementation.md` notes, and `server/coverage/` holds generated Jest HTML/lcov coverage reports.)*

### Database Schema, Triggers, Procedures & Views

#### Prisma Models & Tables (`server/prisma/schema.prisma` + migrations)
| Table | Model | Key Columns & Constraints |
| :--- | :--- | :--- |
| `book` | `Book` | `book_id` (PK), `title`, `author`, `isbn` (UNIQUE), `category`, `total_copies`, `avl_copies`, `publication`, `date_of_publish` (`DATE`), `cost` (`DECIMAL(10,2)`). Checks: `chk_copies` (`total_copies >= 0 AND avl_copies >= 0 AND avl_copies <= total_copies`), `chk_cost` (`cost >= 0`). |
| `member` | `Member` | `member_id` (PK), `full_name`, `email` (UNIQUE), `phone`, `join_date`, `renew_date`, `type_of_membership` (`Student`, `Regular`, `Premium`), `status` (`Active`, `Suspended`, `Expired`). Check: `chk_renew` (`renew_date >= join_date`). |
| `txn` | `Txn` | `txn_id` (PK), `book_id` (FK), `member_id` (FK), `issue_date`, `due_date`, `return_date`, `status` (default `'Issued'`; `'Issued'`, `'Renewed'`, `'Returned'`, `'Overdue'`). Checks: `chk_due` (`due_date >= issue_date`), `chk_return_date`. Partial unique index `uq_active_loan` on `(book_id, member_id) WHERE return_date IS NULL`. |
| `fine` | `Fine` | `fine_id` (PK), `txn_id` (UNIQUE FK), `member_id` (FK), `fine_amount` (`DECIMAL(10,2)`), `paid_status` (`Unpaid`, `Paid`, `Waived`), `reason`, `paid_date`. Check: `chk_fine` (`fine_amount >= 0`). |
| `membership_payment` | `MembershipPayment` | `payment_id` (PK), `member_id` (FK), `amount` (`DECIMAL(10,2)` > 0), `payment_type` (`Registration`, `Renewal`), `paid_at` (`DATE`). |
| `staff` | `Staff` | `staff_id` (PK), `staff_name`, `email` (UNIQUE), `phone_no`, `address`, `shift` (`Morning`, `Evening`, `Night`), `date_of_joining`, `qualification`, `designation` (`Admin`, `Librarian`), `password` (nullable bcrypt hash). |
| `dealer` | `Dealer` | `dealer_id` (PK), `company_name`, `contact_person`, `contact_num`, `email`, `address`. |
| `software` | `Software` | `software_id` (PK), `software_name`, `version`, `license_type`, `total_license` (> 0), `dealer_id` (FK), `expiry_date`. |
| `report_defaulters` | *(Raw SQL)* | `(report_date, member_id)` PK, `full_name`, `overdue_books`, `total_fine`. Populated by `sp_generate_defaulter_report`. |
| `report_expiries` | *(Raw SQL)* | `(report_date, item_type, item_id)` PK, `item_name`, `expiry_date`, `days_remaining`. Populated by `sp_expiry_report`. |

#### PL/pgSQL Triggers (`20261102_triggers` & `20261106_book_guard_error_order`)
- `trg_txn_before_issue` (`BEFORE INSERT ON txn` -> `fn_txn_before_issue()`): Locks the `book` row (`FOR UPDATE`), verifies `BOOK_NOT_FOUND`, `NO_COPIES_AVAILABLE`, `MEMBER_NOT_FOUND`, `MEMBER_NOT_ACTIVE`, `MEMBERSHIP_EXPIRED`, `LOAN_LIMIT_REACHED` (3/5/10 by tier), `UNPAID_FINES_EXCEED_LIMIT` (> Rs. 100), defaults `due_date` (+14 days, or +21 for Premium), sets `status = 'Issued'`, and decrements `book.avl_copies`.
- `trg_txn_before_return` (`BEFORE UPDATE OF return_date ON txn` -> `fn_txn_before_return()`): Prevents double return (`ALREADY_RETURNED`), rejects `return_date < issue_date` (`RETURN_BEFORE_ISSUE`), sets `status = 'Returned'`.
- `trg_txn_after_return` (`AFTER UPDATE OF return_date ON txn` -> `fn_txn_after_return()`): Increments `book.avl_copies` up to `total_copies`.
- `trg_book_guard` (`BEFORE UPDATE OF total_copies ON book` -> `fn_book_guard()`): Checks `TOTAL_BELOW_ON_LOAN` first, then `INVALID_COPY_COUNT`.

#### Stored Procedures & Views (`20261103_procedures`, `20261104_views_indexes`)
- **Procedures**: `sp_calculate_fines(p_as_of, p_rate DEFAULT 2)`, `sp_generate_defaulter_report(p_as_of)`, `sp_expiry_report(p_days, p_as_of DEFAULT CURRENT_DATE)`, `sp_pay_fine(p_fine_id, p_paid_date)`.
- **Views**: `v_overdue_loans`, `v_member_outstanding_fines`, `v_license_status`.
- **Indexes**: `idx_book_category`, `idx_txn_member_status`, `idx_txn_book_id`, `idx_fine_member_paid`, `idx_txn_overdue_partial` (`WHERE return_date IS NULL`), `idx_membership_payment_paid_at`.

### REST API Endpoints (`server/src/routes/`)

Health check: `GET /health` -> `{ status: 'healthy', timestamp }`. All `/api/*` routes below require `Authorization: Bearer <token>` except `/api/auth/login` and `/api/auth/signup`.

| Group | Method & Path | Access | Description |
| :--- | :--- | :--- | :--- |
| **Auth** | `POST /api/auth/login` | Public | Staff login (returns `{ token, user }`) |
| | `POST /api/auth/signup` | Public | Self-service signup (always creates `Librarian`) |
| | `GET /api/auth/profile` | Authenticated | Get current staff profile |
| | `PATCH /api/auth/profile` | Authenticated | Update name/phone/address or password |
| **Books** | `GET /api/books` | Authenticated | Paginated search (`q`, `category`, `author`, `isbn`, `page`, `limit`) |
| | `GET /api/books/lookup/:isbn` | Authenticated | Lookup metadata via Google Books / Open Library |
| | `GET /api/books/:id` | Authenticated | Get book by ID |
| | `POST /api/books` | Admin, Librarian | Create book (validates ISBN checksum & non-future publish date) |
| | `PUT /api/books/:id` | Admin, Librarian | Update book (locks row & adjusts `avlCopies` safely) |
| | `DELETE /api/books/:id` | Admin | Delete book (blocked if `BOOK_HAS_TRANSACTIONS`) |
| **Members** | `GET /api/members` | Authenticated | Paginated list/search (`q`, `status`, `type`, `page`, `limit`) |
| | `GET /api/members/:id` | Authenticated | Get member with fines & active loans |
| | `POST /api/members` | Admin, Librarian | Register member (+ optional `MembershipPayment` if `paymentAmount > 0`) |
| | `PUT /api/members/:id` | Admin, Librarian | Update member details |
| | `POST /api/members/:id/renew` | Admin, Librarian | Extend `renewDate` by 1 year (+ optional `Renewal` payment) |
| | `DELETE /api/members/:id` | Admin | Delete member (blocked if active loans, unpaid fines, or payment history) |
| **Transactions** | `GET /api/txns/overdue` | Authenticated | List unreturned loans past `asOf` (default now) |
| | `GET /api/txns/active` | Authenticated | Search active loans (`q`, `limit`) |
| | `GET /api/txns/member/:memberId` | Authenticated | Loan history for a member |
| | `GET /api/txns/:id` | Authenticated | Get transaction by ID |
| | `POST /api/txns/issue` | Admin, Librarian | Issue book (max 7-day advance `issueDate`, triggers enforce rules) |
| | `POST /api/txns/:id/return` | Admin, Librarian | Return book & auto-upsert overdue `Fine` |
| | `POST /api/txns/:id/renew` | Admin, Librarian | Renew active non-overdue loan once (+14 / +21 days) |
| **Fines** | `GET /api/fines` | Authenticated | Paginated fines (`paidStatus`, `memberId`, `page`, `limit`) |
| | `GET /api/fines/member/:memberId/outstanding` | Authenticated | Sum of `Unpaid` fines for a member |
| | `GET /api/fines/:id` | Authenticated | Get fine by ID |
| | `POST /api/fines/calculate` | Admin, Librarian | Call `sp_calculate_fines(asOf, rate)` |
| | `POST /api/fines/:id/pay` | Admin, Librarian | Call `sp_pay_fine(id, paidDate)` |
| | `POST /api/fines/:id/waive` | Admin | Waive unpaid fine with `reason` |
| **Staff** | `GET/POST /api/staff`, `GET/PUT/DELETE /api/staff/:id` | Admin | Full CRUD for staff directory (`shift`, `designation`) |
| **Dealers** | `GET /api/dealers`, `GET /api/dealers/:id` | Authenticated | List/get dealers with supplied software |
| | `POST/PUT/DELETE /api/dealers(/:id)` | Admin | Create, update, delete dealer (blocked if linked software exists) |
| **Software** | `GET /api/software`, `GET /api/software/expiring`, `GET /api/software/:id` | Authenticated | List/get software with computed `calculatedStatus` |
| | `POST/PUT/DELETE /api/software(/:id)` | Admin | Create, update, delete software packages |
| **Reports** | `GET /api/reports/defaulters` | Authenticated | Runs `sp_generate_defaulter_report` & returns snapshot |
| | `GET /api/reports/expiries` | Authenticated | Runs `sp_expiry_report` & returns upcoming expiries |
| | `GET /api/reports/circulation` | Authenticated | Monthly issued & returned counts (`year`, `month`) |
| | `GET /api/reports/popular` | Authenticated | Top borrowed books (`limit`) |
| | `GET /api/reports/financial` | Admin | Monthly membership + paid fine revenue (`year`, `month`) |

### Frontend Pages (`client/src/pages/`)
- `/books` -> `BooksPage.jsx`
- `/members` -> `MembersPage.jsx`
- `/circulation` -> `IssueReturnPage.jsx`
- `/fines` -> `FinesPage.jsx`
- `/software` -> `SoftwarePage.jsx`
- `/dealers` -> `DealersPage.jsx`
- `/staff` -> `StaffPage.jsx` (Admin only; non-Admins redirect to `/books`)
- `/reports` -> `ReportsPage.jsx`
- `/profile` -> `ProfilePage.jsx`
- Unauthenticated -> `LoginPage.jsx`

---

## 5. Getting Started

### Prerequisites
- **Node.js** 20+ and **npm**
- **PostgreSQL 16** (either via Docker Compose or local installation)

### 1. Database Setup
**Option A: Docker Compose (Recommended)**
```bash
docker compose up -d
```
This starts `library_postgres_16` on port `5432` with user `postgres`, password `postgres`, and database `library_dev`. Create `library_test` if running tests:
```bash
docker exec -it library_postgres_16 psql -U postgres -c "CREATE DATABASE library_test;"
```

**Option B: Local Linux PostgreSQL 16**
```bash
bash setup_pg.sh
```
This starts PostgreSQL, sets password `postgres`, recreates `library_dev` and `library_test`, and configures `pg_hba.conf` / `postgresql.conf`.

### 2. Environment Configuration
Copy `server/.env.example` to `server/.env` (or use the root `.env.example` as reference):
```env
PORT=4000
NODE_ENV=development
DATABASE_URL="postgresql://postgres:postgres@localhost:5432/library_dev?schema=public"
TEST_DATABASE_URL="postgresql://postgres:postgres@localhost:5432/library_test?schema=public"
JWT_SECRET="development-secret-key-at-least-32-chars-long"
JWT_EXPIRES_IN="8h"
GOOGLE_BOOKS_API_KEY=""
GATE_MAX_ATTEMPTS=3
GATE_MIN_TESTS=150
GATE_MAX_FLAKY=0
```
- `server/src/config/env.js` validates `PORT`, `NODE_ENV`, `DATABASE_URL`, `TEST_DATABASE_URL` (optional), `JWT_SECRET` (min 10 chars), `JWT_EXPIRES_IN`, and `GOOGLE_BOOKS_API_KEY` (optional).
- `client/src/api/http.js` optionally reads `VITE_API_BASE_URL` (defaults to `/api`, proxied by Vite to `http://localhost:4000`).

### 3. Install, Migrate & Seed
```bash
# Backend
cd server
npm install
npx prisma migrate deploy
npx prisma db seed

# Frontend (in a separate terminal)
cd client
npm install
```

**Seeded Credentials (`server/prisma/seed.js`)**:
- Admin: `alice.admin@library.internal` / `AdminPass123!` (also `diana.admin@library.internal`)
- Librarian: `bob.librarian@library.internal` / `AdminPass123!` (also `charlie.librarian@library.internal`, `evan.librarian@library.internal`)

### 4. Run Locally
```bash
# Terminal 1: Start API server (http://localhost:4000)
cd server && npm run dev

# Terminal 2: Start Vite frontend (http://localhost:5173)
cd client && npm run dev
```

### Batch Nightly Fine Calculation
To run `sp_calculate_fines` and refresh `report_defaulters` from the CLI:
```bash
cd server
npm run nightly:fines
# Or with explicit date and daily rate:
node scripts/run-nightly-fines.js 2026-12-05 2
```

---

## 6. Testing & Verification

All backend tests live in `server/tests/` and run against `TEST_DATABASE_URL` (`library_test`), which is automatically wiped and migrated before each Jest run by `server/tests/helpers/globalSetup.js`.

### Commands (run from `server/`)
- `npm test` — Runs `jest --runInBand` with coverage collection (`src/**/*.js`, excluding `src/server.js`). Enforces global coverage thresholds in `server/jest.config.js`: **90% branches, 95% functions, 95% lines, 95% statements**.
- `npm run test:db:reset` — Drops and recreates `library_test`, then runs `npx prisma migrate deploy`.
- `npm run test:gate` — Runs `scripts/tdd-gate.js`: requires at least `GATE_MIN_TESTS` (default `150` locally, `110` in `.github/workflows/ci.yml`), `0` flaky tests across up to `GATE_MAX_ATTEMPTS` retries, `0` skipped/pending tests, and `0` remaining failures.
- `npm run ci` — Runs `npm run test:db:reset && npm run test:gate`.

### Test Suites (`server/tests/`)
- `unit/`: `book.service.test.js`, `googleBooks.service.test.js`, `software.service.test.js`, `utils.dates.test.js`, `utils.fineCalculator.test.js`, `utils.isbn.test.js`
- `integration/`: `auth.test.js`, `api.test.js`, `workflow-improvements.test.js`
- `db/`: `constraints.test.js`, `triggers.test.js`, `procedures.test.js`

---

## 7. Developer Editing Guide

### Recipe 1: Add a New Column or Table
1. Add the model/field in `server/prisma/schema.prisma`.
2. Create a new timestamped migration folder under `server/prisma/migrations/<YYYYMMDD_name>/migration.sql` with your `ALTER TABLE` / `CREATE TABLE` SQL (and any `CHECK` constraints or triggers).
3. Apply to dev DB (`cd server && npx prisma migrate deploy`) and regenerate Prisma client (`npx prisma generate`).
4. Update the corresponding Zod schemas in `server/src/validators/`, services in `server/src/services/`, and if needed, `server/src/utils/dbErrors.js` to map any new `RAISE EXCEPTION` codes.

### Recipe 2: Add a New API Endpoint
1. Define request validation in `server/src/validators/<resource>.schema.js`.
2. Add business logic in `server/src/services/<resource>.service.js` (wrap Prisma errors with `mapDbError(error)`).
3. Add controller handler in `server/src/controllers/<resource>.controller.js`.
4. Register the route in `server/src/routes/<resource>.routes.js` using `auth`, `roleGuard([...])`, and `validate(...)` (and mount new routers in `server/src/routes/index.js`).
5. Add client helper in `client/src/api/endpoints.js`.

### Recipe 3: Add a New Frontend Page
1. Create `client/src/pages/<Feature>Page.jsx`.
2. Add the `<Route path="/..." element={...} />` in `client/src/App.jsx`.
3. Add the navigation link (and `pageNames` title entry) in `client/src/components/Layout.jsx` (set `adminOnly: true` if restricted to Admins).

### Important Gotchas
- **Database Triggers Own Circulation State**: Never manually update `book.avl_copies` when issuing or returning a book in application code—`trg_txn_before_issue` and `trg_txn_after_return` do this atomically in PostgreSQL.
- **Database Switching in Tests**: `server/src/config/db.js` uses `TEST_DATABASE_URL` only when `NODE_ENV === 'test'`. Jest sets `NODE_ENV=test` automatically, and `globalSetup.js` resets `library_test` on every run—never point `TEST_DATABASE_URL` at your development database.
- **TDD Gate Enforcement**: `npm run test:gate` fails if any test is skipped (`it.skip` / `test.skip`) or if total assertions drop below `GATE_MIN_TESTS`.
- **RBAC Enforcement**: Hiding a nav item in `Layout.jsx` or redirecting in `App.jsx` is UI-only; always enforce permissions with `roleGuard(['Admin'])` or `roleGuard(['Admin', 'Librarian'])` in `server/src/routes/*.routes.js`.
- **FK Truncation Order**: When resetting tables manually, truncate in dependency order (`membership_payment, fine, txn, software, dealer, staff, member, book`) with `RESTART IDENTITY CASCADE`, as done in `server/tests/helpers/testDb.js`.

---

## Output & Screenshots

### Stacks — Library Management System Dashboard
React + Tailwind + TanStack Query Books Inventory dashboard backed by PostgreSQL 16 & Express API.

![Stacks — Library Management System Dashboard](screenshots/output.png)
