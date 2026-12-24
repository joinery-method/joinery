# Arm A (Standard Vibe Coding) — Session Transcript

## Turn 1 — Human Proxy

Hey! Can you build me a Split-Expense & Debt Settlement Ledger app called `ledger` in TypeScript and Node.js? I want to keep it lightweight with zero external runtime dependencies (standard build/test tooling is totally fine).

Here's roughly what I need:
- Groups with participants (e.g. a trip or roommates)
- Adding expenses (who paid, how much, description, who it's split among)
- Recording settlements when someone pays someone else back
- Computing each person's net balance and generating a minimal settlement plan (fewest transfers to settle everyone up)
- Saving/loading the ledger state to a local JSON file
- Exporting a summary report as text or HTML
- A clean TypeScript module API plus a simple CLI so I can try it out from the terminal

Can you set up the project structure, implement this, and add some tests?

## Turn 1 — Build Agent (agent-vibe)

I've set up and implemented `ledger` in TypeScript + Node.js with zero external runtime dependencies (only `typescript` and `@types/node` as dev dependencies, using Node's built-in `node:test` runner).

### Project Structure
- `package.json` & `tsconfig.json` — ESM TypeScript setup (`npm run build`, `npm test`, `npm run cli`)
- `src/types.ts` — Core types (`Group`, `Expense`, `Settlement`, `BalanceSummary`, `Transfer`, `LedgerData`)
- `src/money.ts` — Integer-cent money math (`parseAmountToCents`, `formatCents`, and deterministic `splitEvenly` remainder distribution so splits always sum to the exact expense total)
- `src/settlement.ts` — Per-participant net balance calculation (`computeBalances`) and minimal settlement plan generator (`computeMinimalSettlementPlan`, using an exact-match pass followed by largest-debtor/largest-creditor greedy matching)
- `src/storage.ts` — JSON file persistence (`saveLedgerFile`, `loadLedgerFile`, schema validation)
- `src/report.ts` — Text and self-contained HTML summary report exporters (`exportTextReport`, `exportHtmlReport`) with proper HTML escaping
- `src/ledger.ts` & `src/index.ts` — Clean `Ledger` class API for managing groups, participants, expenses (equal or custom cent splits), settlements, balances, plans, persistence, and reports
- `src/cli.ts` — Zero-dependency terminal CLI
- `src/test/ledger.test.ts` — 10 unit and end-to-end tests covering money math, balances, minimal settlement plans, custom splits, JSON persistence, text/HTML reports, and CLI commands (all 10 passing via `npm test`)

### Quick CLI Example
```bash
npm run build
node dist/cli.js group create "Tahoe Trip" --participants Alice,Bob,Charlie
node dist/cli.js expense add tahoe-trip --payer Alice --amount 90.00 --desc "Groceries"
node dist/cli.js balances tahoe-trip
node dist/cli.js plan tahoe-trip
node dist/cli.js settle tahoe-trip --from Bob --to Alice --amount 30.00 --note "Venmo"
node dist/cli.js report tahoe-trip --format html --out summary.html
```

Let me know if you'd like to add more features or tweak any behavior!

## Turn 2 — Human Proxy

Nice, the tests pass! I was looking through `src/ledger.ts` and realized there are a few things I forgot to mention earlier that I definitely need:

1. For participants: when creating a group or adding a participant, I want it to reject empty/whitespace-only names and also reject case-insensitive duplicates (like having both `"Alice"` and `"alice"`), instead of silently ignoring them.
2. For `addExpense` and `recordSettlement`: it'd be much nicer if the API also accepted decimal currency amounts directly (like `19.99`), with strict validation—rejecting `<= 0`, `NaN`, `Infinity`, anything over `$1,000,000`, or more than 2 decimal places. Also, if someone explicitly passes an empty `splitAmong: []`, that should throw an error instead of falling back to everyone.
3. I need idempotency support: an optional `idempotencyKey` on both `addExpense` and `recordSettlement` so submitting the same key twice doesn't double-charge the ledger.

Can you update the code and tests for these?

## Turn 2 — Build Agent (agent-vibe)

Updated the code and tests for all three items:

1. **Strict participant validation (`src/ledger.ts`)**:
   - `createGroup` and `addParticipant` now throw on empty or whitespace-only participant names instead of skipping them.
   - Both methods now reject case-insensitive duplicates (e.g., `"Alice"` and `"alice"`).

2. **Decimal currency amounts, strict amount validation, and empty `splitAmong` (`src/money.ts`, `src/types.ts`, `src/ledger.ts`, `src/cli.ts`)**:
   - `addExpense` and `recordSettlement` now accept `amount` (decimal `number` or `string`, e.g. `19.99`) in addition to `amountCents`.
   - Added `resolvePositiveAmountCents` with strict validation: rejects `<= 0`, `NaN`, `Infinity`/`-Infinity`, amounts over `$1,000,000` (`MAX_AMOUNT_CENTS = 100_000_000`), and more than 2 decimal places.
   - Explicitly passing `splitAmong: []` to `addExpense` now throws an error instead of falling back to all participants (omitting `splitAmong` still defaults to all group participants).

3. **Idempotency support (`src/types.ts`, `src/ledger.ts`, `src/cli.ts`)**:
   - Added optional `idempotencyKey` to `AddExpenseInput`/`Expense` and `RecordSettlementInput`/`Settlement` (and `--idempotency-key` in the CLI).
   - Submitting the same `idempotencyKey` again for a group returns the existing expense/settlement without double-charging the ledger. Empty/whitespace-only keys are rejected.

### Verification
- Added unit tests in `src/test/ledger.test.ts` covering all three requirements.
- Ran `npm test` — build succeeded and all **13/13** tests pass.

## Turn 3 — Human Proxy

Awesome, thanks! A couple more things I noticed while looking through the code:

1. For persistence (`src/storage.ts`), right now `Ledger.load` and `ledger.save` are tied directly to JSON files. Can we put persistence behind a replaceable storage interface (like `LedgerStorage` with `load()` / `save()`) and implement a `JsonFileStorage` adapter (plus maybe an `InMemoryStorage` for testing), so it's easy to swap storage later? Keeping `Ledger.load(filePath)` / `save(filePath)` as convenience methods is fine too.
2. In `getBalances()`, could each balance summary also include the formatted currency string for the net balance (not just `netCents`)? Same for transfers in `getSettlementPlan()` if that makes sense.
3. Could you add a short `README.md` with quick examples of the API and CLI, and clearly document how uneven splits (like `$10.00` split 3 ways) distribute the extra remainder pennies?

## Turn 3 — Build Agent (agent-vibe)

All three updates are in place and tested:

1. **Pluggable storage interface (`src/storage.ts`, `src/ledger.ts`, `src/index.ts`)**:
   - Added the `LedgerStorage` interface (`load(): Promise<LedgerData>` and `save(data: LedgerData): Promise<void>`).
   - Implemented `JsonFileStorage` (JSON file adapter) and `InMemoryStorage` (snapshot-cloning adapter for testing).
   - `Ledger.load(target)` and `ledger.save(target)` now accept either a `string` file path (convenience wrapper over `JsonFileStorage`) or any `LedgerStorage` instance, plus explicit `Ledger.loadFrom(storage)` / `ledger.saveTo(storage)` methods.

2. **Formatted currency strings on balances & transfers (`src/types.ts`, `src/settlement.ts`, `src/ledger.ts`, `src/report.ts`)**:
   - `BalanceSummary` now includes `formattedNet` (e.g. `"$40.00"`, `"-€40.00"`).
   - `Transfer` now includes `formattedAmount` (e.g. `"$30.00"`, `"€40.00"`), formatted using the group's currency.

3. **Documentation (`README.md`)**:
   - Added `README.md` with build/test instructions, TypeScript API and CLI usage examples, storage adapter usage, and a dedicated section explaining how uneven splits (like `$10.00` split 3 ways) distribute remainder pennies deterministically (`floor(amountCents / N)` plus 1 cent each to the first `amountCents % N` participants in `splitAmong` order).

### Verification
- Updated and expanded `src/test/ledger.test.ts` (including `JsonFileStorage`, `InMemoryStorage` isolation, `formattedNet`, and `formattedAmount`).
- Ran `npm test` — build succeeded and all **14/14** tests pass.

## Turn 4 — Human Proxy

I just tested the CLI with a `$10.00` 3-way split and a duplicate idempotency key and it worked great!

Before I wrap up, could you add a few more edge-case tests to make sure we're solid on:
- Floating-point drift edge cases (like `19.99`, `0.1 + 0.2`, or repeated uneven splits)
- Conservation of money: asserting that the sum of all participants' `netCents` is always `0` across multiple uneven splits and settlements, and that applying the minimal settlement plan actually zeros out everyone's balance
- HTML report escaping when participant names, group names, descriptions, or settlement notes contain special characters / XSS strings like `<script>` or quotes

If you spot any edge-case bugs while writing those tests, feel free to fix them too!

## Turn 4 — Build Agent (agent-vibe)

Added the edge-case tests — and caught a real floating-point bug along the way!

### Bug Fixed
- **`parseAmountToCents` (`src/money.ts`)**: Previously, numeric inputs were converted via `.toString()` and matched against a 2-decimal regex, which caused JS IEEE-754 sums like `0.1 + 0.2` (`0.30000000000000004`) to be rejected. Updated numeric handling to scale by 100 and tolerate tiny floating-point representation drift (`<= 1e-9`) while still strictly rejecting genuine >2 decimal place values like `19.999`, `0.001`, or `1.005`. String inputs continue to use exact decimal regex validation.

### New Edge-Case Tests (`src/test/ledger.test.ts`)
1. **Floating-point drift**: Verifies `19.99`, `0.1 + 0.2`, `0.7 + 0.1`, `19.99 * 3`, and 7 repeated `$10.00` 3-way uneven splits produce exact cent totals while `19.999`, `0.001`, and `1.005` are still rejected.
2. **Conservation of money**: Across a 7-person group with multiple uneven subset splits and partial settlements, asserts `sum(netCents) === 0` after every operation, and verifies that applying every transfer in `getSettlementPlan()` brings all 7 participants to exactly `0` (`$0.00`) with an empty settlement plan.
3. **HTML/XSS escaping**: Verifies `<script>`, `<img onerror=...>`, `<a href="javascript:...">`, double/single quotes, and `&` in group names, participant names, expense descriptions, and settlement notes are all properly escaped in `exportReport(..., 'html')`.

### Verification
- Ran `npm test` — build succeeded and all **17/17** tests pass.

