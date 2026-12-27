# Vriddhi Marg: project overview

Based on the project context last updated on 28 November 2026. Status: pre-validation concept, no code written.

## The idea

Vriddhi Marg ("growth path") is a planned software product for Indian manufacturing MSMEs. It starts with small steel products and metal fabrication manufacturers in Hyderabad and Telangana.

The working theory is that growth stalls through a chain of linked problems:

1. An owner gets a new order or decides to expand.
2. That exposes a capacity gap.
3. Filling it exposes a funding gap.
4. Funding or new buyers expose a readiness gap, such as missing certification or documents.
5. Slow buyer payments add a cash-flow gap.
6. The expansion stalls.

The product should help an owner see where they are blocked and what to do next. This theory has not yet been tested with owners.

## Two possible directions

The choice between these is open and depends on owner interviews.

| | Direction A: Growth guidance | Direction B: Receivables Intelligence |
|---|---|---|
| Core job | Tells an owner how to expand | Tracks what customers owe and helps collect it |
| Main features | Readiness map, sequenced plan, source-backed approvals, finance preparation, Q&A, network | Invoices, overdue payments, reminders, promise-to-pay, customer payment history, MSME evidence pack |
| Payment model | One-time fee per growth project | Monthly subscription |
| Strength | Less direct competition, high value per project | Natural recurring use, simpler MVP |
| Weakness | No recurring revenue, heavy upkeep of regulatory content | Crowded space, double data entry unless Tally import exists |

The suggested combination is Direction B as the recurring product and Direction A as a one-time upsell, under one brand. Only one would be built first. Both use payment-cycle data.

This repository is currently described around Direction B. That is not a final decision between the two.

## Direction A: growth guidance

The app first asks what kind of expansion the owner wants: more capacity at the same site, a second plant, depots or stockyards, a dealer network, a new product line, or a new buyer segment. The answer decides which of these areas apply:

- Market and demand
- Footprint and logistics. Freight is a large share of delivered cost for steel, so each plant has a limited radius.
- Raw material and operations
- Finance and payment cycle, which carries the most weight for steel
- Legal and regulatory
- Land and infrastructure
- People and safety
- Quality and certification, such as BIS and ISO 9001
- Sales and network, including dealers, GeM, EPC contractors and associations
- Systems
- Risk
- Export, only if relevant

The free tier would cover the business profile and readiness map. The paid tier would add the sequenced plan, a source-backed approvals checklist, finance preparation and project Q&A for a limited period. Owners would see a sample section before paying.

The network covers lenders, machinery and raw material suppliers, dealers, buyers and industry associations. It does not include advocate, CA or legal consultation.

## Direction B: receivables

The MVP covers customer management, invoice import, payments including partial payments, due dates and ageing, reminders, promise-to-pay tracking and a dashboard. Disputes, payment analytics, TReDS readiness and accounting integrations come later.

Main product choices:

- **Import:** Tally and Excel come first, not PDF with OCR.
- **Ageing:** it uses the contractual due date and separates overdue days from invoice age.
- **Reminders:** email plus pre-filled WhatsApp links that the user sends. The WhatsApp Business API is deferred because it needs business verification, template approval and per-message fees.
- **Risk scores:** they are never presented as credit ratings, and observed history is kept separate from predictions.
- **MSME evidence:** the project's current understanding is that Sections 15 to 17 of the MSME Act protect micro and small suppliers only, not medium ones, and depend on Udyam registration and agreed terms. This needs checking against the Act before it is built in. The app may organise evidence but must not state legal conclusions.

## Rules for regulatory content

These apply in either direction.

- Each requirement is a structured, versioned record with its jurisdiction, trigger conditions, authority, legal basis, effective date, last verified date, source URL and confidence. The full field list belongs in the data model.
- Each requirement is also classified as mandatory, conditional or recommended.
- Users see one of four states: likely applicable, conditionally applicable, not indicated from the details supplied (which does not guarantee exemption), or needs expert review.
- Deterministic rules decide applicability, thresholds, dependencies and validity. AI only explains and asks follow-up questions.
- AI never invents a licence, claims a scheme is available or declares an owner compliant.
- A change creates a new version. Expired or unverified guidance is flagged or withheld.
- Sources are used in this order: Acts and gazette notifications, official department sites, official portals and FAQs, then professional commentary marked as such.
- The app links to the National Single Window System and the Telangana single-window system instead of copying them.

## Limits on what the product claims

- It is never presented as an official government partner. "Udyam" stays out of the name for the same reason.
- It never promises loan approval, subsidies, licences or contracts.
- User details go to advertisers only with explicit consent. Any advertising comes later and is limited to qualified leads and labelled sponsored listings.
- User data handling follows the DPDP Act. Document upload stays out of the MVP until consent, retention and breach handling are defined.

## Planned technology

An Angular responsive web app, an ASP.NET Core API, PostgreSQL, object storage, an LLM API with retrieval over approved sources, and an Indian payment gateway. There are no plans for microservices or a native app. An admin should be able to edit rules and source records without a deployment.

An earlier Direction B draft proposed React, Java Spring Boot and AWS. .NET is preferred because it is the founder's strength.

## Validation before building

The first phase involves no code: interviews with steel and metal fabrication owners, then a small manual trial of each direction. For Direction A, that is a hand-made growth plan reviewed by a qualified person. For Direction B, it is a weekly ageing report and call list made from an owner's outstanding report. Owners paying for a trial is the signal to build.

## Open questions

- Which direction comes first?
- Which steel product category: structural fabrication, pipes and tubes, wire products, fasteners or furniture?
- Does the founder build alone, and do customer visits fit alongside other commitments?
- Which association or lender provides the first introductions?
- Who reviews regulatory content, and who carries liability for errors?
- How do Tally, Zoho Books, Vyapar, myBillBook, collections tools, Telangana's single-window system and private compliance companies compare?

## Not yet verified

Do not rely on these until they are sourced:

- Competitor features, especially Tally's current outstanding and reminder features
- BIS mandatory-standard coverage for specific steel products
- Pollution category for specific processes
- Current advertising rules of professional bodies
- Commission levels, lead prices, consultant fees and the product's own price points
- Trademark and domain availability for the name and its spelling variants
