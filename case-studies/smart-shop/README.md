# Smart Shop - Technical Case Study

## Overview

Smart Shop is a production collaborative shopping platform designed for mobile-first household and team use. It combines shared shopping lists, product catalog management, meal planning, recurring items, permissions, and real-time updates in one installable web application.

> This repository contains an architecture case study only. Production source code, account data, credentials, and commercial configuration remain private.

## Product capabilities

- Personal and shared shopping lists with archive workflows.
- Owner, editor, viewer, group, and administrator permissions.
- Central product catalog with categories, units, prices, and managed images.
- Meal planning and conversion of recipes into shopping items.
- Recurring lists, purchase history, and reminder preferences.
- Google OAuth and username/password authentication.
- Real-time workspace, catalog, and meal-plan updates.
- Mobile-first PWA behavior with offline-capable application assets.

## My role

I owned the full-stack and production implementation:

- Product workflow and mobile interaction design
- Browser application and API development
- PostgreSQL schema and migrations
- Authentication, authorization, and security controls
- Real-time update architecture
- Docker and Railway deployment
- Automated mobile, API, quality, and security checks
- Production smoke testing and release verification

## Architecture

```mermaid
flowchart TB
    Users["Household and team users"]
    Browser["Mobile-first PWA\nHTML, CSS, JavaScript"]
    API["Express 5 API\nBusiness rules and authorization"]
    SSE["Server-Sent Events\nWorkspace notifications"]
    DB[("PostgreSQL\nUsers, sessions, lists, groups, catalog")]
    Google["Google OAuth"]
    Railway["Railway\nDocker / Node.js 22"]
    CI["GitHub Actions\nQuality, tests and security"]

    Users --> Browser
    Browser <--> API
    API --> SSE
    SSE --> Browser
    API <--> DB
    API <--> Google
    Railway --> API
    Railway --> Browser
    CI --> Railway
```

## Data and permission model

PostgreSQL stores users, hashed sessions, lists, direct members, identity groups, group shares, product catalog data, invitations, security events, meal plans, and shopping preferences.

Access is calculated for every list:

- The owner can edit and manage sharing.
- An administrator can support the workspace.
- Direct members can be editors or viewers.
- Groups can receive editor or viewer access.
- Database foreign keys and cascading rules preserve consistency when users, groups, or lists are removed.

## Security model

- Passwords are hashed with bcrypt.
- Session tokens use 32 random bytes and only their SHA-256 hashes are stored in PostgreSQL.
- Authentication cookies are `HttpOnly`, `SameSite=Strict`, high priority, and secure in production.
- Login rate limiting combines client address and normalized username.
- API mutations validate same-origin requests.
- Helmet applies a restrictive Content Security Policy and other browser security headers.
- Input size, field length, numeric ranges, identifiers, and allowed icon values are constrained on the server.
- Administrative operations require explicit administrator authorization.
- Security-sensitive actions are written to a dedicated event log.
- Secrets remain in environment variables and Gitleaks scans the full Git history.

## Real-time collaboration

Server-Sent Events notify connected clients when lists, catalog entries, meal plans, or shopping preferences change. The event contains no customer payload; clients fetch the authorized state through the normal API. This keeps authorization in one place while providing immediate updates.

## Delivery pipeline

GitHub Actions runs:

- JavaScript syntax, HTML, CSS, and production-bundle validation.
- Mobile Playwright tests in Chromium.
- API integration tests against a PostgreSQL service container.
- Full-history Gitleaks secret scanning.
- High and critical dependency vulnerability blocking.
- Semgrep static security analysis.
- A post-deployment smoke test against public health and application assets.

The production image uses a multi-stage Docker build and runs as the non-root `node` user.

## Growth path

- Move real-time events to a shared broker when multiple application instances are required.
- Add centralized observability and alerting for API errors, database saturation, and active event connections.
- Formalize database migration versioning outside startup-time schema checks.
- Add recovery objectives and scheduled encrypted backups.
- Expand fine-grained permissions if workspace administration becomes more complex.

## Outcome

Smart Shop demonstrates full ownership of a collaborative product: user experience, relational access control, secure sessions, real-time synchronization, production infrastructure, and automated release quality.

