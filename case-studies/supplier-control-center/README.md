# Supplier Control Center - Solution Design Case Study

## Status

Architecture and implementation plan. This case study does not present the system as a completed production deployment.

## Objective

Supplier Control Center is designed to turn inconsistent supplier Excel and CSV reports into validated, normalized, traceable data for operational reporting, payment reconciliation, and delivery reconciliation.

## Planned workflow

```mermaid
flowchart LR
    Files["Supplier Excel / CSV files"]
    Archive["Immutable source archive"]
    Adapter["Supplier-specific adapter"]
    Validate["Normalize, validate and preview"]
    Hash["SHA-256 duplicate check"]
    Import["Protected import function"]
    DB[("PostgreSQL\nsupplier_reports schema")]
    Views["Controlled reporting views"]
    Excel["Excel / Power Query dashboard"]
    Audit["Import audit and row lineage"]

    Files --> Archive
    Files --> Adapter
    Adapter --> Validate
    Validate --> Hash
    Hash --> Import
    Import --> DB
    Import --> Audit
    DB --> Views
    Views --> Excel
```

## Design principles

- Preserve original source files unchanged for evidence and recovery.
- Use a supplier adapter and mapping configuration rather than one hard-coded parser.
- Validate locally before every database write.
- Show a preview and require explicit approval before import.
- Block duplicate files using SHA-256 and duplicate rows using business keys.
- Preserve supplier, filename, sheet, and source-row lineage for every imported record.
- Separate supplier-report data from the order-management application schema.
- Keep Excel as a reporting layer over controlled PostgreSQL views.

## Data architecture

The proposed `supplier_reports` schema includes suppliers, products, orders, imported files, payment reports, delivery reports, and import audit records.

Business keys and mappings cover order number, supplier, SKU, original product name, normalized product, quantity, commercial amounts, order date, delivery date, settlement date, cancellation, return, partial delivery, and pickup scenarios.

## Security model

- Database connectivity requires SSL.
- A dedicated `supplier_importer` role receives access only to the supplier schema.
- The importer uses a controlled database function instead of direct table-administration privileges.
- Secrets remain in a local `.env` file and never enter Git, Excel, logs, or email.
- Source reports, generated exports, and database backups remain outside the repository.
- Positive and negative permission tests verify least-privilege behavior.
- Emergency access can be revoked by locking the role or rotating its password.

## Audit and reconciliation

Each import run is designed to record the operator, workstation, source file, file hash, time, accepted rows, rejected rows, duplicates, and final status. Row-level errors include the original row number, field, value, and reason.

Reporting views support:

- Monthly supplier and product summaries.
- Expected amount versus payment received.
- Orders without payments and payments without orders.
- Delivery records without orders and orders without delivery records.
- Amount, quantity, cancellation, return, and partial-delivery exceptions.

## Delivery plan

1. Collect representative files and edge cases from the first supplier.
2. Approve the data dictionary, business keys, product mappings, and calculation rules.
3. Implement the isolated PostgreSQL schema and restricted database role.
4. Build the adapter, preview, validation, hash, and audit pipeline.
5. Validate lineage and reconciliation using controlled fixtures.
6. Publish reporting views and connect the Excel dashboard.
7. Add suppliers through configuration and adapters after the first flow is stable.

## What this work demonstrates

This design demonstrates system analysis before implementation: data contracts, source lineage, duplicate prevention, least-privilege database access, recoverability, reconciliation logic, acceptance criteria, and a staged delivery plan.

