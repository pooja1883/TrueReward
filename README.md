# TrueReward — Smart Loyalty & Product Authenticity Management System

A secure PHP & MySQL (XAMPP) web application enabling a physical-goods manufacturer to validate factory-issued codes inside sealed packaging, reward verified code claims, prevent code fraud, and manage loyalty operations through an admin portal.

> **Current Project Stage**: **Phase 7 — Documentation and Final Release** *(All seven phases completed. Awaiting final review and approval.)*

---

## Table of Contents

- [Project Overview](#project-overview)
- [Features & User Roles](#features--user-roles)
- [Technology Stack](#technology-stack)
- [Prerequisites](#prerequisites)
- [Installation & XAMPP Setup](#installation--xampp-setup)
- [Database Import](#database-import)
- [Environment Configuration & Key Generation](#environment-configuration--key-generation)
- [First Admin Setup](#first-admin-setup)
- [Application URLs](#application-urls)
- [Troubleshooting](#troubleshooting)
- [Running the Tests](#running-the-tests)
- [Known Limitations](#known-limitations)
- [GitHub Repository](#github-repository)
- [Documentation Index](#documentation-index)
- [Development Phase History](#development-phase-history)
- [Commit History](#commit-history)

---

## Project Overview

TrueReward is a full-stack web application for a physical-goods manufacturer that:

1. **Verifies product possession** via concealed, factory-issued scratch-off codes inside sealed packaging. Customers scan or type the code to prove they own the physical product.
2. **Rewards verified code claims** with loyalty points that can be redeemed for catalogue rewards.
3. **Prevents fraud** using cryptographic code storage, row-level database locking, rate limiting, velocity anomaly flagging, and admin review workflows.
4. **Manages operations** through a fully featured admin portal covering products, batches, codes, campaigns, rewards, customers, fraud, analytics, and audit logs.

### Purchase-Verification Scope & Limitations

- A successful code claim proves **possession of a valid factory-issued code inside the packaging**.
- It does **not** independently prove a retail transaction or guarantee the product was purchased from an authorised retailer.
- The project does **not** integrate receipts, retailers, or point-of-sale (POS) systems.

---

## Features & User Roles

### Two User Roles

| Role | Access |
| :--- | :--- |
| **Customer** | Register, log in, claim product codes via QR scan or manual entry, earn and spend loyalty points, view tier status and campaigns, complete challenges, earn badges, leave verified feedback, and browse recommendations. |
| **Admin** | Log in via the admin portal, manage products/batches/codes/rewards/redemptions/campaigns, review fraud events and audit logs, export analytics and CSV reports, and configure the loyalty program. |

### Core Features

1. **Packaging-Code Purchase Verification** — HMAC-SHA-256 lookup of factory-issued codes; AES-256-GCM encryption for secure reprinting.
2. **Anti-Fraud & Single-Use Protection** — `SELECT … FOR UPDATE` row locking, `UNIQUE` constraints, rate limiting per user and per hashed IP, and anomaly flagging.
3. **Authoritative Points Ledger** — Append-only `points_ledger` with FIFO allocation (`points_ledger_allocations`), deficit tracking for `claim_reversal`, and optional configurable expiry.
4. **Reward Redemption Lifecycle** — `Pending → Approved → Fulfilled` (or `Cancelled` with automatic refund).

### Eight Approved Enhancements

1. **Loyalty Membership Tiers** — Bronze, Silver, Gold, Platinum with configurable thresholds and tier-gated rewards.
2. **Smart Bonus Campaigns** — Date-windowed campaigns adding flat bonus points or multipliers per product.
3. **Product Batch Tracking** — Batch codes, factory lines, manufacture/expiry dates, recall/status management.
4. **Advanced Fraud Detection** — Velocity anomaly flagging, multi-account IP pattern detection, admin review workflow.
5. **Achievement Badges & Monthly Challenges** — Synchronous evaluation on successful claims; deduplication and concurrent-safe challenge completion.
6. **Verified Product Feedback & Reviews** — One review per verified claim; admin moderation.
7. **Personalised Reward Recommendations** — Rule-based matching on purchase history, available balance, and membership tier.
8. **Product Authenticity Verification** — Standalone "Verify Only (Do Not Claim)" flow for logged-in customers.

### Four Additional Enhancements

1. **Plain-Language Code Failure Messages** — Controlled, user-friendly claim outcomes without leaking SQL, cryptographic details, or fraud thresholds.
2. **Points-to-Reward Gap Indicator** — Dashboard widget showing the 1–2 closest eligible rewards with `"X more points"` label and progress bar.
3. **Points Expiry Nudges with Auto-Suggested Redemption** — Disabled by default (`POINTS_EXPIRY_DAYS=0`); when enabled, shows non-blocking expiry banner and suggests the highest-cost affordable eligible reward.
4. **Instant Reward Preview Before Redeem** — Read-only confirmation preview; final redemption re-verifies balance, stock, and tier under transaction locks.

---

## Technology Stack

| Layer | Technology |
| :--- | :--- |
| **Frontend** | HTML5, CSS3, JavaScript (ES6), Bootstrap 5, Chart.js, `html5-qrcode` |
| **Backend** | PHP 8.2 (framework-free modular MVC-inspired architecture) |
| **Database Access** | PDO with prepared statements (`ATTR_EMULATE_PREPARES => false`) |
| **Database** | MySQL / MariaDB 10.4+ (InnoDB, `utf8mb4`) |
| **QR Generation** | Pure-PHP SVG QR generator (no `gd` extension required) |
| **Environment** | XAMPP on Windows (Apache + MySQL/MariaDB + PHP) |

---

## Prerequisites

- **XAMPP** (Apache 2.4+, PHP 8.2+, MariaDB/MySQL 10.4+) installed at `C:\xampp`
- **Windows PowerShell** 5.1+ (for key generation commands below)
- `mod_rewrite` enabled in Apache (enabled by default in XAMPP)
- `AllowOverride All` set for the `htdocs` directory (default in XAMPP)
- PHP extensions: `pdo_mysql`, `openssl`, `mbstring`, `json` (all enabled by default in XAMPP PHP 8.2)

---

## Installation & XAMPP Setup

### 1. Place the project

Clone or copy the repository into your XAMPP web root so the directory is exactly:

```
C:\xampp\htdocs\TrueReward\
```

Confirm that `C:\xampp\htdocs\TrueReward\public\index.php` exists.

### 2. Start Apache and MySQL

Open the **XAMPP Control Panel** and start both **Apache** and **MySQL** before proceeding.

---

## Database Import

Open Windows PowerShell and run:

```powershell
cd C:\xampp\htdocs\TrueReward
C:\xampp\mysql\bin\mysql.exe -u root < database\schema.sql
C:\xampp\mysql\bin\mysql.exe -u root < database\seed.sql
```

This creates the `truereward` database with 21 InnoDB tables, all foreign keys, unique constraints, and check constraints, then loads catalogue seed data (membership tiers, products, batches, rewards, campaigns, badges, challenges).

> If your MariaDB root has a password, add `-p` to each command:
> `C:\xampp\mysql\bin\mysql.exe -u root -p < database\schema.sql`

See [database/README.md](database/README.md) for schema details and ledger reconciliation queries.

---

## Environment Configuration & Key Generation

### 1. Copy the template

```powershell
cd C:\xampp\htdocs\TrueReward
Copy-Item .env.example .env
```

The `.env` file **must be at the project root** (`C:\xampp\htdocs\TrueReward\.env`), **not** inside `public/`.

### 2. Generate three independent cryptographic keys

Run the following commands in Windows PowerShell. Each command produces one independent 64-character hex (256-bit) key:

```powershell
$rng = [System.Security.Cryptography.RandomNumberGenerator]::Create()
$bytes = New-Object byte[] 32
1..3 | ForEach-Object {
    $rng.GetBytes($bytes)
    ([System.BitConverter]::ToString($bytes) -replace '-', '').ToLowerInvariant()
}
```

Copy the three output lines into your `.env` file:

```dotenv
CODE_HMAC_KEY=<first 64-char hex key>
CODE_ENCRYPTION_KEY=<second 64-char hex key>
APP_IP_HASH_KEY=<third 64-char hex key>
```

Also generate a strong `ADMIN_SETUP_TOKEN` (at least 16 random characters) using the same method (use a 4th key run, or any password manager) and set it in `.env`.

### 3. Configure the database connection

Verify or update these values in `.env`:

```dotenv
DB_HOST=127.0.0.1
DB_PORT=3306
DB_NAME=truereward
DB_USER=root
DB_PASS=              # leave blank if your MariaDB root has no password
DB_CHARSET=utf8mb4
```

### 4. Session security (local vs production)

```dotenv
APP_ENV=local                  # keep "local" for XAMPP HTTP development
SESSION_COOKIE_SECURE=false    # must be false when APP_ENV=local over HTTP
```

For a production HTTPS deployment:
```dotenv
APP_ENV=production
SESSION_COOKIE_SECURE=true     # required; application fails closed if false in production
```

---

## First Admin Setup

The first admin account must be created via the CLI-only setup script. It refuses to run if any admin already exists, and requires the `ADMIN_SETUP_TOKEN` from `.env`:

```powershell
cd C:\xampp\htdocs\TrueReward
C:\xampp\php\php.exe scripts\setup_admin.php
```

The script will interactively prompt for:
- Admin full name
- Admin email address
- Admin password (hidden — not shown while typing)

After creating the initial admin:
1. Clear `ADMIN_SETUP_TOKEN` in `.env` (or remove the line entirely).
2. Restrict access to `scripts/setup_admin.php` — it must **never** be accessible over HTTP (blocked by `.htaccess`).

---

## Application URLs

With Apache and MySQL running in XAMPP:

| URL | Destination |
| :--- | :--- |
| `http://localhost/TrueReward/` | Auto-redirects (HTTP 302) to `public/` |
| `http://localhost/TrueReward/public/` | Customer login (default page) |
| `http://localhost/TrueReward/public/index.php?page=auth/login` | Customer Sign In |
| `http://localhost/TrueReward/public/index.php?page=auth/register` | Customer Registration |
| `http://localhost/TrueReward/public/index.php?page=admin/login` | Admin Sign In |

**Optional (production-style Apache VirtualHost)**: Point Apache `DocumentRoot` directly to `C:\xampp\htdocs\TrueReward\public` with `AllowOverride All` and update `APP_URL` in `.env`. This keeps `app/`, `config/`, `database/`, `storage/`, and `tests/` entirely outside the web root.

---

## Troubleshooting

| Symptom | Likely Cause | Fix |
| :--- | :--- | :--- |
| **HTTP 500 Configuration Error** | Missing `.env` or placeholder keys | Create `C:\xampp\htdocs\TrueReward\.env` from `.env.example` and replace `CODE_HMAC_KEY`, `CODE_ENCRYPTION_KEY`, `APP_IP_HASH_KEY` with real 64-char hex keys. When `APP_ENV=local`, the error page will state which file is missing. |
| **HTTP 500 — secure cookies required** | `APP_ENV=production` with `SESSION_COOKIE_SECURE=false` | Set `SESSION_COOKIE_SECURE=true` for production HTTPS, or change `APP_ENV=local` for local HTTP. |
| **HTTP 503 Service Unavailable** | MySQL not running or missing DB config | Start MySQL in XAMPP Control Panel, import `database\schema.sql`, and verify `DB_HOST`, `DB_NAME`, `DB_USER` in `.env`. |
| **`Index of /truereward` directory listing** | `.htaccess` missing or `AllowOverride` disabled | Confirm `C:\xampp\htdocs\TrueReward\.htaccess` exists and `AllowOverride All` + `mod_rewrite` are enabled in `C:\xampp\apache\conf\httpd.conf` (default in XAMPP). |
| **Admin setup script refuses to run** | Admin already exists, or wrong token | Check `ADMIN_SETUP_TOKEN` in `.env` matches what you enter; ensure the `users` table has no rows with `role='admin'`. |
| **QR camera scanning not working** | Browser/HTTPS requirement | `html5-qrcode` requires HTTPS or `localhost` in most browsers. On XAMPP `localhost`, camera access is allowed. Ensure no other tab holds the camera. |

---

## Running the Tests

All automated test suites require XAMPP Apache and MariaDB to be running. Each suite starts its own temporary HTTP server and uses the live `truereward` database (cleaning up its own test rows):

```powershell
cd C:\xampp\htdocs\TrueReward

# Phase 3 — Authentication & security
C:\xampp\php\php.exe tests\phase3_auth_test.php

# Phase 4 — Core loyalty, concurrency, cryptography
C:\xampp\php\php.exe tests\phase4_loyalty_test.php

# Phase 5 — 12 loyalty enhancements, expiry, challenges
C:\xampp\php\php.exe tests\phase5_enhancements_test.php

# Phase 6 — Analytics, fraud review integrity, security headers
C:\xampp\php\php.exe tests\phase6_analytics_security_test.php
```

**Latest regression results** (as of Phase 7 final verification):

| Suite | Tests | Passed | Failed |
| :--- | :--- | :--- | :--- |
| `phase3_auth_test.php` | 19 | 19 | 0 |
| `phase4_loyalty_test.php` | 18 | 18 | 0 |
| `phase5_enhancements_test.php` | 16 | 16 | 0 |
| `phase6_analytics_security_test.php` | 8 | 8 | 0 |

See [tests/TEST_PLAN.md](tests/TEST_PLAN.md) for the full test-case inventory, status of each scenario, and distinction between automated and pending manual tests.

---

## Known Limitations

1. **Physical QR camera scanning** (`html5-qrcode`) is verified in the browser UI code but has not been tested with a real device camera in an automated test suite. Manual browser testing is required.
2. **Responsive viewport inspection** (375px, 430px, 768px, 1366px, 1920px) is pending manual Chrome browser verification. Chrome DevTools remote debugging was not available during automated test runs.
3. **Deployment URL**: The application is a local XAMPP project; no live production deployment exists.
4. **No retail/POS integration**: Code claims prove possession of a factory-issued code, not a retail purchase receipt.
5. **Admin-only reward management**: Reward creation, pricing, and fulfillment are entirely admin-managed with no self-service customer configuration.
6. **Points-multiplier tier perks** (`membership_tiers.points_multiplier` values `1.00x`, `1.10x`, `1.25x`, `1.50x`) are seeded but applied as `1.00x` pending project-owner confirmation of Unresolved Decision #1 in [ASSUMPTIONS.md](ASSUMPTIONS.md).
7. **`gd` extension not required**: QR generation uses pure-PHP SVG output. PNG output is available if `extension=gd` is enabled in `C:\xampp\php\php.ini`.

---

## GitHub Repository

**Repository**: [https://github.com/ChiragPatelK/temp2](https://github.com/ChiragPatelK/temp2)

**Deployed Application URL**: Not applicable (local XAMPP project; no live deployment exists).

---

## Documentation Index

| File | Purpose |
| :--- | :--- |
| [ARCHITECTURE.md](ARCHITECTURE.md) | System layers, ER diagram, cryptography, security controls, and transaction workflows |
| [ASSUMPTIONS.md](ASSUMPTIONS.md) | Business rules, configurable defaults, and open decisions |
| [database/README.md](database/README.md) | Schema import, allocation model, and ledger reconciliation guide |
| [tests/TEST_PLAN.md](tests/TEST_PLAN.md) | Complete test-case inventory with status of each scenario |
| [AI_LOG.md](AI_LOG.md) | Record of AI-assisted work, review findings, mistakes, and verification outcomes |

---

## Development Phase History

| Phase | Status | Description |
| :--- | :--- | :--- |
| **Phase 1** | ✅ Completed | Project planning, architecture, 21-table InnoDB schema, seed data, `ARCHITECTURE.md`, `ASSUMPTIONS.md`, `TEST_PLAN.md` |
| **Phase 2** | ✅ Completed | Complete frontend UI: 15 customer/auth screens, 13 admin screens, Bootstrap 5 design system, Chart.js, `html5-qrcode` |
| **Phase 3** | ✅ Completed | Backend foundation and authentication: MVC core, all middleware, `AuthService`, `AuthController`, `setup_admin.php` |
| **Phase 4** | ✅ Completed | Core loyalty: products/batches CRUD, cryptographic code generation, QR SVG rendering, claims, ledger, rewards/redemptions |
| **Phase 5** | ✅ Completed | 12 loyalty enhancements: tiers, campaigns, batch tracking, fraud, badges & challenges, feedback, recommendations, expiry, claim reversal |
| **Phase 6** | ✅ Completed | Admin analytics (real DB queries), Chart.js reporting, fraud review workflow, audit log viewer, security hardening, test suites |
| **Phase 7** | ✅ Completed | Final documentation, complete regression verification, README/ARCHITECTURE/ASSUMPTIONS/AI_LOG/TEST_PLAN updates, release report |

---

## Commit History

| Commit | Message |
| :--- | :--- |
| `df71f67` | `chore: establish project structure and database architecture` |
| `9ad5e18` | `docs(phase-1): strengthen schema integrity, ledger rules and DB verification` |
| `5e2f66c` | `docs(phase-1): integrate four additional enhancements into blueprint` |
| `b781803` | `docs(phase-1): refine claim reversal allocations, integrity checks and wording` |
| `145a77c` | `docs(phase-1): resolve claim-reversal deficit and negative-balance rules` |
| `0017a0f` | `feat: build responsive customer and admin interfaces` |
| `7798c39` | `fix(phase-2): clarify QR placeholders and affordable reward gap display` |
| `aca71ab` | `docs(phase-2): sync README and AI_LOG phase plan and status` |
| `dc9e552` | `feat: implement backend core, authentication and role access` |
| `26fd19e` | `fix(phase-3): harden IP hash key, concurrent admin setup and session config` |
| `ff280af` | `fix(phase-3): remove visible password fallback in setup_admin` |
| `3f59946` | `feat: add products, batches, secure codes, claims, ledger and rewards` |
| `a98a5c9` | `fix(phase-4): harden code block concurrency and reward tier eligibility` |
| `275152f` | `fix(phase-4): lock batch generation and export/reprint transactions` |
| `42562f6` | `feat(phase-5): implement 12 loyalty enhancements, allocations and moderation` |
| `2139026` | `fix(phase-5): wire points expiry, stacked campaign limits, challenge clawbacks and verify-only flow` |
| `778617e` | `fix(phase-5): make points expiry fail closed and reconcile challenge clawback deficits` |
| `76f21ca` | `feat(phase-6): add live admin analytics, audit viewer, security hardening and responsive UI` |
| `90b5de5` | `fix(phase-6): enforce transactional fraud-review locking, audit atomicity and test reconciliation` |
| `76fac3f` | `fix(xampp): resolve startup config errors and block root directory listing` |
