# vriddhi-marg-api

Planned ASP.NET Core API for Vriddhi Marg, a receivables tracker for Indian manufacturing MSMEs: invoices, overdue ageing, payments, reminders and promise-to-pay.

Vriddhi Marg means "growth path". The first users are small steel products and metal fabrication manufacturers in Hyderabad and Telangana.

**Status: pre-validation concept. This repository has no API code yet.** Everything below describes what is planned.

## Scope

This repository is described around the receivables product (Direction B in the project overview). A second direction, growth guidance for owners planning an expansion (Direction A), is also under consideration. Which one is built first is still open and depends on owner interviews, so this scope may change.

See [docs/PROJECT.md](docs/PROJECT.md) for the full project idea.

## Planned MVP modules

- Customer management
- Invoice import, from Tally and Excel first
- Payment recording, including partial payments
- Due dates and ageing
- Reminders by email, plus pre-filled WhatsApp links the user sends
- Promise-to-pay tracking
- Dashboard

Planned for later: disputes, payment analytics, TReDS readiness and accounting integrations.

## Planned stack

| Part | Choice |
|---|---|
| API | ASP.NET Core (this repository) |
| Web app | Angular, responsive |
| Database | PostgreSQL |

Object storage, an LLM API with retrieval over approved sources, and an Indian payment gateway are also in the earlier plan. Microservices and a native mobile app are not planned.

## Rules the code must follow

- Calculate ageing from the contractual due date, and keep overdue days separate from invoice age.
- Do not present risk scores as credit ratings. Keep observed payment history separate from predictions.
- Organise evidence for the user, but never state a legal conclusion.
- Follow the DPDP Act for user data. Document upload stays out of the MVP until consent, retention and breach handling are defined.

## Getting started

There is nothing to build or run yet. Setup steps will be added with the first API code.
