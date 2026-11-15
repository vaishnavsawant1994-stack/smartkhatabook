# Smart Khatabook — Digital Ledger — Project Handbook

> Owner: `vaishnavsawant1994-stack` · Repository: `smartkhatabook` · Reviewed: 15 November 2026  
> Documentation maturity: repo/source/manifest inspection; **not** an independent live release certification.

## Project overview and audience
Small-business khata/credit ledger interface for tracking customers, sales, purchases, collections, payments and operational reports.

**Intended users:** Shopkeepers and small businesses managing receivables.

## Main features / user journeys
1. Registration/login and dashboard UI.
2. Customer accounts and add-customer flows.
3. Credit, collection, payment and transaction screens.
4. Purchase and reporting interfaces.

These items are code areas and project goals; individual end-to-end flows must be qualified separately.

## Architecture, stack and repository layout
React/Vite JavaScript frontend with Axios, router and reusable components. Source under `src/`, plus a nested `khatabook2/` folder whose relation to root requires review.

## What is actually qualified or still outstanding
Frontend routes/workflows exist; trusted server-side authentication, durable financial/customer records and reconciliation are not demonstrated as deployed.

Source code and historical QA reports are distinct from passing current CI, real integrations, live deployment and production acceptance.

## Installation and developer operations
`npm install`, `npm run dev`, `npm run build`, `npm run lint`. Use fictional accounts, amounts and transaction history until a verified backend exists.

Before running migrations, scripts or providers, verify environment, branches, private credentials, target database and rollback. Do not use actual user/customer records in unqualified development.

## Security and quality requirements
- Never treat local browser totals as authoritative accounting records.
- Require immutable transaction IDs, idempotency, edit/reversal history.
- Protect phone/contact and customer balance data.
Release acceptance also requires role/session auditing, dependency/security review, accessible interaction, observability, backups, restore and a controlled rollback where applicable.

## Prioritized roadmap
1. Specify ledger/event data and correct rounding/currency behavior.
2. Implement durable authenticated backend.
3. Add balance reconciliation and audit tests.
4. Connect statements/exports only after validation.

## Source-of-truth documents
- [`README.md`](../README.md)
- [`package.json`](../package.json)
- [`src/`](../src/)
- [`khatabook2/`](../khatabook2/)

**Maintenance:** Revisit this guide when functional implementation, project boundaries or deployment gates change. For precise status, read qualified exact-commit test and release artifacts.
