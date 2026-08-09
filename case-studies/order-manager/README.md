# Order Manager - Technical Case Study

## Overview

Order Manager is a production web application that centralizes order intake, fulfillment, shipping, customer messaging, pickup confirmation, and operational history.

The system was designed for a small-to-medium business that needed a single source of truth across spreadsheets, e-commerce sites, shipping providers, and SMS communication.

> This repository contains an architecture case study only. Production source code, customer data, credentials, and commercial configuration remain private.

## Problem

Order information arrived from several channels and required repeated manual work. Status updates, shipping operations, customer communication, and pickup confirmation were not managed in one consistent workflow.

The product needed to:

- Import Excel files with reusable field mappings and duplicate detection.
- Synchronize orders and products from WooCommerce and MainWP.
- Track order and delivery status independently.
- Support ShipOS and Chita shipping connections.
- Send personalized SMS messages without blocking the user interface.
- Let customers confirm pickup without creating an internal account.
- Preserve an operational audit trail and recover archived orders.
- Run securely in production with controlled cost and maintenance overhead.

## My role

I owned the implementation end to end:

- Product analysis and workflow design
- Frontend and backend development
- Data model and migrations
- Third-party API integrations
- Authentication and application security
- Docker and Railway deployment
- Cloudflare Zero Trust access configuration
- CI/CD, automated tests, and security checks
- Production troubleshooting and operational improvements

## Architecture

```mermaid
flowchart TB
    Staff["Internal users"]
    Customer["Customer pickup link"]
    CF["Cloudflare Zero Trust\nDNS, TLS, access policy"]
    Railway["Railway\nDocker / Node.js 22"]

    subgraph Application["Modular monolith"]
        UI["React 19 + Vite\nRTL operational UI"]
        API["Express API\nAuth and business rules"]
        Worker["Message worker\nPersistent SMS queue"]
        ORM["Prisma ORM\nTransactions and migrations"]
    end

    Data[("Persistent volume\nSQLite, sessions, files")]
    SMS["Micropay SMS"]
    Commerce["WooCommerce / MainWP"]
    Shipping["ShipOS / Chita"]
    CI["GitHub Actions\nTests and security gates"]

    Staff --> CF
    Customer -->|"Public path only"| CF
    CF --> Railway
    Railway --> UI
    UI -->|"Same-origin session"| API
    API --> ORM
    Worker --> ORM
    ORM --> Data
    Worker --> SMS
    API <--> Commerce
    API <--> Shipping
    CI --> Railway
```

## Key engineering decisions

### Modular monolith

The system currently runs as one deployable service to reduce cost and operational complexity. The API, domain logic, integrations, and background worker remain separated in code, so the worker and database can be extracted when scale requires it.

### Persistent asynchronous messaging

SMS requests are written to a database-backed queue. A worker sends them through Micropay and records the provider ID, status, attempt count, timestamp, and failure reason. External provider latency does not block the user-facing API.

### Two-axis status model

Order status and delivery status are separate. This models real workflows more accurately than one combined status field and supports delivery, pickup, completion, and archive flows without ambiguous transitions.

### Transactional audit trail

Important status changes and their audit events are persisted in the same database transaction. This prevents the order state and operational history from drifting apart.

### Extensible data model

Normalized custom fields allow new business data to be added, displayed, filtered, and sorted without introducing a schema migration for every customer-specific field.

## Security model

- Cloudflare Zero Trust protects the internal application at the network edge.
- Business API routes require an authenticated server-side session.
- Passwords are hashed with bcrypt and optional TOTP provides a second factor.
- Login and public endpoints use rate limiting.
- Session IDs are regenerated after authentication.
- Production cookies are `HttpOnly`, `Secure`, and `SameSite=Lax`.
- Integration credentials stored in the database are encrypted with AES-256-GCM.
- Infrastructure credentials are stored as Railway environment variables, not in source control.
- Public pickup confirmation uses an unguessable UUID token, rate limiting, minimal data exposure, and idempotent updates.
- Error responses do not expose stack traces or internal file paths.

## Delivery and quality

Every change to the main branch is evaluated by GitHub Actions:

- Server unit and integration tests
- Frontend lint and production build
- Playwright end-to-end tests in Chromium
- Gitleaks full-history secret scanning
- Dependency vulnerability policy using npm audit
- Semgrep static application security testing
- OWASP ZAP baseline dynamic security scan
- Multi-stage Docker production build and Railway deployment

## Data and operations

Prisma manages the data model and production migrations. SQLite is stored on a Railway persistent volume and is appropriate for the current single-instance workload. A protected backup endpoint creates a consistent SQLite backup.

The planned growth path is explicit:

1. Move to PostgreSQL when concurrent writes or multiple application instances require it.
2. Run the worker as a separate service with atomic message claiming, backoff, and a dead-letter queue.
3. Add role-based access control when the team requires distinct permissions.
4. Add scheduled encrypted off-platform backups and recovery drills.
5. Add centralized metrics, error monitoring, queue-depth alerts, and availability objectives.

## Outcome

The result is a single operational workflow across order intake, fulfillment, shipping, customer communication, and pickup confirmation. The architecture keeps the current system understandable and cost-conscious while preserving clear paths for future scale.

