# Vriddhi Marg: project overview

Last updated: 27 December 2026. Status: pre-validation concept, no code written.

## The idea

Vriddhi Marg ("growth path") is a planned receivables product for Indian manufacturing MSMEs. It shows an owner who owes them money, how late each payment is and who to follow up with next.

It is a focused collections tool, not another accounting package. Owners keep their existing accounting software, and Vriddhi Marg works from its data.

The working theory is that slow buyer payments create a cash-flow gap that holds back a manufacturer's growth. This has not yet been tested with owners.

## Decisions made

- **Product:** receivables is the direction. A second idea, growth guidance for owners planning an expansion, is parked.
- **First customers:** manufacturing MSMEs only, starting with steel and metal fabrication around Hyderabad.
- **Platform:** one responsive web app, with no native mobile app.
- **Tally import:** it is part of the MVP, because staff who have to enter invoices twice will stop using the product.
- **Multi-tenancy:** the system supports many companies from day one, with each company's data kept separate.
- **Payment model:** a monthly subscription.
- **Name:** Vriddhi Marg stays for now.

## What the MVP covers

- Customer management
- Invoice import from Tally's outstanding report, exported to Excel
- Payment recording, including partial payments
- Due dates and ageing
- Reminders
- Promise-to-pay tracking
- Dashboard

Later work covers live Tally sync, disputes, payment analytics, TReDS readiness and accounting integrations.

## Main product choices

- **Import:** an Excel export is enough to start. PDF import with OCR is not in the MVP.
- **Ageing:** it uses the contractual due date and separates overdue days from invoice age.
- **Reminders:** email plus pre-filled WhatsApp links that the user sends. The WhatsApp Business API is deferred because it needs business verification, template approval and per-message fees.
- **Risk scores:** if added, they are never presented as credit ratings, and observed history is kept separate from predictions.
- **MSME evidence:** the project's current understanding is that Sections 15 to 17 of the MSME Act protect micro and small suppliers only, not medium ones, and depend on Udyam registration and agreed terms. This needs checking against the Act before it is built in. The app may organise evidence but must not state legal conclusions.

## Main risk

The space is crowded, with Tally, Zoho Books and Vyapar already serving these businesses. The product has to do collections clearly better than they do, without adding data entry. Their current features still need checking.

## Limits on what the product claims

- It is never presented as an official government partner. "Udyam" stays out of the name for the same reason.
- It never promises loan approval, subsidies, licences or contracts.
- User data handling follows the DPDP Act. Document upload stays out of the MVP until consent, retention and breach handling are defined.
- Any regulatory content shows its source and the date it was last verified. AI may explain it, but never decides whether a rule applies or declares an owner compliant.

## Planned technology

An ASP.NET Core API, PostgreSQL and one responsive Angular web app. There are no plans for microservices.

## Validation before building

1. Interview steel and metal fabrication owners about how they track overdue invoices, who follows up, how much is stuck and what tool they use now.
2. Run a small paid trial by hand. Take a few owners' outstanding report exports and send each one a weekly ageing report and call list.

Building starts only after owners pay for the trial. Interviews alone show interest, not demand.

## Parked: growth guidance

This idea was an app that tells an owner how to expand, with a readiness map, a sequenced plan, source-backed approvals and finance preparation, sold as a one-time fee per project. It is parked because receivables has natural recurring use and a simpler MVP, while growth guidance needs heavy upkeep of regulatory content. It could return later as an add-on under the same brand.

## Open questions

- Which steel product category comes first: structural fabrication, pipes and tubes, wire products, fasteners or furniture?
- Which association or lender provides the first introductions?
- How do Tally, Zoho Books, Vyapar, myBillBook and dedicated collections tools compare?

## Not yet verified

Do not rely on these until they are sourced:

- Competitor features, especially Tally's current outstanding and reminder features
- How the MSME Act provisions apply to this product's users
- The product's own price points
- Trademark and domain availability for the name and its spelling variants
