# vriddhi-marg-api

Planned ASP.NET Core API for Vriddhi Marg, a receivables tracker for Indian manufacturing MSMEs: invoices, overdue ageing, payments, reminders and promise-to-pay.

Vriddhi Marg means "growth path". It is a focused collections tool, not another accounting package. The first customers are steel and metal fabrication manufacturers around Hyderabad.

**Status: pre-validation concept. This repository has no API code yet.** Everything below describes what is planned.

See [docs/PROJECT.md](docs/PROJECT.md) for the full project idea.

## Planned MVP modules

- Customer management
- Invoice import from Tally's outstanding report, exported to Excel
- Payment recording, including partial payments
- Due dates and ageing
- Reminders by email, plus pre-filled WhatsApp links the user sends
- Promise-to-pay tracking
- Dashboard

Planned for later: live Tally sync, disputes, payment analytics, TReDS readiness and accounting integrations.

## Planned stack

| Part | Choice |
|---|---|
| API | ASP.NET Core (this repository) |
| Web app | One responsive Angular app |
| Database | PostgreSQL |

Microservices and a native mobile app are not planned.

## Rules the code must follow

- Support multiple tenants from day one, and keep each company's data separate.
- Calculate ageing from the contractual due date, and keep overdue days separate from invoice age.
- Do not present risk scores as credit ratings. Keep observed payment history separate from predictions.
- Organise evidence for the user, but never state a legal conclusion.
- Follow the DPDP Act for user data. Document upload stays out of the MVP until consent, retention and breach handling are defined.

## Getting started

There is nothing to build or run yet. Setup steps will be added with the first API code.
