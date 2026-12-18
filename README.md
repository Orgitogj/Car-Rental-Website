# Vantage Rentals

> A multi-tenant car rental marketplace built with Django and PostgreSQL. Independent rental companies run their own fleet, pricing and bookings from a private console; customers search one shared catalogue and book without an account; a platform administrator oversees everything.

![Python](https://img.shields.io/badge/Python-3.12%2B-blue) ![Django](https://img.shields.io/badge/Django-6.0-green) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-database-blue) ![Tests](https://img.shields.io/badge/tests-220%2B-brightgreen)

## Screenshots

| Home | Vehicle catalogue |
| --- | --- |
| ![Home page](docs/screenshots/home.png) | ![Vehicle catalogue with filters and sorting](docs/screenshots/catalogue.png) |

| How it works | Functionalities (for rental companies) |
| --- | --- |
| ![How it works](docs/screenshots/how-it-works.png) | ![Functionalities page with company panel preview](docs/screenshots/functionalities.png) |

<!-- TODO: add company dashboard, platform console and contract signing screenshots -->


## Highlights

- **Tenant isolation done once, enforced twice** — a request-scoped company context plus controller decorators, *and* re-checks inside the service layer, so a controller that forgets a decorator still cannot touch another company's data.
- **Race-safe booking** — vehicle rows are locked (`select_for_update`) and availability is re-checked inside the transaction; prices are always recomputed server-side.
- **Legally-minded onboarding** — companies self-register, upload documents, and must e-sign a versioned partner contract (SHA-256 content and signature hashes, IP and user agent captured, signed contracts immutable) before their panel unlocks.
- **Audit trail** for sensitive actions, including *blocked* ones.
- **Read-only drill-in** — the platform admin can open any company's real console without being able to change anything.
- **Four languages** (Albanian, English, Italian, German) with a pure-Python gettext toolchain, plus light/dark theme.
- **No front-end framework** — hand-written CSS design system and ES-module JavaScript, no bundler, no CDN.

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
- [Configuration](#configuration)
- [User Roles](#user-roles)
- [Company Onboarding and Contracts](#company-onboarding-and-contracts)
- [Booking Flow](#booking-flow)
- [Architecture](#architecture)
- [Project Structure](#project-structure)
- [Testing](#testing)
- [Translations](#translations)
- [Deployment Notes](#deployment-notes)
- [Known Limitations](#known-limitations)
- [How to Review](#how-to-review)
- [Author](#author)

## Features

**Public site**
- Vehicle catalogue with free-text search, date-range availability, price/year/seats/horsepower ranges, brand/fuel/gearbox/category/company filters, sorting and pagination
- Works without JavaScript (plain GET form); with JavaScript, results update in place and URLs stay shareable
- Vehicle pages with photo gallery, specifications, paid add-ons, live quote and similar vehicles
- Guest booking with a `CR-XXXXXXXX` reference and confirmation email
- Booking lookup by reference + name, contact form (honeypot-protected), About / How it works / Functionalities pages

**Company console** (`/portal/`)
- Dashboard: revenue (today / 30 days / lifetime), bookings, utilisation, 30-day SVG chart, upcoming pickups and returns, attention list
- Bookings: search, filter, confirm or cancel individually or in bulk
- Fleet: add, edit, delete, list/unlist vehicles; multiple photos with cover selection
- Customers with lifetime value and history, add-on pricing, maintenance scheduling
- Excel exports: bookings, revenue, fleet, customers, maintenance
- Company profile and logo; partner contract signing and history

**Platform console** (`/console/`)
- Dashboard with platform-wide metrics and top companies
- Companies (create, edit, status active/pending/suspended, delete), users, fleet and bookings overviews
- Contact-message inbox, searchable audit log, command-palette search
- Contract management: publish new contract versions and see which companies have signed
- Excel exports: companies, bookings, revenue, fleet, customers, users, activity log

## Tech Stack

| Layer | Technology |
| --- | --- |
| Language / framework | Python, Django 6.0 (ORM, forms, auth, sessions, i18n, admin) |
| Database | PostgreSQL via `psycopg2-binary` |
| Images | Pillow (validates uploads) |
| Reports | openpyxl (`.xlsx`) |
| Config | python-dotenv |
| Front end | Django templates, CSS3 custom properties, native JavaScript ES modules |

## Getting Started

### Prerequisites

- Python 3.12 or newer
- A running PostgreSQL server (the engine is hard-coded; SQLite is not supported)
- No Node.js and no GNU gettext needed

### Installation

```bash
git clone https://github.com/Orgitogj/Car-Rental-Website.git
cd Car-Rental-Website

python -m venv venv
venv\Scripts\activate          # Windows
source venv/bin/activate       # macOS / Linux
```

Install the dependencies. `requirements.txt` in this repository is currently empty, so install the packages directly:

```bash
pip install "Django>=6.0" psycopg2-binary Pillow openpyxl python-dotenv
```

Create a `.env` file in the project root (see [Configuration](#configuration)), create an empty PostgreSQL database matching `DB_NAME`, then:

```bash
python manage.py migrate
python manage.py createsuperuser     # the platform administrator
python manage.py trans_compile       # compile translations (.mo files are not committed)
python manage.py runserver
```

Open `http://127.0.0.1:8000/` — it redirects to a language-prefixed URL such as `/en/`.

### First steps

1. Sign in at `/en/portal/login/` as the superuser you created and open the platform console.
2. Create a rental company (or register one at `/en/portal/register/`), sign its contract, and set its status to **active** — only active companies appear on the public site.
3. Sign in as the company owner, add vehicles with photos and add-ons.
4. Browse `/en/cars/` as a visitor and make a booking.

## Configuration

Configuration is read from the environment; `carrental/settings/base.py` loads a git-ignored `.env` during development.

```env
# --- Django core ---
DJANGO_SECRET_KEY=replace-me-with-a-long-random-string
DJANGO_DEBUG=True
DJANGO_ALLOWED_HOSTS=127.0.0.1,localhost
DJANGO_TIME_ZONE=Europe/Tirane

# --- Database ---
DB_NAME=SuperRental
DB_USER=postgres
DB_PASSWORD=
DB_HOST=localhost
DB_PORT=5432

# --- Email ---
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USE_TLS=True
EMAIL_HOST_USER=
EMAIL_HOST_PASSWORD=
DEFAULT_FROM_EMAIL=Car Rental <no-reply@carrental.local>

# --- Business rules ---
MIN_RENTAL_DAYS=3
DEFAULT_CURRENCY_SYMBOL=€

# --- Production only ---
# DJANGO_CSRF_TRUSTED_ORIGINS=https://example.com
# DJANGO_SECURE_SSL_REDIRECT=True
# REDIS_URL=redis://127.0.0.1:6379/1
```

`DJANGO_SECRET_KEY` is the only variable without a default; the app refuses to start without it. If `EMAIL_HOST_PASSWORD` is blank in development, emails are printed to the console instead of sent.

## User Roles

Roles are derived from the Django `User`, not a separate column: a superuser is the platform administrator, a user who owns a `Company` is a company account, and anyone else is a customer.

| Role | Entry point | Can do |
| --- | --- | --- |
| **Platform admin** | `/portal/login/` → `/console/` | Everything in the platform console above; open any company read-only; manage contract versions |
| **Company owner** | `/portal/login/` → `/portal/` | Manage only their own fleet, bookings, customers, add-ons, maintenance, reports and profile — after signing the contract |
| **Customer** | `/accounts/login/` | Browse, quote and book. Booking does not require an account |

The admin's read-only drill-in is enforced by the `company_manage_required` decorator on every mutating view *and* by `ensure_can_manage()` inside the services; templates merely hide the controls. A blocked write is recorded as `access.denied` in the audit log.

## Company Onboarding and Contracts

1. **Self-registration** (`/portal/register/`) — a multi-step form collects the owner's details, business details (legal name, city, address, state, TIN, tax number) and supporting documents, and requires accepting the terms. The company is created with status **pending**, so it is invisible to the public until an administrator activates it.
2. **Contract issued** — the active contract template is copied into a per-company `CompanyContract` with a reference (`CTR-YYYY-XXXXXXXX`) and a SHA-256 fingerprint of its text.
3. **Contract gate** — `ContractGateMiddleware` locks the company panel until the contract is signed; only the contract pages and their API are reachable meanwhile.
4. **Signing** — the owner types their full name. The signature records the signer, email, IP address, user agent and a signature hash over reference, content hash, typed name, email and timestamp. The text is verified against its fingerprint at signing time.
5. **Immutability** — signed contracts cannot be edited or deleted (`ContractImmutable`), and a template that has been signed cannot have its text changed; a new version must be published instead.
6. **Versioning** — publishing a new version from the platform console expires unsigned older contracts, issues the new one to every company and records a "renewal required" audit entry. Companies can also decline a contract.
7. **Audit** — issue, view, sign, reject, new version and renewal events are all logged.

## Booking Flow

1. On a vehicle page the browser asks `POST /api/quote/` for a price and availability answer; the server recomputes the same numbers at every later step.
2. Dates are validated: both present, pick-up not in the past, return after pick-up, at least `MIN_RENTAL_DAYS` (3 by default).
3. Pricing is entirely server-side. The client sends identifiers and dates only; day rate and add-on prices come from the database, and add-ons are restricted to the vehicle's own company and active rows.
4. Checkout creates the booking in a transaction that locks the vehicle row and re-checks availability, so two simultaneous customers cannot both succeed.
5. Availability uses a half-open interval: a rental ending on the 14th does not block one starting on the 14th. Search and booking share one definition.
6. The booking is stored as `pending` with a unique reference and a price snapshot; a "booking received" email is sent after commit.
7. The company confirms or cancels; confirmation triggers a second email via a `post_save` signal. Both transitions are audit-logged.
8. The customer can retrieve the booking at `/booking/lookup/` with the reference and name.

## Architecture

The project follows an MVC separation, with domain rules in a dedicated service/selector layer so controllers stay thin.

| Role | Responsibility | Location |
| --- | --- | --- |
| **Model** | State and business rules | `rental/models/`, `rental/services/`, `rental/selectors/`, `rental/reports/` |
| **View** | Presentation | `templates/`, `static/`, `rental/templatetags/ui.py` |
| **Controller** | Request handling | `rental/controllers/`, `rental/accounts/controllers.py`, `urls.py`, `rental/middleware.py` |

- **Services** own transactions, write the audit trail and re-check authorisation. **Selectors** hold read-only queries (dashboard metrics, catalogue search and facets).
- **Middleware** — `CompanyContextMiddleware` resolves the company in scope and whether the caller may *manage* or only *read* it; `ContractGateMiddleware` enforces the contract gate.
- **Routing** — every route is wrapped in `i18n_patterns` (`/en/cars/`, `/sq/cars/`). Sections: public, company (`/portal/`), console (`/console/`), JSON API (`/api/`).
- **Media** — vehicle photos, company logos and company documents are stored as binary columns in PostgreSQL and streamed by cached, ETagged controllers; nothing is written to disk.
- Two Django apps: `rental` (the domain) and `rental.accounts` (authentication and profile).

## Project Structure

```
carrental/                  Django project: settings/ (base, development, production), urls, wsgi/asgi
rental/
  models/                   companies, vehicles, bookings, customers, contracts, support, audit
  services/                 write operations: bookings, fleet, companies, customers, contracts, audit
  selectors/                read queries: metrics, search
  controllers/              public, company, superadmin, reports, contracts, booking_api, media, errors
  reports/                  workbook builder + report registry
  accounts/                 auth app: Profile, login/register controllers, forms, login backend
  management/commands/      trans_extract, trans_compile
  locale/                   sq, en, it, de catalogues
  tests/                    availability, booking rules, contracts, controllers, i18n, reports, templates, tenancy
  access.py                 CompanyContext, guards, decorators, contract gate
  middleware.py             company context + contract gate
  contract_text.py          default partner-agreement text
  i18n_tools.py             pure-Python .po parser / .mo writer
  signals.py                booking confirmation email
templates/                  base shells, components, public, company, superadmin, auth, errors
static/                     css/ (base, components, layouts, pages) and js/ (core, components, pages)
manage.py
```

## Testing

```bash
python manage.py test rental.tests
```

Over 220 tests across eight modules: availability, booking rules and pricing, contracts, controllers and routes, i18n, report exports, templates, and tenant isolation (including read-only enforcement).

## Translations

```bash
python manage.py trans_extract    # rescan source, refresh every .po
python manage.py trans_compile    # write the .mo files Django reads
```

`trans_extract` keeps existing translations and only adds or drops entries. Edit `msgstr` values in `rental/locale/<code>/LC_MESSAGES/django.po`, then compile. Both commands accept `--locale/-l`; `trans_compile --strict` fails on incomplete locales, and the compiler refuses translations whose placeholders do not match the source.

## Deployment Notes

`manage.py` defaults to `carrental.settings.development`. For production set `DJANGO_SETTINGS_MODULE=carrental.settings.production`, which enables HSTS, SSL redirect, secure cookies and hashed static filenames, and requires `DJANGO_ALLOWED_HOSTS`. Run `python manage.py collectstatic`, serve through a WSGI/ASGI server, and run `python manage.py check --deploy` before going live.

## Known Limitations

- No customer account dashboard: a registered customer's bookings are not linked to their login; bookings are retrieved by reference and name.
- Images and documents live in PostgreSQL rather than object storage, which is simple but does not scale to very large media volumes.
- PostgreSQL is required; there is no SQLite fallback.
- `requirements.txt` is currently empty; dependencies are listed above.

## How to Review

- **Tenant isolation** — sign in as two company owners and try the other's URLs (expect 403); see `rental/tests/test_tenancy.py`.
- **Read-only enforcement** — as admin, open a company and attempt a write; an `access.denied` entry appears in the activity log.
- **Server-side pricing** — tamper with dates or add-on ids posted to `/api/quote/`; totals are recomputed from the database.
- **Availability and concurrency** — book a range, then search an overlapping range; see `test_availability.py` and `test_booking_rules.py`.
- **Contract rules** — sign a contract, then try to edit or delete it; see `test_contracts.py`.
- **Audit trail** — perform a create, update, delete and export, then check `/console/activity/`.
- **Internationalisation** — switch language and run `python manage.py trans_compile --strict`.
- **Configuration hygiene** — no secrets are committed; everything comes from the git-ignored `.env`.

## Author

[Orgitogj](https://github.com/Orgitogj) on GitHub
<!-- TODO: add your full name, LinkedIn / portfolio / email -->

## License

<!-- TODO: choose a license (e.g. MIT) and add a LICENSE file -->
