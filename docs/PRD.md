# PaySplit — Product Requirements Document

- **Version:** 1.2
- **Product:** PaySplit
- **Launch market:** Nigeria (with configurable international markets)

## 1. Executive Summary

PaySplit helps salaried users automatically distribute confirmed salary payments into
purpose-based Wallets and external Beneficiaries using rules they configure. Each
eligible user receives a dedicated salary collection account. When salary is confirmed
and available, PaySplit executes the user's active split rules in priority order, then
leaves any unallocated remainder in the salary account.

Users can track Wallet balances and optional savings targets, manage Beneficiaries and
split rules, and review transaction history and receipts. PaySplit launches in Nigeria,
with required identity verification and financial controls enforced before restricted
transactions are permitted.

## 2. Problem Statement

People receive salary into a single account and then manually distribute it across
savings, bills, rent, family support and other commitments. The repeated effort makes
saving inconsistent, causes missed obligations, and leaves users with limited
visibility into how much of their salary is allocated or available. Users also lack a
reliable way to understand whether instructions were executed, what happened when funds
were insufficient, and whether a transfer is pending, failed or complete.

PaySplit lets users configure allocation rules in advance and provides clear records of
the resulting financial movements.

## 3. Product Opportunity

PaySplit combines salary allocation, destination management and payment automation in
one product:

- Each eligible user receives a dedicated virtual collection account for salary.
- On a confirmed, available salary payment, PaySplit evaluates active split rules and
  distributes funds by configured priority.
- Users create internal Wallets for goals and save external Beneficiaries for payments.
- A Wallet may optionally have a target amount for progress tracking.
- Each Wallet or Beneficiary has at most one split rule; allocate to more destinations
  by creating more rules.
- Users review salary received, allocations, Wallet balances, Beneficiary transfers and
  the amount remaining in the salary account.
- Every salary split outcome must be understandable and traceable.

## 4. Goals and Success Metrics

### 4.1 Product Goals

1. Make registration and required identity verification straightforward.
2. Give each eligible user a dedicated virtual salary collection account.
3. Organise salary allocations into purpose-based Wallets with optional targets.
4. Let users save and manage external Beneficiaries.
5. Support understandable fixed-amount and percentage split rules.
6. Execute eligible splits automatically and support a manual Run Now action without
   allocating the same funds twice.
7. Allow reconfiguration of a destination's existing rule from its detail view.
8. Allow supported movement of funds from a Wallet back to the salary account.
9. Give a clear overview of salary received, allocations, remaining salary and Wallet
   balances.
10. Maintain a reliable, searchable history of financial transactions.
11. Provide downloadable transaction receipts and account statements.
12. Prevent unauthorised transfers, duplicate execution, inaccurate balances and
    misleading transaction statuses.
13. Give authorised administrators visibility into users, salary transactions,
    destinations, split rules and execution outcomes, and let them initiate test salary
    pay-ins.

### 4.2 Success Metrics

Numerical targets to be agreed after baselines are established.

| Metric | What it measures |
| --- | --- |
| Signup completion rate | Users who successfully create an account |
| Email verification rate | Registered users who verify email |
| KYC completion rate | Users who complete required verification |
| Virtual account provisioning rate | Eligible users assigned a salary account |
| Wallet creation rate | Users who create at least one Wallet |
| Beneficiary setup rate | Users who add a Beneficiary |
| Split-rule activation rate | Users with at least one active rule |
| Successful split execution rate | Eligible executions completed successfully |
| Duplicate execution rate | Duplicate split executions or transfers (target: zero) |
| Transaction reconciliation rate | Transactions reconciled to authoritative records |
| Transfer failure rate | Attempted external transfers that fail |
| Receipt and statement availability | Eligible transactions with receipts/statements |
| Active user retention | Users still active over a defined period |
| Support contact rate | Support contacts about onboarding, salary, rules, transfers |

## 5. Target Users and Core Use Cases

| Persona | Need |
| --- | --- |
| Salaried employees | Monthly salary allocated to savings, bills, rent and family support |
| Users with multiple goals | Separate Wallets per goal, optional targets and progress |
| Family supporters | Save recipients once, automate supported transfers |
| Users managing commitments | Pre-configure allocations, track next salary date, review each cycle |

## 6. Scope and Product Boundaries

### 6.1 Included in v1

- Account registration and email verification.
- Dashboard access after email verification.
- Country and phone-number setup.
- Nigeria identity verification using BVN or NIN.
- International identity-verification fields for supported jurisdictions.
- Liveness verification where required.
- Restricted access to financial actions until verification is approved.
- Dedicated virtual salary collection account per eligible user.
- Salary account details and balance display.
- Expected monthly salary date setup and management.
- Wallet creation, categories, optional target amount, detail and balance views.
- Beneficiary creation, categories, details and management.
- Split-rule creation using fixed amounts or percentages.
- One split rule per Wallet or Beneficiary.
- Split-rule priority, activation, editing, pausing and deletion.
- Reconfiguration of a destination's existing rule from its detail view.
- Monthly automatic salary split.
- Manual Run Now action.
- Insufficient-funds and remainder handling.
- Supported movement of money from a Wallet back to the salary account.
- Dashboard and financial summaries.
- Transaction history and transaction detail views.
- Downloadable transaction receipts.
- Downloadable CSV and PDF statements.
- Settings, account management and notification preferences.
- Admin authentication, password reset and profile settings.
- Admin visibility into users, verification, salary transactions, Wallets,
  Beneficiaries, split rules and execution outcomes.
- Admin-initiated salary pay-ins to verified users' salary accounts for testing.
- Financial controls, reconciliation, error handling and auditability.
- Transactional email notifications.

### 6.2 Excluded from v1

- Linking existing personal bank accounts as an alternative funding method.
- Receiving and splitting other incoming payment types as a separate use case.
- Manual funding of Wallets from external bank accounts.
- Direct external withdrawals from Wallets unless separately approved.
- Sender-specific and minimum-incoming-amount split conditions.
- Weekly, fortnightly or arbitrary split schedules.
- Automatic movement of the remaining salary into a Wallet or Beneficiary.
- Investment, lending and credit products.
- Unsupported payment rails or unapproved cross-border transfers.
- Any financial capability not supported by the approved operating model and provider
  arrangements.

## 7. End-to-End User Journey

1. **Create an account** — first name, last name, email, password, confirm password.
2. **Verify email** — link or code; must succeed before proceeding.
3. **Access dashboard or continue onboarding** — dashboard prompts remaining steps.
4. **Set up profile** — country and phone number.
5. **Complete identity verification** — Nigeria: BVN or NIN; other countries follow the
   configured regional process.
6. **Complete liveness** — where required.
7. **Unlock financial functionality** — after mandatory verification/eligibility passes.
8. **Obtain salary account** — dedicated virtual collection account provisioned via the
   banking/payment partner.
9. **Set expected salary date** — day of month salary normally arrives.
10. **Create destinations** — Wallets (optional target) and Beneficiaries; save, or save
    and proceed straight to rule creation.
11. **Create split rules** — one fixed/percentage rule per destination with a priority.
12. **Receive salary** — employer pays into the collection account.
13. **Execute split** — automatic on confirmed, available funds, by priority.
14. **Review and manage money** — allocations, Wallet balances, target progress,
    Beneficiary transfers, salary remaining; move Wallet funds back where supported.
15. **Review records** — transaction details, receipts, statements.
16. **Manage preferences** — profile, security, notifications.

## 8. Functional Requirements, User Stories and Acceptance Criteria

### 8.1 Registration, Email Verification and Onboarding

#### FR-01 — Register an account and verify email

**Priority:** Must have

**User story:** As a new user, I want to register and verify my email so that I can
create a PaySplit account.

**Acceptance criteria**

- Registration form contains first name, last name, email address, password and confirm
  password — all required.
- Email addresses are validated; password requirements are displayed and enforced;
  password and confirm password must match; required fields are validated before
  submission; duplicate registration attempts are handled safely.
- After registration, PaySplit sends an email verification link or code.
- The user verifies with a valid, unexpired link or code; invalid or expired attempts do
  not verify.
- The user can request another verification message, subject to rate limits.
- The user cannot proceed to profile setup until email is verified.

#### FR-02 — Access the dashboard and continue onboarding

**Priority:** Must have

**User story:** As a user, I want to access my dashboard after verifying my email and
continue onboarding when ready.

**Acceptance criteria**

- After verification the user can access the dashboard or continue to profile setup.
- The dashboard indicates incomplete profile setup or identity verification.
- Onboarding resumes without repeating completed steps.
- Permitted dashboard and configuration features remain available while verification
  is incomplete.
- Restricted financial actions stay blocked until verification and eligibility are
  approved, and the interface explains why and what unlocks them.

#### FR-03 — Set up profile and country

**Priority:** Must have

**Acceptance criteria**

- Form contains Country and Phone number, both required.
- Phone numbers are validated against the selected country's format.
- Country and phone number are saved against the user's profile.

#### FR-04 — Complete regional identity verification and liveness

**Priority:** Must have

**Nigeria path**

- Country Nigeria shows two options, BVN and NIN; the user selects exactly one.
- Selecting BVN shows a required BVN field; selecting NIN shows a required NIN field.
- Both identifiers are not required for the initial step.
- The selected identifier is submitted to the approved verification provider.
- Where the provider requires a verification code, the user can enter and submit it;
  invalid or expired codes do not advance the process.
- Successful verification advances to liveness where required.

**International path**

- Fields configured for that jurisdiction are displayed (legal name, date of birth,
  residential address, identity document details, document capture, verification code
  or additional challenge), only where applicable and supported.
- Required fields are identified and validated; the user is told if manual review is
  needed.

**Liveness**

- Both paths lead to a common liveness stage where required, with clear instructions.
- Camera permissions are requested; retries are allowed where the provider permits.
- Pending review displays as pending, never approved.
- Liveness is not successful until the provider result is received.
- KYC status becomes Approved only after all mandatory checks pass.

**Completion**

- Once mandatory requirements are satisfied, full financial functionality unlocks.
- The user can resume an incomplete process without repeating completed steps.
- Status and eligibility restrictions stay correct throughout.

#### FR-05 — Display and maintain verification status

**Priority:** Must have

**Acceptance criteria**

- Supported statuses: Not started, In progress, Pending review, Action required,
  Approved, Rejected, Re-verification required where applicable.
- Displayed status reflects the authoritative provider result.
- The user receives a clear next step when action is required.
- Provider-specific statuses map consistently to internal statuses.
- Status changes update eligibility for financial actions.
- Sensitive identity information is masked and protected.

### 8.2 Financial Eligibility and Restrictions

#### FR-06 — Enforce verification and financial eligibility

**Priority:** Must have

**Allowed after email verification, before KYC approval** — log in, dashboard, profile
and settings, verification status, onboarding, product explanations, create/edit Wallet
configurations, add/edit Beneficiaries, create/edit draft split rules. These are
configuration and viewing permissions only; they do not authorise execution.

**Blocked before KYC approval** — activating or executing split rules, receiving funds
through a virtual account where verification is required, external Beneficiary
transfers, Wallet-to-salary movements, and other restricted financial actions.

**Acceptance criteria**

- Every restricted action is checked by the backend.
- Restrictions cannot be bypassed with a direct API request.
- The interface explains the restriction and the required next step.
- Saved configuration does not execute while eligibility is missing.
- Permitted actions become available once conditions are satisfied.
- KYC approval does not bypass available-balance, transaction-limit or
  payment-authorisation controls.

### 8.3 Salary Collection Account and Expected Salary Date

#### FR-07 — Provision a dedicated salary collection account

**Priority:** Must have

**Acceptance criteria**

- Each eligible user is assigned a dedicated virtual collection account through the
  approved banking/payment partner; no external bank account is opened manually.
- The account is intended to receive the user's salary.
- Provisioning is initiated after required eligibility and verification conditions are
  satisfied.
- On success, account name, account number and bank name are displayed and can be
  copied or shared with an employer or payroll department.
- The account is associated with the correct user and financial records; incoming
  payments are recorded against the correct user.
- Funds are not available for splitting until required provider and ledger confirmations
  are received.
- Duplicate payment notifications do not create duplicate transactions or executions.
- Failure or pending provisioning shows the correct status and next step.
- Salary account details remain accessible after setup.

#### FR-08 — Set and manage expected salary date

**Priority:** Must have

**Acceptance criteria**

- The user sets an expected salary day of month, 1 to 31, and can edit it later.
- The dashboard shows the next expected salary date; the Split section shows the next
  expected split date derived from it.
- If the day does not exist in a month, the last calendar day of that month is used.
- The date is an estimate: it must never be treated as salary confirmation, and it must
  never trigger an automatic split on its own.
- Automatic execution only begins after a qualifying salary payment is confirmed and
  funds are available.
- If salary has not arrived by the expected date, the interface shows salary awaited —
  never a successful or completed split.
- The user can update the date if the payroll schedule changes.

### 8.4 Wallets and Beneficiaries

#### FR-09 — Create and manage Wallets

**Priority:** Must have

**Acceptance criteria**

- Form fields: Wallet name (required), Wallet category (required), target amount
  (optional), description (optional).
- Categories: Savings, Emergency, Rent, Bills, Education, Travel, Investment, Other.
- A target amount must be a valid positive amount in the Wallet's currency.
- A new Wallet starts at zero balance and appears in the Wallet list as a
  split-rule destination.
- After entering details the user can **Save Wallet** (create and return to the Wallet
  experience) or **Save Wallet and Create Split Rule** (proceed to rule creation with
  the Wallet preselected).
- A Wallet has at most one split rule; if one exists the user is directed to
  reconfigure it.
- Supported Wallet details, including target amount, can be edited.
- A Wallet with a non-zero balance or pending transactions cannot be silently deleted.
- Wallets are linked to the correct user.

#### FR-10 — View Wallet details and activity

**Priority:** Must have

**Acceptance criteria**

- Detail view shows name and category, target and progress where set, available
  balance, total allocated, total moved back to the salary account, pending/unavailable
  amounts where applicable, the linked split rule if any, recent activity and access to
  full transaction history.
- Progress = current balance against target amount; the target is informational and
  does not lock funds, prevent transfers or change execution. It can be edited or
  removed; with no target, no progress is shown.
- Supported Wallet settings are accessible.
- Balances and activity agree with authoritative financial records.

#### FR-11 — Move money from a Wallet back to the salary account

**Priority:** Should have, subject to provider support

**Acceptance criteria**

- The user can initiate a move from an eligible Wallet to their own salary account,
  labelled clearly (e.g. Move to Salary Account).
- The user enters an amount; confirmation shows source Wallet, destination salary
  account, amount and applicable fees.
- The system validates Wallet available balance, pending transactions, user eligibility
  and provider permissions.
- Amounts above the available Wallet balance are rejected.
- The movement is recorded as an internal movement, not an external Beneficiary
  transfer.
- Wallet and salary account balances update per the authoritative transaction state.
- Pending, failed and successful movements display accurately; duplicates cannot move
  the same funds twice.
- If the provider does not support the movement, the capability must not be presented as
  available until an approved alternative exists.

#### FR-12 — Add and manage Beneficiaries

**Priority:** Must have

**Acceptance criteria**

- Form fields: Beneficiary name (required), category (required), bank name (required),
  account number (required), account name (populated via account lookup where
  supported), payment narration/reference (optional).
- Categories: Family, Personal, Rent, Utilities, Education, Bills, Other.
- Account details are validated through the approved provider where lookup is
  supported; a returned account name is displayed for confirmation before saving.
- Invalid or unsupported payment details prevent creation with an actionable message.
- After entering details the user can **Save Beneficiary** or **Save Beneficiary and
  Create Split Rule** with the Beneficiary preselected.
- A Beneficiary has at most one split rule; if one exists the user is directed to
  reconfigure it.
- Creating a Beneficiary does not initiate a transfer; the saved Beneficiary appears in
  the list and is available as a split-rule destination.
- Sensitive account details are protected and masked where appropriate; supported
  details can be edited; critical bank/account changes are revalidated.
- Removing a Beneficiary does not delete historical transactions.

#### FR-13 — View Beneficiary details

**Priority:** Must have

**Acceptance criteria**

- Detail view shows category, bank name, account number (masked by default), account
  name where available, narration/reference where provided, date added and the linked
  split rule if one exists.
- The user can edit or remove the Beneficiary where permitted.
- With no rule, the user can create one from this view; with a rule, the user can view
  and reconfigure it.
- Recent transfers are shown with access to full history; each transfer opens to its
  transaction detail and receipt.
- Beneficiaries show no internal PaySplit Wallet balance and require no separate
  verification-status section.

### 8.5 Split Rules and Execution

#### FR-14 — Create a split rule

**Priority:** Must have

**Acceptance criteria**

- Form fields: rule name (required), destination type (Wallet or Beneficiary),
  destination (required, from saved destinations), allocation method (fixed amount or
  percentage), allocation value (required), priority (required).
- Each rule has exactly one destination and one allocation method.
- A Wallet or Beneficiary can have no more than one rule; creating a second is blocked
  and the user is pointed to the existing rule.
- Starting from a Wallet or Beneficiary detail view preselects that destination.
- Required fields and invalid allocation values are validated; the complete rule is
  reviewable before activation.
- The rule is saved against the correct user.
- A rule cannot execute until required financial eligibility and payment conditions are
  satisfied.

#### FR-15 — Configure allocation and priority

**Priority:** Must have

**Acceptance criteria**

- Allocation method is either fixed amount or percentage.
- Fixed rules specify an amount; percentage rules specify a percentage of the original
  confirmed salary payment.
- Percentage calculations use the original eligible salary amount before any rule
  executes; the base does not shrink as higher-priority rules run.
- Priority 1 is highest and Priority 10 is lowest; rules execute in ascending priority.
- Equal priorities are broken by earlier creation time.
- The user can change a rule's priority, and the rule list shows current priority order.
- Priority cannot override KYC, payment authorisation, available-funds or
  transaction-limit restrictions.
- Total successful allocations can never exceed funds available for distribution.

#### FR-16 — Review and activate a split rule

**Priority:** Must have

**Acceptance criteria**

- Review shows rule name, destination, category where applicable, allocation method,
  allocation value and priority.
- The user explicitly confirms activation.
- Missing fields or invalid allocation values prevent activation.
- Incomplete KYC or payment authorisation blocks financial execution with an
  explanation.
- Saving a draft initiates no financial transaction; the user can edit or cancel before
  activation.

#### FR-17 — View and manage split rules

**Priority:** Must have

**Acceptance criteria**

- The list shows rule name, destination, allocation method and value, priority and
  status, filterable by All, Active, Paused and Draft.
- Opening a rule shows its complete configuration and execution history.
- The user can edit, pause, resume or delete a rule where permitted.
- A destination's existing rule can be reconfigured from that destination's detail view.
- Pausing prevents future executions after the pause takes effect.
- Deleting a rule preserves historical execution records and transactions.
- A rule that cannot execute (verification, funds, provider issues) is not presented as
  fully operational.

#### FR-18 — Execute automatic and manual splits

**Priority:** Must have

**Automatic execution**

- A confirmed, available salary payment triggers the automatic split for that pay
  cycle.
- Only active rules are considered, evaluated in priority order.
- The same salary payment or pay cycle cannot trigger duplicate execution.
- Available funds, eligibility, limits and payment permissions are checked before
  execution.
- Each rule execution and resulting transaction is recorded.
- Pending or failed allocations are not counted as successful.
- Provider timeouts are reconciled before any retry that risks duplication.

**Manual Run Now**

- The user can initiate a split with Run Now against eligible, unallocated, currently
  available salary funds.
- The same funds are never allocated more than once.
- A review of rules and expected allocations is shown before confirmation.
- Available funds and applicable restrictions are validated first.
- Manual executions are recorded separately from automatic ones and must not cause the
  same salary payment to be split again.
- The user receives a clear result covering successful, pending, failed and skipped
  allocations.

#### FR-19 — Handle insufficient funds and remaining salary

**Priority:** Must have

**Acceptance criteria**

- Rules are evaluated in priority order, each against funds remaining after previous
  successful allocations.
- A fixed-amount rule executes only if its full requested amount is available;
  otherwise it is skipped rather than partially fulfilled.
- A skipped rule is recorded as **Skipped — Insufficient Funds** with requested and
  available amounts, and evaluation continues with subsequent rules.
- Percentage rules compute from the original confirmed salary but must still pass the
  available-funds check when their turn arrives.
- Overall status: **Successful** when all applicable allocations succeed; **Partially
  Completed** when at least one succeeds and another is skipped or fails; **Failed**
  when no allocation succeeds and execution cannot complete; **Pending** while
  transactions await confirmation.
- Remaining salary stays in the dedicated salary collection account and is never
  automatically moved elsewhere.
- Rounding follows a consistent rule and never makes allocations exceed available funds.

#### FR-20 — View split execution history and details

**Priority:** Must have

**Acceptance criteria**

- Split History lists each execution: date, salary amount received/used, total allocated
  to Wallets, total transferred to Beneficiaries, remaining salary, overall status.
- Opening an execution shows each rule, destination, requested amount, actual amount,
  priority and status; skipped rules show the reason; pending and failed transfers show
  their latest status.
- Related transaction details and receipts are reachable.
- Historical records remain available even if a rule or destination is later edited or
  deleted.

### 8.6 Dashboard and Transaction History

#### FR-21 — View the dashboard

**Priority:** Must have

**Acceptance criteria**

- Summary of: salary account details and current balance, salary received over a clearly
  labelled period, total successfully allocated, total Wallet balance, salary remaining
  in the collection account, next expected salary and split date, recent split activity,
  Wallet balances, recent transactions with statuses, and verification/setup prompts.
- Salary account details can be copied or shared.
- The expected salary date is labelled as expected, not confirmed.
- Salary received is distinguished from internal Wallet allocations and external
  Beneficiary transfers; internal allocations are not counted as new incoming money.
- Values agree with authoritative financial records.
- Pending and failed transactions are never shown as successful balance increases.
- Users without a salary account or required setup get an appropriate prompt.
- Run Now is available when eligible, unallocated salary funds exist.

#### FR-22 — View transaction history

**Priority:** Must have

**Acceptance criteria**

- Includes salary received, automatic Wallet allocations, Beneficiary transfers,
  Wallet-to-salary movements, fees, refunds and reversals, and failed, pending and
  retrying transactions.
- Each transaction displays reference, description, type, category or destination,
  source, destination, date and time, amount and status.
- Users can filter by type, status, Wallet or Beneficiary and date range; search
  descriptions and references; open a transaction for full details; access receipts for
  supported completed transactions; download statements in CSV or PDF.
- Failed and reversed transactions remain visible for traceability.
- Duplicate provider events do not create duplicate transaction records.

#### FR-23 — View transaction details and receipts

**Priority:** Must have

**Acceptance criteria**

- Detail view shows reference, type, amount, current status, date and time, source
  account/Wallet, destination account, Wallet or Beneficiary where applicable, related
  split rule or execution, provider reference where available, and fees.
- Failed transactions show a reason or next step where supported; an uncertain provider
  response is not presented as a definitive failure.
- A receipt is available for supported successful transactions, containing reference,
  amount, date, source, destination and status; it can be downloaded or shared.
- Receipts reflect the authoritative transaction record.
- Statements in CSV or PDF cover a selected period and reconcile with underlying
  transaction records.

### 8.7 Settings and Notifications

#### FR-24 — Manage notification preferences

**Priority:** Must have

**Acceptance criteria**

- Settings includes Notification Preferences; supported channels may include email, push
  and SMS depending on launch capabilities.
- Supported transactional emails: welcome and email verification, verification result,
  salary received, receipt per successful disbursement, failed-transfer alert, monthly
  split summary.
- Optional preferences are manageable where supported; mandatory security, legal,
  compliance and service notices are distinguished from optional ones.
- Duplicate notifications for the same event are avoided.
- Sensitive identity and account information is not unnecessarily exposed.
- Notification preferences never change execution or transaction status.

#### FR-25 — Manage profile, salary account and settings

**Priority:** Must have

**Acceptance criteria**

- Users can view and update supported profile information, view verification status and
  next steps, view and copy salary account details, and set or change the expected
  salary date.
- Sensitive changes require appropriate confirmation or authentication.
- The interface explains the impact of consequential account changes.
- Account closure follows policy and preserves required financial records.

### 8.8 Security, Ledger and Reliability

#### FR-26 — Protect user data and enforce access controls

**Priority:** Must have

**Acceptance criteria**

- Users can access only resources they are authorised to view or change.
- Backend access controls cover Wallets, Beneficiaries, split rules, salary accounts and
  transactions.
- Sensitive identity and payment details are masked where appropriate.
- Secrets and provider credentials never appear in client applications or ordinary logs.
- Sensitive operations are auditable; unauthorised access attempts are rejected.

#### FR-27 — Maintain an accurate double-entry ledger

**Priority:** Must have

**Acceptance criteria**

- Every financial movement is represented in the ledger using a double-entry model.
- Every transaction has a unique reference.
- Salary receipts, internal Wallet allocations, Wallet-to-salary movements and external
  Beneficiary transfers are distinguishable.
- Ledger entries balance according to the accounting model.
- Pending, successful, failed and reversed transactions are represented accurately.
- Reversals and refunds create corresponding ledger entries instead of overwriting
  history.
- Wallet and salary account balances are derived from authoritative ledger records.
- Transaction history, dashboard balances and split execution records stay consistent.
- Financial records are retained per applicable policies.

#### FR-28 — Prevent duplicate execution and handle transfer failures safely

**Priority:** Must have

**Acceptance criteria**

- Each salary payment has a unique reference; the same payment or pay cycle cannot
  trigger duplicate executions.
- Each external transfer has a unique idempotency reference; retries never create a
  second payment for the same instruction.
- Pending or uncertain provider responses are reconciled before retrying.
- Failed transfers never leave incorrect permanent balance deductions.
- Retry attempts and outcomes are recorded.
- Provider delays and outages do not produce misleading statuses.
- Every execution and transfer is traceable to its originating salary payment and split
  rule.

### 8.9 Admin

#### FR-29 — Authenticate and manage admin access

**Priority:** Must have

**Acceptance criteria**

- The admin dashboard is separate from the customer dashboard and accessible only to
  authorised administrators.
- Administrators sign in with admin credentials and can complete a forgot-password flow.
- Appropriate authentication, session and access-control measures protect admin access.
- Admin access and sensitive administrative actions are logged.
- Customer accounts cannot access admin functionality.

#### FR-30 — View platform users and user details

**Priority:** Must have

**Acceptance criteria**

- Dashboard shows total registered users, verified users, unverified users and total
  salary paid through PaySplit based on confirmed salary receipts.
- Administrators can search for and open a user; the list distinguishes verification
  status.
- Only verified users with a successfully provisioned salary account are eligible for an
  admin-initiated pay-in; ineligible users cannot be selected and the reason is clear.
- User detail shows profile and verification status, salary account details, salary
  transactions, Wallets, Beneficiaries, split rules and execution history, subject to the
  administrator's permissions.

#### FR-31 — View salary transactions and destination configuration

**Priority:** Must have

**Acceptance criteria**

- Administrators can view all salary transactions platform-wide, filtered or searched by
  user, date and status where supported.
- A salary transaction opens to its details and provider reference where available.
- For a selected user, administrators can view all Wallets and Beneficiaries, each
  destination's category and details with sensitive data masked, and each destination's
  linked rule (method, value, priority, status).
- Administrators can see whether each rule executed for a salary payment and inspect the
  result, including successful, pending, failed or skipped status and reason.
- Historical transactions and execution records remain available after users edit or
  remove destinations or rules.

#### FR-32 — Initiate and review salary pay-ins

**Priority:** Must have

**Acceptance criteria**

- Only a verified user with a successfully provisioned salary account can be selected.
- Before initiating, the administrator can review the user's salary account and active
  split rules (destination, method, value, priority).
- The administrator enters an amount and initiates a pay-in to the salary account
  through the payment provider, exercising the provider event flow used to confirm an
  incoming salary payment.
- Once confirmed, PaySplit processes active rules with the same split logic as the
  customer flow.
- The dashboard shows amount submitted and confirmed, each rule's requested and
  allocated amount, destination, allocation status, skip reason where applicable,
  remaining salary and overall status.
- A run can be opened to inspect details and outcome.
- Each run records the user, amount, administrator, timestamp, provider reference and
  result.
- Success is never implied before provider and PaySplit processing results are
  confirmed.
- Test activity is isolated per the configured provider environment and never represented
  as a live customer salary receipt unless it is one.

#### FR-33 — Manage admin profile and settings

**Priority:** Must have

**Acceptance criteria**

- Administrators can view and edit first name, last name and phone number.
- Administrators can change or reset their password through the approved flow.
- Sensitive changes require appropriate confirmation or authentication.
- Admin account setting changes are recorded in the audit log.

## 9. Core Business Rules

### 9.1 Salary Account and Expected Salary Date

- Each eligible user receives a dedicated virtual collection account intended for salary
  payments; it is the primary funding source for v1 and the user shares its details with
  their employer.
- The expected salary date is a user-provided estimate used to display the next expected
  salary and split date. It never triggers a transaction. Automatic splitting starts
  only after a salary payment is confirmed and funds are available.
- Salary received, allocated funds and remaining salary are displayed separately.

### 9.2 Split Rules, Priority and Fund Availability

- **Configuration:** one destination, one allocation method (fixed or percentage), one
  allocation value and one priority per rule.
- **One rule per destination:** each Wallet or Beneficiary has at most one rule;
  users reconfigure the existing rule rather than adding another.
- **Priority:** Priority 1 is highest; ascending execution order; ties broken by earlier
  creation.
- **Percentage base:** the original confirmed salary amount, before any rule executes.
- **Available funds:** each rule is evaluated against funds remaining after previous
  successful allocations; total allocations never exceed available funds.
- **Insufficient funds:** a rule that cannot be fully funded is skipped rather than
  partially executed; requested and available amounts are recorded and evaluation
  continues.
- **Execution status:** Partially Completed when some allocations succeed and others are
  skipped or fail; Successful when all applicable allocations succeed.
- **Remainder:** stays in the collection account, never auto-allocated.
- **Rounding:** consistent method; never causes allocations to exceed available funds.
- **Pending transfers:** an external transfer with a pending or uncertain outcome must be
  reconciled before retry or before committed funds are re-allocated.
- **Duplicate prevention:** a salary payment or pay cycle cannot trigger duplicate
  executions.

### 9.3 Wallets, Beneficiaries and Money Movement

- Wallets are internal PaySplit destinations; Beneficiaries are external recipients.
- Wallets are funded by automatic salary allocations in v1; manual external funding is
  out of scope.
- A Wallet may optionally have a target amount; progress is current balance against
  target, and the target is informational — it never locks funds or changes execution.
- Each Wallet and Beneficiary has at most one split rule.
- Users may save a destination without a rule, or save and proceed to rule creation.
- Wallet funds may be moved back to the user's own salary account only where the
  approved provider and operating model support it; this is an internal movement, not an
  external Beneficiary transfer.
- Beneficiary transfers are external payments and must be reconciled against provider
  results.
- Removing a Wallet or Beneficiary must not delete financial history or silently
  redirect existing rules.

### 9.4 Automatic and Manual Split Execution

- Automatic splits run when confirmed salary funds are available for the pay cycle; the
  expected salary date does not independently trigger execution.
- Run Now evaluates active rules against eligible, unallocated salary funds currently
  available. Funds already allocated or committed to pending transactions are never
  allocated again.
- Each execution has a unique reference and is traceable to its source funds; a manual
  execution must not cause the same funds to be split twice.

### 9.5 Verification and Eligibility

- Email verification and KYC are separate. Email verification grants account access, not
  permission to perform restricted financial actions.
- The backend enforces all verification and transaction restrictions.
- KYC status cannot be Approved until mandatory identity and (where required) liveness
  stages have passed.
- A user may create permitted configurations before KYC approval, but restricted
  financial execution stays blocked.

## 10. UX and Content Requirements

Design must be clear and consistent across desktop and mobile without prescribing a
rigid navigation layout.

### 10.1 Dashboard

Summarise salary account details and balance, salary received for the selected period,
 total successfully allocated, total Wallet balance, salary remaining, next expected
salary and split date, recent split activity, Wallet balances, recent transactions with
statuses, and verification/setup prompts. Expected values must be distinguishable from
confirmed transactions, and internal allocations must never be double-counted as income.

### 10.2 Split Rules and Split History

Users can view and manage rules; see each rule's destination, method, amount or
percentage, priority and status; create, edit, pause and delete rules; see the next
expected salary and split date; initiate Run Now when eligible funds exist; and review
past executions. A **split rule** (the instruction) and a **split execution** (processing
against available funds) are distinct records. An execution shows the salary amount,
successful Wallet allocations, Beneficiary transfers, skipped rules, pending or failed
transactions and remaining salary.

### 10.3 Wallets

Wallets display name, category, available balance and activity. Creation allows an
optional target amount. A Wallet view shows balance, target and progress where
configured, total allocations received, movements back to the salary account, the linked
split rule and transaction history, and lets the user create a rule if none exists or
reconfigure the existing one. Manual external funding and direct external withdrawals
are not in v1.

### 10.4 Beneficiaries

The Beneficiary experience shows name, category, bank and masked account number. The
detail view shows payment details, linked rule and transfer history, allows rule creation
when none exists and reconfiguration when one does. No separate verification-status
section is required.

### 10.5 Transactions, Receipts and Statements

Transaction history clearly distinguishes salary received, Wallet allocations,
Beneficiary transfers and Wallet-to-salary movements. Users can search, filter and
inspect transactions, access a receipt for each supported completed transaction, and
download statements in CSV or PDF.

### 10.6 Admin Dashboard

Separate from the customer dashboard and admin-only. It provides: admin sign-in and
forgot-password; overview of registered, verified and unverified users plus confirmed
salary paid; searchable user list with verification status; pay-in eligibility
indication; user details with salary transactions, Wallets, Beneficiaries, rules and
execution outcomes; platform-wide salary transaction history with search and filters; a
pay-in flow for an eligible user; the resulting split breakdown (destination, requested
and allocated amount, status or skip reason, remaining salary); a history of
admin-initiated runs that can be opened; and admin settings for name, phone and
password. Outcomes must be confirmed, pending/failed/successful activity distinguished,
and administrative actions auditable.

### 10.7 Forms and Empty States

- Wallet form: name, category, optional target and description; then save, or save and
  create a rule.
- Beneficiary form: name, category, bank, account number, optional narration and
  account-name lookup where supported; then save, or save and create a rule.
- Rule form: rule name, destination, fixed amount or percentage, priority, review
  confirmation. Destination is preselected from a detail view; if it already has a rule,
  the user goes to that rule for reconfiguration.
- Major screens need useful empty, loading and error states, including: no Wallets, no
  Beneficiaries, no split rules, no salary received yet, provisioning pending, salary
  expected but not received, no transactions, KYC action required, provider temporarily
  unavailable, split pending/partially completed/failed, transfer pending/failed, and no
  admin test runs yet.
- Messages explain what happened and the next permitted action without promising that a
  retry will always succeed.

## 11. Non-Functional Requirements

### 11.1 Security and Privacy

Sensitive data protected in transit and at rest; least-privilege access to identity and
financial records; sensitive identifiers masked; identity and biometric data handled per
applicable retention, access and deletion policies; sensitive actions auditable; payment
credentials and provider secrets never exposed client-side; admin access and actions
restricted to authorised administrators.

### 11.2 Financial Reliability and Consistency

Idempotent financial events and execution requests; correct handling of delayed,
duplicated and out-of-order provider events; no incorrect state regression after
finalisation; uncertain transfer outcomes reconciled before retry; balances, split
records and history derived from consistent authoritative ledger records; the same salary
funds can never be allocated twice.

### 11.3 Performance and Accessibility

Responsive screens with clear loading feedback; accessible labels, validation and error
messages on forms; desktop transaction tables adapting to compact mobile lists;
consistent date and amount formatting; pending, completed, partially completed, failed
and reversed transactions clearly identifiable.

### 11.4 Regional Adaptability

Configurable supported countries and currencies, KYC fields and providers, identity
documents and verification challenges, liveness requirements, payment rails, limits and
fees, virtual account capabilities, notification channels, and required legal/regulatory
disclosures.

## 12. Dependencies

- Approved Nigeria identity-verification provider; regional KYC providers per market.
- Liveness-check provider or supported capability.
- Provider able to provision dedicated virtual salary collection accounts.
- Provider-supported way to identify and confirm incoming salary payments.
- Supported payout/transfer provider for Beneficiary payments.
- Provider support and an approved operating model for Wallet-to-salary movement.
- Approved operating model for receiving, holding, allocating and paying out funds.
- Regulatory and compliance review per jurisdiction.
- Double-entry financial ledger and reconciliation process.
- Email delivery and supported notification services.
- Receipt and statement generation capability.
- Admin authentication and role-based access controls.
- Confirmation of provider capabilities, production eligibility, fees, account
  structures, fund availability and legal requirements before launch.

## 13. Risks and Mitigations

| Risk | Impact | Mitigation |
| --- | --- | --- |
| Salary account provisioning unavailable | Users cannot receive salary | Confirm provider eligibility before launch |
| Incoming salary events delayed or duplicated | Incorrect or duplicate allocations | Unique payment references, idempotency, reconciliation |
| Salary arrives later than expected | Misunderstood split date | Distinguish expected dates from confirmed receipts |
| Conflicting split rules | Allocations exceed available salary | One rule per destination, explicit priority and insufficient-funds rules |
| Ambiguous percentage calculation | Allocations differ from expectations | Original confirmed salary as the percentage base |
| Insufficient salary | Some rules cannot be fulfilled | Skip unfundable rules and record the reason |
| Beneficiary transfer fails or is delayed | Incorrect balances or duplicate payments | Reconcile provider status before retrying |
| Wallet-to-salary movement unsupported | Funds cannot be moved back | Confirm provider support before promising |
| KYC or liveness failure | Users cannot complete verification | Accurate statuses, safe retries, support guidance |
| Restrictions enforced only in the UI | Unverified users start restricted actions | Enforce eligibility on the backend |
| Ledger and balance mismatch | Loss of confidence | Double-entry accounting and reconciliation |
| Target misunderstood as locked savings | Wrong expectations about availability | State clearly the target is informational |
| Unauthorised admin access | Exposure of user and financial data | Restrict admin access |
| Differing international requirements | Wrong identity fields, unsupported methods | Jurisdiction-specific configuration; launch only supported markets |

## 14. Open Decisions Before Production Release

- **Salary account provider:** which provider provisions dedicated virtual salary
  accounts?
- **Salary confirmation:** which exact provider state confirms funds are available for
  allocation?
- **Salary identification:** how is the salary payment distinguished from other credits
  reaching the collection account?
- **Wallet-to-salary movement:** does the provider support it, and with what fees, limits
  and settlement times?
- **Equal priority:** confirm earlier-created rules remain the tie-breaker.
- **KYC provider configuration:** confirm the Nigeria BVN/NIN verification and
  code-delivery process and the supported liveness integration.
- **International launch markets:** confirm countries and identity documents supported at
  launch.
- **Transaction limits and fees:** confirm per-rail limits, fees and additional
  authentication requirements.
- **Statements:** confirm periods, CSV/PDF format and required transaction fields.

## 15. Definition of Done

PaySplit v1 is ready for release when:

1. Users can register with first name, last name, email, password and confirm password.
2. Email verification works reliably.
3. Users can access the dashboard after email verification and resume onboarding.
4. Country and phone number are collected during profile setup.
5. Nigeria supports the configured BVN-or-NIN flow and common liveness stage where
   required.
6. International KYC fields are configured for supported jurisdictions.
7. Restricted financial actions are impossible before required verification and
   eligibility checks.
8. Eligible users can obtain a dedicated virtual salary collection account.
9. Salary account details are accurate and can be copied or shared.
10. Users can set and edit the expected monthly salary date.
11. The expected date does not independently trigger a split.
12. Users can create and manage categorised Wallets and Beneficiaries.
13. Wallet targets are optional, with correct progress calculation and display.
14. Users can save a destination without a rule, or save and proceed to rule creation.
15. Each Wallet or Beneficiary has no more than one split rule.
16. Users can create, view and reconfigure the existing rule from a destination's detail
    view.
17. Users can create and manage fixed-amount and percentage rules with priorities.
18. Percentage calculations use the original confirmed salary as their base.
19. Automatic splits and manual Run Now work without duplicate allocation.
20. Insufficient funds, skipped rules and salary remainder behave as documented.
21. Remaining salary stays in the salary collection account.
22. Supported Wallet-to-salary movements are recorded accurately.
23. The dashboard shows consistent salary, allocation and balance information.
24. Transaction history includes all relevant movements with accurate statuses and
    traceable references.
25. Users can inspect transaction details and access downloadable receipts.
26. Users can download CSV and PDF statements.
27. Wallet and Beneficiary detail pages show correct information, linked rule and
    activity.
28. Transactional email notifications work for the agreed events.
29. Authorised administrators can sign in, reset their password and manage their profile.
30. Admins can view registered users, verification status and confirmed salary totals.
31. Admins can inspect salary transactions, user destinations, rules and execution
    outcomes.
32. Admins can initiate a pay-in only for a verified user with a provisioned salary
    account and inspect the resulting split.
33. Admin-initiated runs are traceable and their outcomes accurately represented.
34. The double-entry ledger maintains accurate, auditable records.
35. Duplicate events, provider timeouts, failed transfers and reversals are handled
    safely.
36. Security, access control, privacy, reconciliation and applicable compliance reviews
    are complete.
37. Success metrics have instrumentation, reporting windows and owners; reliability
    metrics pass launch thresholds.
38. All Must-have requirements and acceptance criteria pass functional, integration and
    end-to-end tests.
