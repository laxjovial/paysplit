# PaySplit — Assessment Project Scope

Source: Talent Nation (build.talentnation.ai), version 0.1 (draft). This file records
the delivery framing around the product, complementing [`PRD.md`](PRD.md).

## What PaySplit is

PaySplit routes an incoming salary into multiple destinations — savings wallets,
obligations, and transfers to other people — based on user-defined rules, executed
automatically each pay cycle, with a precise record of every movement. Web app plus
mobile app, sharing one backend API.

Example: on 600,000 monthly, rules of 10% tithe, 100,000 to mother, 50,000 to brother and
200,000 to savings split every pay cycle automatically.

## Verification gates money movement

Every user completes KYC. Rules can be configured while unverified, but disbursement is
blocked until KYC completes. Tiered limits for verified vs unverified users are expected.

Two regional paths, behind **one internal verification model and status**, with a region
router selecting the provider adapter. The split engine, ledger and scheduler must stay
provider-agnostic.

| Region | KYC path |
| --- | --- |
| Nigeria | NIN and/or BVN verification plus liveness, via a Nigerian provider sandbox (Dojah, Smile ID, Prembly) |
| International | Global identity + liveness provider (Stripe Identity, Persona, Didit, Sumsub, Veriff) |

## Functional surface

Authentication (sign up/in, sessions, password reset, MFA bonus) · KYC gating
disbursement · income source (bank link or simulated salary pay-in) · wallets and
beneficiaries · split rules (fixed and percentage, priority, validation, remainder and
rounding) · automatic and Run Now execution with sandbox transfers · double-entry ledger
and per-transaction status with statements and reconciliation · dashboard · paginated
filterable history · notifications and transactional email · settings and management.

## The hard parts being graded

| Area | What correct looks like |
| --- | --- |
| Allocation engine | Fixed and percentage rules compose; deterministic order; defined remainder and rounding; rejects over-allocation; graceful insufficient funds |
| Money representation | Integer minor units (kobo/cents); no floating-point money; explicit currency |
| Double-entry ledger | Debits equal credits; balances derived from the ledger, not mutated; immutable, auditable entries |
| Scheduling | Reliable pay-cycle scheduler plus manual trigger; missed-run handling; no duplicate runs per cycle |
| Idempotency and retries | Idempotent transfers; webhooks reconcile async status; no double-disbursement under retry or concurrency |
| Reconciliation | State reconciled against the provider record of truth; mismatches detected and surfaced |
| Security | AuthN/AuthZ enforced; PII protected; secrets never in client or repo; validation; least privilege; sensitive actions audited |

## Cross-cutting requirements

Notifications (in-app plus email on verification result, split executed/pending, transfer
failed or retrying, insufficient funds, upcoming split, new-login alerts) · transactional
email (welcome/verify, verification result, receipt per disbursement, failed-transfer
alerts, monthly summary) · downloadable receipts and CSV/PDF statements · audit log of
sensitive actions · observability (structured logs, error tracking, health checks) · every
UI state on every screen · WCAG 2.2 AA on web and mobile · correct currency formatting and
timezone-aware scheduling · rate limiting on auth and sensitive endpoints · data export and
PII hygiene · meaningful tests, README/setup and OpenAPI documentation.

## Platforms and roles

| Role | Surface |
| --- | --- |
| Frontend Engineer | Web UI consuming the provided API |
| Backend Engineer | API and core engine (auth, KYC, split engine, ledger, scheduler, transfers, webhooks) |
| Mobile Engineer | Mobile app consuming the provided API |
| Full Stack Engineer | Web frontend plus backend, integrated end to end |
| UI/UX Designer | Flows, wireframes, hi-fi designs, prototype, design system |

Timeboxes: Frontend 2 days · Backend 3 days · Mobile 3 days (assumed) · Full Stack 5–7
days · UI/UX 5 days · PM, PjM and QA 3 days each.

## Constraints and rules

- Free tools only; no paid subscriptions required to build or run the project.
- Candidates create their own free sandbox accounts for every third party.
- Integrations must be real sandbox integrations (auth, KYC, payments, bank linking), not
  mocked, and the core engine must be fully built.
- No real money moves; all transfers run in provider test mode.
- A tool-choice writeup justifying tools, sandboxes, platforms, languages and frameworks
  is required.

## Evaluated on

Correctness (including money logic and edge cases) · craft and clean code/design ·
security and robustness · integration quality (real sandboxes, reconciliation, error
handling) · judgement and communication (trade-offs, documentation, writeup).

## Submission requirements

Code repository with a README (setup, architecture overview, run instructions) · working
deployment if feasible · short demo video (3–5 minutes) · tool-choice writeup.

## Free sandbox options

| Capability | Nigeria | International |
| --- | --- | --- |
| KYC — identity + liveness | Dojah, Smile ID, Prembly | Stripe Identity, Persona, Didit, Onfido, Sumsub, Veriff |
| Pay-in and transfers | Paystack, Flutterwave, Mono / Okra (bank linking) | Stripe, PayPal, Wise Platform, Square, Adyen, Checkout.com |
| Hosting / database | Supabase, Neon, Render, Railway, Vercel, Netlify | Same |

## Provider-agnostic architecture constraints

- **Verification port:** `VerificationProvider` with `startKyc()`, `getStatus()`,
  `handleWebhook()`, behind it a Nigeria adapter and an international adapter.
- **Payments port:** `PaymentProvider` with `payIn()`, `transfer()`, `handleWebhook()`,
  behind it an adapter for the chosen rail.
- **Region router:** selects the adapter from the user's country or account type.
- **Normalized model:** every provider response maps to one internal verification or
  transfer record and one status set — `pending / in_review / approved / rejected` and
  `pending / success / failed / retrying`.
- **Vendor-independent core:** the split engine, double-entry ledger and scheduler never
  import a specific provider SDK.

## Open questions from the source document

- Confirm the Mobile Engineer timebox (assumed 3 days).
- Confirm required notification channels (in-app plus email mandatory; push/SMS optional).
- Decide whether to include an AI Engineering variant (currently out of scope).
- Confirm whether Talent Nation hosts the reference API/OpenAPI sandbox or provides the
  spec only.
