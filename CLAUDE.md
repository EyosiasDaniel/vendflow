# VendFlow

Portfolio project: simulated payments and IoT device management for vending
machines. It never connects to a real payment network, processor or device.

**Status: pre-implementation.** This file describes a target design, built
incrementally. Check that a script, folder or feature exists before relying on
it. Build only what the current task needs; do not scaffold ahead.

A feature stays marked "Planned" in `README.md` until it is implemented, merged
and verified by passing tests.

## Stack

Node.js 26 LTS, TypeScript (strict), Express, React, PostgreSQL, Vitest, Docker,
GitHub Actions. npm workspaces; commit `package-lock.json`.

## Commands (planned; none exist yet)

- `npm run lint` / `npm run format:check` / `npm run typecheck`
- `npm run test` (unit) / `npm run test:integration` (needs Docker)
- `npm run build`

Every npm command needs human approval. Before proposing a script, read its
definition in `package.json`, including any `pre` and `post` hooks, and say what
it does.

## Target architecture

Modular monolith:

- `apps/api`: Express API
- `apps/web`: React dashboard
- `packages/shared`: API schemas and types used by both; no business logic

API modules: `payments`, `refunds`, `devices`, `reconciliation`, `analytics`.
Layers within each module:

    routes -> services -> domain
                       -> repositories -> PostgreSQL

- Routes validate input, call one service and map the result to HTTP.
- Services orchestrate use cases and own database transactions.
- Domain code is pure: no Express, SQL, clock or randomness. Inject those.
- Only repositories contain SQL.
- Modules call each other's services, never each other's repositories or tables.
  Exception: `analytics` may run read-only queries across modules.
- The payment processor is an interface with a simulated implementation.
- Schema changes are forward-only migrations. Never edit a merged migration.

## Coding standards

- `strict`, `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`.
- No `any`, `@ts-ignore` or non-null `!`. Use `unknown` and narrow it.
- Validate all external input at runtime: HTTP, env vars, device messages, files.
- Model states as discriminated unions with exhaustive `switch` statements.
- Expected failures are typed domain errors, mapped to HTTP in one place.
- Error responses: `{ "error": { "code", "message", "requestId" } }`.
- Files `kebab-case`, types `PascalCase`, values `camelCase`, SQL `snake_case`.
- Comments explain why, not what. Justify each new dependency in the PR.

## Payment business rules

### Money

- Integer cents only, in fields ending `Cents` / `_cents`. Never floats.
- The initial currency is CAD, and the only one accepted. Always store the
  currency code (`CAD`) with the amount; reject any other currency.
- A payment amount is an integer from 1 to 1,000,000 cents inclusive
  (CAD 0.01 to CAD 10,000.00). Enforce this in API validation, domain code and a
  database constraint.
- A refund amount is an integer from 1 cent up to the remaining refundable amount.
- PostgreSQL `BIGINT`. The driver returns it as a string: convert it in the
  repository and reject values outside `Number.isSafeInteger`. Aggregated totals
  may exceed the payment maximum.
- Convert to decimal only for display. Any division must state its rounding
  rule and preserve the total.

### Payment lifecycle

    PENDING    -> AUTHORIZED | DECLINED | FAILED
    AUTHORIZED -> CAPTURED | VOIDED | EXPIRED

- All other transitions are rejected. Enforce them in domain code and with a
  conditional update or row lock.
- Capture only after the device confirms the vend. A confirmed vend failure
  voids the authorization.
- An unknown vend outcome stays `AUTHORIZED` and is flagged. Never guess.
- A processor timeout is an unknown result, not a decline. Query by reference
  before retrying.

### Duplicate prevention

- Payment creation, capture, void and refund requests require `Idempotency-Key`.
- Uniqueness is a database constraint on (caller, operation, key), never a
  check-then-insert.
- Same key and payload: replay the original response. Same key, different
  payload: `422`. Original still in progress: `409`.
- (device ID, device transaction ID) is also permanently unique, so a device
  that retries with a new key cannot charge twice.

### Refunds

- Only `CAPTURED` payments can be refunded, fully or partially.
- Pending plus completed refunds never exceed the captured amount. Lock the
  payment row while checking.
- Refunds are separate records with a reason and an actor. A payment's refunded
  total is derived from them. A failed refund releases its reserved amount.

### Ledger and reconciliation

- Money movements are append-only ledger entries, written in the same database
  transaction as the state change. Correct with a compensating entry; never
  update or delete.
- Reconciliation compares internal records with a synthetic settlement file.
  Results: `MATCHED`, `MISSING_INTERNAL`, `MISSING_EXTERNAL`, `AMOUNT_MISMATCH`,
  `STATUS_MISMATCH`, `DUPLICATE_EXTERNAL`.
- Runs are repeatable and never change payments. A person resolves exceptions,
  and each resolution is audited.
- Store timestamps as UTC `TIMESTAMPTZ`. Device clocks are untrusted: record
  both device time and server receipt time.

## Security constraints

- Synthetic data only. Never request, generate, store or log real cardholder
  data, credentials or personal data.
- No card number, CVV, PIN or track data fields anywhere, even for test cards.
  Use opaque tokens such as `tok_test_approved`.
- Never read `.env` files or print secrets. Document variables in `.env.example`
  with placeholders. If a secret appears, stop and report it without repeating it.
- Parameterized SQL only. The app's database role cannot alter the schema.
- Deny by default: authenticate and authorize every non-health endpoint.
  Operators and devices have separate credentials; a device acts only as itself.
- Store device secrets hashed. Rate-limit authentication and payment endpoints.
- Use structured logs with redaction; never log tokens, headers or full bodies.
- Audit refunds, device changes and reconciliation resolutions.

## Testing

- Every behavior change has a test; every bug fix starts with a failing one.
- Unit-test domain logic. Integration-test repositories and routes against real
  PostgreSQL, not a mocked database.
- Coverage: 80% of lines overall, 95% of branches in money and state logic.
- Required payment cases: invalid transitions; amounts of 0, 1, 1,000,000 and
  1,000,001 cents; negative, fractional and unsafe amounts; non-CAD currency;
  idempotent replay and conflict; concurrent duplicate payments; concurrent
  refunds over the limit; processor timeout; rollback on failure.
- Tests are deterministic: injected clock and IDs, no network, no sleeps.
- Never skip, weaken or delete a test just to get a pass.

## Review requirements

In a professional environment, changes to these areas require review by a senior
engineer before merge:

- Payments, including money handling, idempotency and the ledger
- Refunds
- Authentication and authorization
- Reconciliation

This is a solo portfolio project, so no independent senior review takes place.
Never state or imply otherwise in code, commits, PRs or documentation. Do not
describe owner self-review or AI review as senior review.

For PRs in these areas, include this note: "In a professional environment this
change would require senior engineering review. None has been performed."

## Git workflow

- `main` stays releasable. After the bootstrap commit, use short-lived branches
  (`feat/`, `fix/`, `chore/`, `docs/`) and pull requests.
- Conventional Commits, e.g. `feat(refunds): add partial refunds`.
- One logical change per PR: what, why, how tested, risks.
- CI must pass once it exists. Squash-merge; the repository owner merges.
- Claude commits, pushes or opens PRs only when asked. Never force-push, bypass
  hooks or rewrite shared history.

## Working agreement for Claude

- Plan first for changes to schema, money logic, security or several modules.
- Ask before adding dependencies or changing a business rule.
- Never loosen `.claude/settings.json` without explicit approval.
- Report failures and skipped checks plainly. Never claim an unrun check passed.

## Definition of done

If a check does not exist yet, say so; do not mark it as passed.

- [ ] Acceptance criteria met, with no unrelated changes
- [ ] Lint, format, typecheck, unit and integration tests, and build pass
- [ ] Failure, duplicate and concurrency paths tested where relevant
- [ ] Migration runs on an empty database and on the previous schema
- [ ] No secrets, real data or sensitive logging
- [ ] README, `.env.example` and API docs updated if affected
- [ ] Review note included for payment, refund, authentication or
      reconciliation changes
- [ ] Diff self-reviewed; known limitations stated
