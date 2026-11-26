# Architecture overview

**PressFlow V2 · Designed & developed by MBS**

## Private application

```mermaid
flowchart TD
  UI["Responsive browser UI"] --> Rules["Shared financial and document validation"]
  Rules --> Mode{"Explicit storage mode"}
  Mode -->|Cloud, internet required| API["Same-origin Netlify Function"]
  API --> Auth["Owner / Tester server sessions and authorization"]
  Auth --> DB["Neon PostgreSQL: restricted application role"]
  DB --> History["Revision checks, request receipts and document history"]
  Mode -->|Separate local mode| Vault["Encrypted browser-local vault"]
  UI --> Print["A4 quotation / challan / invoice output"]
```

## Business invariants

- A pending dispatch reserves quantities but is not an invoiced completed delivery.
- Invoices allocate exact quantities from completed source challans.
- Issued document snapshots are not silently rewritten by later payments or edits.
- Delivery, invoicing and payment progress are independent.
- Corrections retain history rather than silently replacing receipts.

## Failure handling

Cloud saves are acknowledged by the backend. Revision checks prevent a stale device
from overwriting a newer book. Request receipts help reconcile a response lost after
a commit; they do not justify blindly reissuing the same business operation.
Authentication and business writes are checked on the server. The browser does not
receive database credentials.

Local mode is a separate encrypted browser vault, not an offline cloud queue.
Cloud mode requires connectivity and does not silently switch storage modes.
The save/load status is not an automatic real-time synchronization subscription.

## Public showcase deployment

[Cloudflare Pages](https://pressflow-showcase.pages.dev/) serves three static routes:
the product landing page at `/`, the interactive demo at `/demo/`, and the
in-browser launch film at `/showcase/`. The player and its media are served from
the same origin. The public site uses no backend functions or database.

The demo reuses the business rules and A4 document rendering with fictional
records. It requires no sign-in and keeps edits in the current tab's memory;
reset and reload restore the sample book. The static bundle excludes the
private authentication and storage adapters, and its Content Security Policy
blocks browser API connections. It has no access to the private business API
or production database.

Screenshots and video were captured with fictional records. This repository
contains presentation assets only, with no deployable backend, credentials or
private deployment configuration. Production acceptance remains separate.
