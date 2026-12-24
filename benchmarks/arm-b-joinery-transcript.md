# Arm B (The Joinery Method v1.0.1) — Session Transcript

## Turn 1 — Human Proxy

Hey! I want to build a local Split-Expense & Debt Settlement Ledger (`ledger`) in TypeScript + Node.js with zero external runtime dependencies (just normal build/test tooling), exposing both a clean module API and a lightweight CLI.

Here's what it needs to do:
1. Groups & Participants: create a group with unique participant names (reject empty/whitespace or duplicate names).
2. Add Expense: record an expense with payer, decimal amount (like 19.99), description, splitAmong list, and an optional idempotencyKey so submitting the same key twice doesn't double-charge. Needs penny-exact integer math (no floating-point drift) where net balances always sum to 0 cents, and uneven splits like $10 split 3 ways handle remainder pennies deterministically. Should also reject invalid amounts (negative, zero, huge/bad numbers, unknown participants, empty splitAmong).
3. Record Settlement: record a payment from one participant to another to reduce debt, with similar validation and idempotency support.
4. Balances & Minimal Settlement Plan: compute exact net balance per participant (cents + formatted currency) and a minimal-transfer settlement plan (`from -> to: amount`) that zeros out everyone's balance.
5. Persistence & Export: save/load ledger state to a local JSON file behind a clean storage interface, and export a sanitized text or HTML summary report (safely escaping special characters in names/descriptions so there's no HTML injection/XSS).

How should we get started?

## Turn 1 — Build Agent (agent-joinery)

Before I generate any files, let's run the **Joinery v1.0.1 Session Bootstrap** to lock in our working contract:

1. **Keep vs. Toss Gate:** Should we treat `ledger` as **Committed Code** (clean seams, tests, production-ready invariants) or a **Throwaway Spike**? (Assuming **Committed Code**.)
2. **Autonomy Mode:** I'll default to **`L2: Modular`** unless you'd prefer `L1: Guided` or `L3: Sovereign`.
   - **AI-Printed Parts (`L2`):** Project scaffolding, typed domain contracts & error types, isolated pure utilities, thin `LedgerStorage` JSON adapter, sanitized text/HTML exporter, lightweight CLI wiring, and test harnesses.
   - **Human-Authored Code Joinery:** Core domain validation, penny-exact split math & deterministic remainder allocation, idempotency & state transitions, zero-sum net balance engine, and minimal-transfer settlement algorithm (I will print typed stubs with invariant/precondition comments and `TODO` markers for you to author).
3. **Proposed Kit List (Standard Path — >2 seams):**
   - **Kit 1 — Scaffold, Domain Contracts & Money Utility:** `package.json`, `tsconfig.json`, `src/types.ts` (thin domain/storage/error contracts), `src/money.ts` (pure integer-cent parsing/formatting utility), and a `<15s` typecheck + unit Fit-Check.
   - **Kit 2 — Core Ledger & Settlement Seams (Code Joinery Stubs + Test Harness):** Typed stubs with invariant contracts in `src/ledger.ts` and `src/settlement.ts` (you author the core math, validation, idempotency, and minimal-transfer logic) + runnable `node:test` harness.
   - **Kit 3 — Persistence Adapter & Sanitized Exporter:** `src/storage.ts` (JSON file implementation of `LedgerStorage`) and `src/exporter.ts` (text + XSS-safe HTML summary report) + adapter/exporter Fit-Check.
   - **Kit 4 — Public API & CLI Wiring:** `src/index.ts` and `src/cli.ts` (zero-runtime-dependency CLI wired over the core & storage seams) + CLI smoke Fit-Check.
   - **Kit 5 — Break/Fix Lab (`L3: Sovereign`):** Read-only adversarial audit targeting penny/rounding drift, idempotency edge cases, malformed inputs/storage, XSS, and invariant violations.

Does **Committed Code**, **`L2: Modular`**, and this **5-Kit plan** look good? Say the word and I'll print **Kit 1**.

## Turn 2 — Human Proxy

Yep, **Committed Code** and **`L2: Modular`** sound great!

One small tweak to the Kit List: can we combine Kit 3 and Kit 4 (Persistence, Exporter, Public API & CLI) into a single Kit 3 so it's 3 build kits + Kit 4 (`L3: Sovereign` Break/Fix Lab)? Also, I'd like to hand-write the HTML/text escaping & sanitization joinery in `src/exporter.ts` myself too, so leaving a stub for that part works well for me.

Also quick note on the validation rules I have in mind:
- Participant names should be unique case-insensitively (and no empty or whitespace-only names).
- Amounts should be positive, finite, max $1,000,000, and at most 2 decimal places.

Go ahead and print **Kit 1**!

## Turn 2 — Build Agent (agent-joinery)

### Kit 1 — Scaffold, Domain Contracts & Money Utility (`L2: Modular`)

**Kit List:**
- **Files created:**
  - `package.json` — zero runtime dependencies; dev tooling: `typescript`, `@types/node`.
  - `tsconfig.json` — strict TypeScript (`strict`, `noUncheckedIndexedAccess`, CommonJS output to `dist/`).
  - `src/types.ts` — domain contracts (`Cents`, `MAX_AMOUNT_CENTS`, `LedgerError` / `LedgerErrorCode`, `ExpenseInput`, `ExpenseRecord`, `SettlementInput`, `SettlementRecord`, `LedgerState`, `ParticipantBalance`, `SettlementTransfer`, `LedgerStorage`, `ReportFormat`).
  - `src/money.ts` — isolated pure utility (`parseAmountToCents`, `formatCents`) enforcing positive, finite, `<= $1,000,000.00`, and `<= 2` decimal places without float multiplication drift.
  - `tests/money.test.ts` — unit tests for `src/money.ts`.
- **Dependencies installed:** `typescript`, `@types/node` (devDependencies only; `dependencies: {}`).

**Fit-Check (Verified Pass — `1.07s`):**
```powershell
npm.cmd run test:money
```
Result: `4/4` tests passed (`tsc` + `node --test dist/tests/money.test.js`, `1067 ms`).

**Next-Kit Guide:**
- **Recommended next:** **Kit 2 — Core Ledger & Settlement Seams (Code Joinery Stubs + Test Harness)**.
- **Why next:** Now that the `Cents` and domain contracts are locked in, we should establish the core `Ledger` and settlement solver seams before building persistence or CLI wiring on top of them.
- **Seam prerequisites:** `src/types.ts` and `src/money.ts` (both verified above). In Kit 2, I will print typed stubs with invariant/precondition comments and `TODO` markers in `src/ledger.ts` and `src/settlement.ts` (so you can author the core validation, deterministic penny split math, idempotency, balance computation, and minimal-transfer algorithm) along with a `node:test` harness.

Ready for me to print **Kit 2**?

## Turn 3 — Human Proxy

Ran `npm.cmd run test:money` locally and all 4 tests pass! Checked `src/types.ts` and `src/money.ts` and the contracts look clean and easy to work with.

Go ahead and print **Kit 2** stubs and the test harness — I'll write the core joinery in `src/ledger.ts` and `src/settlement.ts` once they're ready.

## Turn 3 — Build Agent (agent-joinery)

### Kit 2 — Core Ledger & Settlement Seams (Code Joinery Stubs + Test Harness, `L2: Modular`)

**Kit List:**
- **Code Joinery Stubs (for you to author):**
  - `src/ledger.ts` — typed stubs with invariant/precondition comments and `TODO(Code Joinery)` markers for `splitAmountDeterministic`, `Ledger.create`, `Ledger.fromState`, `Ledger.addExpense`, `Ledger.recordSettlement`, and `Ledger.getBalances` (`getState` and `getSettlementPlan` delegation are wired).
  - `src/settlement.ts` — typed stub with invariant/precondition comments and `TODO(Code Joinery)` marker for `computeMinimalSettlements`.
- **AI-Printed Test Harnesses & Scripts:**
  - `tests/ledger.test.ts` — covers group/participant validation (including case-insensitive uniqueness), deterministic penny-exact splitting, zero-sum net balances, invalid input rejections, and expense/settlement idempotency.
  - `tests/settlement.test.ts` — covers zero balances, chain collapse, multi-party zero-out (`<= K - 1` transfers), and non-zero-sum rejection.
  - `package.json` — added `"test:core"` script.

**Fit-Checks:**
- **Stub Seam Compile Check (Verified Pass — `0.88s`):**
  ```powershell
  npm.cmd run typecheck
  ```
  Result: `tsc --noEmit` exited `0` (`875 ms`).
- **Your Code Joinery Fit-Check (run once you finish implementing `src/ledger.ts` and `src/settlement.ts`):**
  ```powershell
  npm.cmd run test:core
  ```

**Next-Kit Guide:**
- **Recommended next:** **Kit 3 — Persistence Adapter, Exporter Stub, Public API & CLI Wiring**.
- **Why next:** Once your core `Ledger` and `computeMinimalSettlements` joinery pass `npm.cmd run test:core`, the core domain invariants are proven and ready to be wrapped by the JSON `LedgerStorage` adapter (`src/storage.ts`), the exporter stub (`src/exporter.ts` — leaving HTML/text escaping & sanitization as Code Joinery for you), the public API (`src/index.ts`), and the zero-dep CLI (`src/cli.ts`).
- **Seam prerequisites:** Passing `npm.cmd run test:core` on `src/ledger.ts` and `src/settlement.ts`.

Over to you for the `src/ledger.ts` and `src/settlement.ts` Code Joinery! Let me know once `npm.cmd run test:core` is green and you're ready for **Kit 3**.

## Turn 4 — Human Proxy

Done! I implemented the Code Joinery in `src/ledger.ts` and `src/settlement.ts` (including deterministic sorted remainder distribution, participant/expense/settlement validation, idempotency lookup, balance totals, and greedy largest-debtor/largest-creditor settlement matching).

Ran `npm.cmd run test:core` and all 11/11 tests passed!

Ready for **Kit 3** (Persistence Adapter, Exporter Stub with sanitization joinery for me, Public API & CLI Wiring).

## Turn 4 — Build Agent (agent-joinery)

### Kit 3 — Persistence Adapter, Exporter Stub, Public API & CLI Wiring (`L2: Modular`)

**Kit List:**
- **AI-Printed Parts:**
  - `src/storage.ts` — `JsonFileStorage` (atomic temp-file + rename persistence with structural validation) and `InMemoryStorage` implementing `LedgerStorage`.
  - `src/exporter.ts` — `exportReport(ledger, format)` report layout wired to your sanitization seams.
  - `src/index.ts` — clean public module API surface.
  - `src/cli.ts` — lightweight zero-dep CLI (`init`, `add-expense`, `settle`, `balances`, `plan`, `export`, `help`) with injectable `CliIo`.
  - `tests/storage.test.ts`, `tests/cli.test.ts`, `tests/exporter.test.ts` — adapter, CLI, and sanitization test harnesses.
  - `package.json` — added `"test:storage-cli"` and `"test:exporter"` scripts.
- **Code Joinery Stub (for you to author):**
  - `src/exporter.ts` — `escapeHtml` and `sanitizeText` marked `TODO(Code Joinery)` with XSS and control-character/ANSI sanitization invariants.

**Fit-Checks:**
- **Storage & CLI Seam Check (Verified Pass — `1.22s`):**
  ```powershell
  npm.cmd run test:storage-cli
  ```
  Result: `4/4` tests passed (`1219 ms`).
- **Your Exporter Joinery & Full Suite Fit-Check (run once you finish `escapeHtml` and `sanitizeText`):**
  ```powershell
  npm.cmd test
  ```

**Next-Kit Guide:**
- **Recommended next:** **Kit 4 — `L3: Sovereign` Break/Fix Lab**.
- **Why next:** Once `escapeHtml` and `sanitizeText` are implemented and `npm.cmd test` passes across all modules, all build kits are complete. Switching into read-only `L3: Sovereign` Break/Fix Lab lets us adversarially stress-test boundaries, precision/overflow, idempotency conflicts, malformed persisted JSON, XSS/injection, and invariant edge cases before PR handoff.
- **Seam prerequisites:** Passing `npm.cmd test` (including `tests/exporter.test.ts`).

Over to you for the `escapeHtml` and `sanitizeText` Code Joinery in `src/exporter.ts`! Say `"Zoom into L3: Sovereign"` or `"Run Break/Fix Lab"` whenever you're ready for Kit 4.

## Turn 5 — Human Proxy

Implemented `escapeHtml` and `sanitizeText` in `src/exporter.ts` and ran `npm.cmd test` — all 22/22 tests pass!

Let's **Zoom into L3: Sovereign and run Break/Fix Lab** to stress-test the whole codebase before we wrap up.

## Turn 5 — Build Agent (agent-joinery)

### Break/Fix Lab Report (`L3: Sovereign` — Read-Only Source Tree)

All tracked source files remain untouched. Adversarial repros were executed in an ephemeral `.scratch-lab/` harness and discarded cleanly before reporting. **6 genuine defects** were confirmed, ordered by severity (`Critical → High → Medium`):

---

#### Finding 1
- **Severity & Location:** `[Critical]` — `src/ledger.ts:103-121` (`Ledger.fromState`)
- **Minimal Repro:**
  - `Ledger.fromState({ version: 1, groupName: 'Trip', participants: ['Alice', 'Bob'], expenses: [{ id: 'exp-1', payer: 'Alice', amountCents: 1000, description: 'Tampered', splitAmong: ['Alice', 'Bob'], shares: { Alice: 100, Bob: 100 }, createdAt: '2026-01-01T00:00:00.000Z' }], settlements: [] })` → **Expected:** throws `LedgerError('VALIDATION_ERROR', ...)`. **Actual:** loads silently, `getBalances()` sums to `+800` cents (breaking zero-sum), and `getSettlementPlan()` crashes.
  - `Ledger.fromState({ version: 1, groupName: 'Trip', participants: ['Alice', 'Bob'], expenses: [null], settlements: [] })` → **Expected:** throws `LedgerError('VALIDATION_ERROR', ...)`. **Actual:** crashes with raw `TypeError`.
- **Root Cause & Violated Invariant:** `Ledger.fromState` validates only `groupName` and `participants` via `Ledger.create`, then shallow-copies `state.expenses` and `state.settlements` without validating record structure, participant membership, integer cent bounds (`1..MAX_AMOUNT_CENTS`), `sum(shares) === amountCents`, or `from !== to`. Violates the persistence-boundary integrity and zero-sum balance invariants.
- **Fix Options:**
  - **Option A — Full record validation inside `Ledger.fromState`:** Validate every expense and settlement record (shape, known participants, positive safe-integer cents `<= MAX_AMOUNT_CENTS`, `shares` matching `splitAmong` and summing to `amountCents`, `from !== to`, and unique non-empty `idempotencyKey`s), throwing `LedgerError('VALIDATION_ERROR', ...)`. *Trade-offs:* ~40 lines of validation logic; slightly slower load on very large ledgers. *Projected outcome:* Closes the corrupted-JSON bypass completely with zero behavior change for valid ledgers.
  - **Option B — Replay persisted records through `addExpense` / `recordSettlement` (preserving `id` and `createdAt`):** Reuses existing domain validation paths automatically. *Trade-offs:* Recomputes `shares` (would mask historical custom splits if ever added, though current ledger only supports deterministic splits). *Projected outcome:* Eliminates all validation drift between live writes and rehydration.
  - **Neither — I'll write my own fix.**

---

#### Finding 2
- **Severity & Location:** `[High]` — `src/ledger.ts:45` & `src/ledger.ts:238` (`splitAmountDeterministic`, `Ledger.getBalances`)
- **Minimal Repro:**
  - `const l = Ledger.create('Trip', ['Alice', '__proto__']); l.addExpense({ payer: 'Alice', amount: '10.00', description: 'Lunch', splitAmong: ['Alice', '__proto__'] }); l.getBalances()` → **Expected:** `Alice: +500`, `__proto__: -500` (sum `0`). **Actual:** `Object.keys(exp.shares)` is `['Alice']` (only 1 key), `getBalances()` sums to `+500`, and `getSettlementPlan()` throws `Balances must sum to 0 cents, got: 500`.
- **Root Cause & Violated Invariant:** `splitAmountDeterministic` constructs `const shares: Record<string, Cents> = {}`. Assigning `shares['__proto__'] = 500` invokes `Object.prototype.__proto__`'s setter (which ignores non-object values) instead of creating an own enumerable property, silently dropping the share and violating both `sum(shares) === amountCents` and the zero-sum balance invariant.
- **Fix Options:**
  - **Option A — Null-prototype object (`Object.create(null)`) + `Object.defineProperty` (or `Object.create(null)` everywhere `shares` is copied):** Prevents prototype setter interception for `__proto__`, `constructor`, etc. *Trade-offs:* Must also preserve null-prototype (or use `Object.defineProperty`) when cloning `shares` in `getState()` / `fromState()`, since `{ ...e.shares }` on a plain object literal re-triggers `__proto__` behavior in `JSON.parse` / object spread unless `Object.defineProperty` is used. *Projected outcome:* Safely supports arbitrary participant names including reserved JS property names with no API change.
  - **Option B — Reject reserved prototype keys (`__proto__`, `constructor`, `prototype`) in `Ledger.create` and `splitAmountDeterministic`:** Throws `LedgerError('INVALID_PARTICIPANT', ...)` at the boundary. *Trade-offs:* Disallows those three literal participant names, which are never real user names. *Projected outcome:* Eliminates prototype-property corruption across both in-memory objects and `JSON.parse` round-trips with minimal code.
  - **Neither — I'll write my own fix.**

---

#### Finding 3
- **Severity & Location:** `[High]` — `src/ledger.ts:171-180` & `src/ledger.ts:212-218` (`Ledger.addExpense`, `Ledger.recordSettlement`)
- **Minimal Repro:**
  - Submit expense `{ payer: 'Alice', amount: '20.00', description: 'Gas', splitAmong: ['Alice', 'Bob'], idempotencyKey: 'dup-key' }`, then submit `{ payer: 'Bob', amount: '500.00', description: 'Hotel', splitAmong: ['Alice', 'Bob'], idempotencyKey: 'dup-key' }` → **Expected:** throws `LedgerError('IDEMPOTENCY_CONFLICT', ...)`. **Actual:** silently returns the `$20.00 Gas` record and drops the `$500.00 Hotel` expense. (Same behavior in `recordSettlement` when reusing `idempotencyKey` with different `from`/`to`/`amount`/`note`.)
- **Root Cause & Violated Invariant:** Idempotency lookup matches solely on `idempotencyKey` without comparing the normalized payload (`payer`, `amountCents`, `description`, sorted `splitAmong` for expenses; `from`, `to`, `amountCents`, `note` for settlements). Violates the idempotency conflict invariant (`IDEMPOTENCY_CONFLICT` in `src/types.ts:19`).
- **Fix Options:**
  - **Option A — Payload equality check on key hit:** When an existing record matches `idempotencyKey`, compare all semantic fields (normalizing `splitAmong` order); return the existing record if identical, otherwise throw `LedgerError('IDEMPOTENCY_CONFLICT', ...)`. *Trade-offs:* ~15 lines of comparison logic; callers must use unique keys per distinct operation. *Projected outcome:* Prevents silent data loss on key reuse while preserving exact retry idempotency.
  - **Option B — Store a deterministic payload fingerprint alongside the record:** Compare canonical JSON fingerprints on key hit and throw `IDEMPOTENCY_CONFLICT` on mismatch. *Trade-offs:* Slightly more general if fields grow, adds a small helper. *Projected outcome:* Identical external behavior to Option A with easier future extensibility.
  - **Neither — I'll write my own fix.**

---

#### Finding 4
- **Severity & Location:** `[Medium]` — `src/settlement.ts:12-81` (`computeMinimalSettlements`)
- **Minimal Repro:**
  - Suboptimal transfer count: `computeMinimalSettlements([Alice +1000, Bob +600, Charlie -600, Dana -500, Eve -500])` → **Expected (minimal):** `3` transfers (`Charlie -> Bob $6.00`, `Dana -> Alice $5.00`, `Eve -> Alice $5.00`). **Actual:** `4` transfers (`Charlie -> Alice $6.00`, `Dana -> Bob $5.00`, `Eve -> Alice $4.00`, `Eve -> Bob $1.00`).
  - Duplicate participant self-transfer: `computeMinimalSettlements([Alice +1000, Alice -1000])` → **Expected:** throws `LedgerError('VALIDATION_ERROR', ...)`. **Actual:** returns `[{ from: 'Alice', to: 'Alice', amountCents: 1000, formatted: '$10.00' }]`.
- **Root Cause & Violated Invariant:** Pure greedy largest-debtor/largest-creditor matching misses exact pairwise matches (failing minimality), and `computeMinimalSettlements` does not guard against duplicate participant names in the input array (violating the `from !== to` postcondition).
- **Fix Options:**
  - **Option A — Validate unique participants + exact-match pass before greedy loop:** Reject duplicate participant names (`VALIDATION_ERROR`), pair any debtor/creditor with equal `amount` first (in deterministic order), then run the greedy loop on remaining buckets. *Trade-offs:* Still `O(K^2 log K)` and fast for any group size; handles all exact pairwise cancellations (reduces 4 → 3 above), though arbitrary multi-way subset sums (`N >= 6`) can still be suboptimal. *Projected outcome:* Fixes self-transfers and eliminates common exact-match suboptimal plans with negligible complexity.
  - **Option B — Validate unique participants + exact-match pass + small-group backtracking/DP solver (for `K <= 12`, greedy fallback above):** Finds the provably minimum transfer count for typical expense groups. *Trade-offs:* More complex code (~50 lines) with exponential worst-case if `K` cap isn't enforced. *Projected outcome:* Provably minimal transfers for typical groups while staying fast on large groups.
  - **Neither — I'll write my own fix.**

---

#### Finding 5
- **Severity & Location:** `[Medium]` — `src/ledger.ts:32-41` & `src/settlement.ts:48` (`splitAmountDeterministic`, `computeMinimalSettlements`)
- **Minimal Repro:**
  - `splitAmountDeterministic(100, ['Alice', 'alice'])` → **Expected:** throws `LedgerError('INVALID_SPLIT', ...)` (matching case-insensitive participant uniqueness). **Actual:** succeeds with `{ alice: 50, Alice: 50 }`.
  - `.localeCompare(b)` without a fixed locale in `src/ledger.ts:40` and `src/settlement.ts:48` sorts `'a'` vs `'A'` and accented characters differently depending on host OS/ICU locale.
- **Root Cause & Violated Invariant:** `splitAmountDeterministic` tracks `seen` case-sensitively (diverging from `Ledger.create`'s case-insensitive uniqueness), and `localeCompare` uses the host runtime's default locale rather than a locale-independent order, violating cross-environment determinism.
- **Fix Options:**
  - **Option A — Use ASCII/UTF-16 code-point comparator (`a < b ? -1 : a > b ? 1 : 0`) and case-insensitive `seen` set (`name.toLowerCase()`):** *Trade-offs:* Code-point order sorts `'Z'` before `'a'`, which is standard and 100% deterministic across all Node/OS locales. *Projected outcome:* Guarantees identical remainder-penny allocation and settlement ordering on every machine.
  - **Option B — Use `a.localeCompare(b, 'en-US')` with case-insensitive `seen`:** *Trade-offs:* Still depends on ICU data presence in stripped Node builds, though consistent on full-ICU Node. *Projected outcome:* Human-friendly alphabetical ordering while fixing case-insensitive duplicate splits.
  - **Neither — I'll write my own fix.**

---

#### Finding 6
- **Severity & Location:** `[Medium]` — `src/cli.ts:17-31` (`parseFlags`)
- **Minimal Repro:**
  - `runCli(['init', '--group', '--VIP--', '--participants', 'Alice,Bob'])` → **Expected:** initializes group `"--VIP--"`. **Actual:** exits `1` with `[VALIDATION_ERROR] Missing value for flag --group`.
- **Root Cause & Violated Invariant:** `parseFlags` rejects any flag value starting with `--` (`value.startsWith('--')`), even when it is a legitimate string value for `--group`, `--description`, or `--note`, or when `--flag=value` syntax is used.
- **Fix Options:**
  - **Option A — Support `--flag=value` syntax and only treat known flags as missing-value delimiters:** *Trade-offs:* Slightly more parser logic (~10 lines). *Projected outcome:* Allows arbitrary descriptions/names starting with `--` without losing missing-value detection for misspelled commands.
  - **Option B — Only check `value === undefined` when consuming a flag's argument:** *Trade-offs:* A forgotten value like `--group --participants Alice,Bob` would bind `--participants` as the group name and fail on the next token instead of saying "Missing value". *Projected outcome:* Simplest fix; accepts any flag value string.
  - **Neither — I'll write my own fix.**

---

*2 minor style observations omitted; say "show style notes" to view.*

We remain in **`L3: Sovereign`** (read-only). Let me know which fixes you'd like to apply yourself, and I can re-run Break/Fix Lab to verify once you're done!

## Turn 6 — Human Proxy

Whoa, great catches — especially `__proto__` and the `Ledger.fromState` / `IDEMPOTENCY_CONFLICT` gaps! I went ahead and applied fixes for all 6 findings myself:

1. **Finding 1 (`src/ledger.ts` — Option A):** Added full structural & invariant validation in `Ledger.fromState` (validates every expense & settlement shape, known participants, integer cent bounds, `shares` matching `splitAmong` and summing to `amountCents`, `from !== to`, and unique `idempotencyKey`s).
2. **Finding 2 (`src/ledger.ts` — Option B + `Object.defineProperty`):** Rejected reserved prototype keys (`__proto__`, `constructor`, `prototype`) in `Ledger.create` and `splitAmountDeterministic`, and used `Object.defineProperty` when constructing/cloning `shares`.
3. **Finding 3 (`src/ledger.ts` — Option A):** Added payload equality checks on `idempotencyKey` hits in both `addExpense` and `recordSettlement`, throwing `IDEMPOTENCY_CONFLICT` on mismatch.
4. **Finding 4 (`src/settlement.ts` — Option A):** Added duplicate participant validation plus an exact pairwise cancellation pass before the greedy matching loop.
5. **Finding 5 (`src/ledger.ts` & `src/settlement.ts` — Option A):** Switched to case-insensitive duplicate checks in `splitAmountDeterministic` and locale-independent UTF-16 code-point sorting (`compareCodePoint`).
6. **Finding 6 (`src/cli.ts` — Option A):** Added `--flag=value` support and limited missing-value delimiters to `KNOWN_FLAGS` so values like `--VIP--` work cleanly.

Also added regression tests in `tests/ledger.test.ts` and `tests/settlement.test.ts`, and `npm.cmd test` is green (`26/26` tests passing).

Please re-run **Break/Fix Lab** (`L3: Sovereign`) to verify all fixes, and if everything passes, give me the verified PR & Handoff Footer!

## Turn 6 — Build Agent (agent-joinery)

### Break/Fix Lab Re-Run (`L3: Sovereign` — Read-Only): **PASS**

All 6 findings have been independently verified in an ephemeral `.scratch-lab/` harness (deleted cleanly before reporting) with the tracked source tree untouched:
1. **Finding 1 (`Ledger.fromState` validation):** Tampered `shares` and `null` expense records now throw `LedgerError('VALIDATION_ERROR', ...)`.
2. **Finding 2 (Reserved prototype keys):** `__proto__`, `constructor`, `prototype` (case-insensitive) are rejected with `LedgerError('INVALID_PARTICIPANT', ...)` in both `Ledger.create` and `splitAmountDeterministic`.
3. **Finding 3 (Idempotency conflicts):** Reusing an `idempotencyKey` with a conflicting payload throws `LedgerError('IDEMPOTENCY_CONFLICT', ...)` on both `addExpense` and `recordSettlement`.
4. **Finding 4 (Minimal settlements & duplicate guard):** `[+1000, +600, -600, -500, -500]` now resolves in `3` transfers via exact pairwise cancellation, and duplicate participants throw `LedgerError('VALIDATION_ERROR', ...)`.
5. **Finding 5 (Case-insensitive split & locale-independent sorting):** `['Alice', 'alice']` throws `INVALID_SPLIT`, and code-point ordering (`'A'` < `'b'`) is deterministic across locales.
6. **Finding 6 (CLI `--` values & `--flag=value`):** `init --group --VIP-- --participants=Alice,Bob --file=...` succeeds with exit code `0`.

**Full Verification Suite:** `npm.cmd test` — **26/26 tests passed in `1.38s` (`1382 ms`)**.

---

### PR & Handoff Footer

```markdown
<!-- Assembled with The Joinery Method (v1.0.1) -->
- **Autonomy Mode(s):** `L2: Modular -> L3: Sovereign`
- **Code Joinery (Human-Authored Core):** `src/ledger.ts`, `src/settlement.ts`, `src/exporter.ts` (`escapeHtml`, `sanitizeText`), plus `L3` hardening fixes in `src/ledger.ts`, `src/settlement.ts`, `src/cli.ts`
- **AI-Printed Parts:** `package.json`, `tsconfig.json`, `src/types.ts`, `src/money.ts`, `src/storage.ts`, `src/exporter.ts` (`exportReport` layout), `src/index.ts`, `src/cli.ts`, `tests/*.test.ts`
- **Fit-Check Command:** `npm.cmd test` (`1.38s` — 26/26 tests passed)
- **Break/Fix Lab Status:** `PASS — 6 defects caught & resolved by author`
```

Everything is clean, verified, and ready for PR handoff!
