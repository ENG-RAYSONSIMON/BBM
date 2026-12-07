# Beauty Business Manager (BBM)

**A multi-tenant SaaS for Tanzanian cosmetics and beauty shops: sales, stock, purchases, expenses and profit in one app, in Kiswahili and English.**

<!-- DEMO GIF: record the sale screen (/pos) and the dashboard, save it as docs/demo.gif, then replace this line with:
![BBM demo](docs/demo.gif)
-->

Each business (tenant) gets its own products, stock, customers, staff and reports, and can never see another business's data.

**Docker from day one:** the whole development stack (PostgreSQL, Redis, API, frontend and a mail catcher) starts with one `docker compose up`, and production runs from images built by GitHub Actions through a separate Compose file.

## Key features

- **Sales and credit:** one atomic sale screen. Stock is taken from the earliest-expiring batches, expired stock is never sold, and price and cost are snapshotted. Customers can pay part or nothing, and repayments are tracked per sale and per customer.
- **Inventory:** products with SKU or barcode, reorder levels and expiry dates. Stock is held per batch as the sum of an append-only ledger, with live low-stock and expiry views.
- **Purchases and expenses:** draft and receive purchases into batches, record expenses by category with an optional receipt photo or PDF.
- **Profit and reports:** net profit (gross profit minus expenses) on the dashboard. Reports by day, week, month or year with charts and CSV export.
- **Staff and roles:** owner, admin, cashier and seller accounts driven by a permissions table. Sellers see only their own sales and never see buying cost or profit.
- **Notifications and audit:** low-stock and expiry alerts, plus an append-only audit log of deletes, voids, settings and role changes.
- **Kiswahili (default) and English** across the whole app, including server error messages.

## Engineering highlights

- **Tenant isolation by design:** every tenant model goes through a central manager, and the business ID comes from a signed JWT claim, never from the client. Every detail endpoint has a cross-tenant 404 test.
- **Tamper-resistant records:** database triggers make the audit log, stock movements and payments append-only, even against raw SQL.
- **Table-driven permissions:** `Role → RolePermission → Permission`, so a new role needs no code change.
- **Safe by default:** rate limiting on register, login and password reset, rotating and blacklisted refresh tokens, single-use hashed reset tokens.
- **Documented and tested:** OpenAPI schema with Swagger UI, about 300 backend tests and 110+ frontend tests.

## Tech stack

| Layer | Tools |
| --- | --- |
| Backend | Python, Django 6, Django REST Framework, SimpleJWT, drf-spectacular (OpenAPI) |
| Frontend | React 19, TypeScript, Vite, Tailwind CSS 4, shadcn/ui, TanStack Query, React Hook Form, Zod, Recharts, i18next |
| Data | PostgreSQL 15, Redis 7 |
| Docker and DevOps | Docker and Docker Compose for development and production, nginx and gunicorn in production, GitHub Actions publishing images to GHCR, Dokploy/Traefik on a VPS |

## Run it with Docker

Nothing to install except Docker (Compose v2) and Git. Ports 5173, 8000, 5433, 6379 and 8025 must be free.

| Container | What it runs |
| --- | --- |
| `db` | PostgreSQL 15 |
| `redis` | Redis 7, used for rate-limit counters |
| `backend` | Django API (hot reload) |
| `frontend` | React app on the Vite dev server (hot reload) |
| `mailpit` | Catches the emails the app sends, such as password resets |

Production uses a separate `compose.production.yml` that adds nginx, gunicorn and a scheduler for stock alerts and cleanup.

```bash
git clone https://github.com/ENG-RAYSONSIMON/BBM.git
cd BBM
cp .env.example .env                    # set POSTGRES_DB, POSTGRES_USER, POSTGRES_PASSWORD
cp backend/.env.example backend/.env    # set DJANGO_SECRET_KEY and DATABASE_URL
docker compose up -d --build
docker compose exec backend python manage.py migrate
```

Open http://localhost:5173, click **Register** and create a business. Add products, receive a purchase to bring stock in, then sell from the sale screen.

| URL | What |
| --- | --- |
| http://localhost:5173 | The app |
| http://localhost:8000/api/docs/ | Swagger UI (development only) |
| http://localhost:8025 | Mailpit: the password-reset emails the app sends |

Run the tests:

```bash
docker compose exec backend python manage.py test
docker compose exec frontend npm test
```

The full developer guide (env files, API examples, troubleshooting) is in [`docs/DEVELOPMENT.md`](docs/DEVELOPMENT.md), and production setup is in [`docs/DEPLOYMENT.md`](docs/DEPLOYMENT.md).

## Project status

Phases 1 to 4 are built: identity and tenants, catalog and inventory, the sales and money path, and reporting, notifications, audit and staff. The first production deployment is in progress.

## Roadmap

- [ ] First production deployment
- [ ] Other payment methods (cash is the only one today)
- [ ] Partial returns and an overselling override
- [ ] Screen to edit role permissions
- [ ] Loyalty program and two-factor login
- [ ] Printed receipts
- [ ] Real SMS and WhatsApp notifications
