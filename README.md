# Rootlet Square IT — Cloudflare Management Software

A responsive React dashboard prototype plus a Cloudflare Workers + D1 starter schema for project, team, client, payroll and accounts management.

## Included
- Responsive dashboard UI with sample project, cash-flow, transaction, deadline and team data
- Navigation shells for Projects, Tasks, Team, Clients, Payments, Accounts, Reports and Settings
- D1 relational schema for users, clients, projects, tasks, payroll, transactions and payment attempts
- Workers API health and summary endpoints
- Wrangler configuration example for D1 and R2

## Run the dashboard locally
1. Install Node.js 20 or later.
2. Run `npm install`.
3. Run `npm run dev`.
4. Open the local URL printed by Vite.

## Cloudflare setup
1. Create a Cloudflare account and install Wrangler: `npm install -g wrangler`.
2. Authenticate: `wrangler login`.
3. Create D1: `wrangler d1 create company-management`.
4. Copy the returned database ID into `worker/wrangler.toml.example` and save it as `worker/wrangler.toml`.
5. Apply schema: `wrangler d1 execute company-management --file=worker/schema.sql`.
6. Create R2 bucket: `wrangler r2 bucket create company-management-files`.
7. Deploy the Worker from the `worker` directory after setting its entrypoint and binding configuration.

## Important production work still required
This is a starter prototype, not a production-ready live payment or payroll system. Before real users or money are involved:
- Implement secure authentication, password hashing, session rotation, CSRF protections and role-based authorization on every API route.
- Restrict CORS to the deployed frontend origin; add rate limiting, audit logs, backups and monitoring.
- Add validated CRUD APIs, server-side input validation, pagination and file upload authorization.
- Configure bKash and Nagad merchant credentials and approved checkout/callback APIs. Never store gateway secrets in frontend code. Bank transfers require a bank-supported integration or manual reconciliation.
- Verify payment callbacks server-side before marking an invoice paid. Do not treat a browser redirect as proof of payment.
- Add payroll approval workflow, maker-checker controls and immutable financial audit trails.
- Add tests, privacy policy, terms, data retention and disaster recovery procedures.

## Money representation
Store BDT amounts as integer paisa (`amount_paisa`) to avoid floating-point rounding errors. Display as taka in the UI.
