# PaySplit

PaySplit automatically routes a salaried user's incoming salary into purpose-based
Wallets and external Beneficiaries using rules the user configures. When a salary
payment is confirmed and available, active split rules execute in priority order;
whatever is left unallocated stays in the user's dedicated salary collection account.

Launch market: **Nigeria**, with BVN/NIN identity verification and liveness required
before any restricted financial action is permitted.

## Repository status

This repository currently holds the product specification and the repository
scaffolding for the build. There is no implementation yet.

| Area | State |
| --- | --- |
| Product requirements (PRD v1.2) | Committed — see [`docs/PRD.md`](docs/PRD.md) |
| Assessment scope (Talent Nation) | Committed — see [`docs/ASSESSMENT-SCOPE.md`](docs/ASSESSMENT-SCOPE.md) |
| Architecture / API contract | Not started |
| Application code | Not started |

## Documentation

- [`docs/PRD.md`](docs/PRD.md) — functional requirements (FR-01 → FR-33), business
  rules, non-functional requirements, risks and definition of done.
- [`docs/ASSESSMENT-SCOPE.md`](docs/ASSESSMENT-SCOPE.md) — the assessment framing:
  hard parts being graded, cross-cutting requirements, free sandbox providers and the
  provider-agnostic architecture constraints.

## Product principles worth reading first

These are the constraints that shape most engineering decisions:

1. **Money is integer minor units.** Amounts are stored as kobo/cents with an explicit
   currency. No floating-point money, ever.
2. **Balances are derived, not mutated.** Every movement is a balanced double-entry
   ledger transaction; Wallet and salary-account balances are read from the ledger.
3. **Execution is idempotent.** A salary payment has one unique reference and a pay
   cycle can only be split once. Transfers carry idempotency keys and are reconciled
   against provider records before any retry.
4. **Eligibility is enforced server-side.** Email verification grants dashboard access;
   KYC approval grants financial execution. Saved configuration never executes unless
   the backend confirms eligibility.
5. **Providers sit behind ports.** KYC, payments and account provisioning are adapters
   behind small interfaces; the split engine, ledger and scheduler import no vendor SDK.

## Branch strategy

```
main        ← production, always deployable, updated by release merges
 └ develop  ← integration branch
    ├ feature/auth-and-onboarding      FR-01 … FR-06
    ├ feature/kyc-verification         FR-04, FR-05
    ├ feature/salary-account           FR-07, FR-08
    ├ feature/wallets                  FR-09 … FR-11
    ├ feature/beneficiaries            FR-12, FR-13
    ├ feature/split-rules              FR-14 … FR-17
    ├ feature/split-execution          FR-18 … FR-20
    ├ feature/dashboard-and-transactions  FR-21 … FR-23
    ├ feature/settings-and-notifications  FR-24, FR-25
    ├ feature/ledger-and-security      FR-26 … FR-28
    └ feature/admin                    FR-29 … FR-33
```

Conventions:

- Commit messages follow Conventional Commits (`feat:`, `fix:`, `docs:`, `chore:`,
  `test:`, `refactor:`), scoped by area where useful, e.g.
  `feat(split-engine): skip fixed rules that cannot be fully funded`.
- Work happens on `feature/*` branches and merges into `develop` via pull request.
- `develop` merges into `main` only when a release is cut.

## Getting started

Nothing to run yet. Once the application scaffold lands, this section will document
the setup steps, environment variables (copied from `.env.example`) and the commands
for running the web app, API and tests.

## Secrets

Never commit provider keys. The assessment requires real sandbox integrations for
KYC, payments and bank linking, so each environment supplies its own credentials
through `.env` files that are ignored by git.
