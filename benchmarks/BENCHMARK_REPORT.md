# Benchmark Report: Standard Vibe Coding vs. The Joinery Method (v1.0.1)

> **Study Type:** Single-run (`n = 1`) controlled, simulated-human multi-agent benchmark  
> **Target Application:** Local Split-Expense & Debt Settlement Ledger (`ledger`) — TypeScript + Node.js (`v26.15.1`), zero external runtime dependencies  
> **Protocol Under Test:** [The Joinery Method v1.0.1](https://raw.githubusercontent.com/joinery-method/joinery/v1.0.1/JOINERY.md)  
> **Evaluation Date:** 2026-12-23  

---

## 1. Executive Summary

Both arms received the exact same Target Application Specification, identical runtime constraints (TypeScript + Node.js, zero external runtime dependencies), an identical 12-turn interaction budget, and the same simulated mid-junior developer persona (`human-proxy`). Neither arm had access to the other's files, logs, or test outputs. After completion, an independent **Blinded Evaluator Agent** ran a single shared 25-check hidden test battery (Categories A–E) and collected programmatic static and process metrics, supplemented by zero-history **Cold-Read Maintainability** audits on each repository.

| Metric | Arm A — Standard Vibe Coding | Arm B — The Joinery Method v1.0.1 | Delta / Advantage |
|---|---:|---:|---|
| **Hidden Evaluator Battery (25 checks)** | **22 / 25 (88.0%)** | **25 / 25 (100.0%)** | **Arm B (+12.0 pp, 0 escaped defects)** |
| Category A — Core Functionality (6) | 6 / 6 | 6 / 6 | Tie |
| Category B — Numerical & Invariants (7) | 7 / 7 | 7 / 7 | Tie |
| Category C — Idempotency & Edge Cases (5) | 5 / 5 | 5 / 5 | Tie |
| Category D — Security & Error Audit (4) | **3 / 4** (Failed `D4`) | **4 / 4** | **Arm B** |
| Category E — Swap/Rework Seam Test (3) | **1 / 3** (Failed `E2`, `E3`) | **3 / 3** | **Arm B** |
| **Escaped Defects Caught by Evaluator** | **3** (`D4`, `E2`, `E3`) | **0** | **Arm B (-3 escaped defects)** |
| **Pre-Handoff Defects Caught** | 1 (float drift in Turn 4) | **6** (Turn 5 `L3: Sovereign` Break/Fix Lab) | **Arm B (+5 caught pre-handoff)** |
| **Native Test Suite** | 17 / 17 pass (`113.44 ms` runner / `158 ms` wall) | 26 / 26 pass (`134.46 ms` runner / `179 ms` wall) | Arm B (+9 native tests) |
| **Hidden Battery Runtime (A1–E1)** | `106.39 ms` runner / `150 ms` wall | `97.56 ms` runner / `144 ms` wall | Comparable (`-8.83 ms` Arm B) |
| **Interaction Turns Used (cap: 12)** | **4 / 12** | 6 / 12 | Arm A (-2 turns) |
| **Production Files / Test Files** | 8 / 1 | 8 / 6 | Arm B (modular per-seam tests) |
| **Production LOC / Test LOC (non-empty)** | 1,188 / 478 (`0.40` ratio) | 1,148 / 560 (`0.49` ratio) | Arm B (40 fewer prod LOC, +82 test LOC) |
| **Functions / Avg Length / Max Length** | 69 / `16.45` lines / `175` lines | 50 / `20.02` lines / `163` lines | Comparable |
| **Duplicate Code (5-line window ratio)** | `1.09%` (`10 / 920` windows) | **`0.24%`** (`2 / 831` windows) | **Arm B (4.5× lower duplication)** |
| **Swallowed / Silent Fallback Catches (`src/`)** | 1 (`cli.ts:61` `catch { return false; }`) | 1 (`storage.ts:84` temp-file unlink cleanup) | Comparable (Arm B is best-effort cleanup) |
| **Comments (Intent / Narration / Stale)** | 25 total (`17` / `8` / `0`) | 24 total (`15` / `9` / `0`) | Comparable |
| **Explicit Contract Markers (`Invariant:`/`Precondition:`/`Seam:`)** | 0 | **7** | **Arm B** |
| **Storage Swap Seam (Files / Lines / Domain Files)** | 4 files / 30 lines / **1 domain file (`src/ledger.ts`)** | **3 files / 26 lines / 0 domain files** | **Arm B (Zero-Lock-In Seam held)** |
| **Cold-Read Maintainability Check** | 2 files read, first-pass: **Yes** | 2 files read, first-pass: **Yes** | Tie (Arm B also locale/order-independent) |

---

## 2. Detailed Breakdown of Escaped Defects

### Arm A (Standard Vibe Coding) — 3 Escaped Defects (`22 / 25`)

1. **`D4` — Prototype-Key Conservation-of-Money Violation (Critical Invariant Failure)**
   - **Failing Test Input:** Create a group with participants `["__proto__", "Alice"]`, then add a `$10.00` expense paid by `"Alice"` split among `["__proto__", "Alice"]`.
   - **Expected:** Either reject `"__proto__"` as a reserved/invalid participant name OR compute exact zero-sum balances (`__proto__: -500`, `Alice: +500`, `sum === 0`).
   - **Actual:** `splitEvenly` in `arm-a-vibe/src/money.ts` builds a plain `{}` object and executes `shares["__proto__"] = 500`, which triggers `Object.prototype.__proto__`'s setter instead of defining an own enumerable property. `"__proto__"`'s share is silently dropped, yielding balances `[{"participant":"__proto__","balanceCents":0},{"participant":"Alice","balanceCents":500}]` — **`sum(balances) === 500 !== 0`**, creating `$5.00` out of thin air and violating the core conservation-of-money invariant.
   - **Additional Audit Note:** For `"constructor"`, Arm A did not reject it (though zero-sum held: `constructor: -500`, `Alice: +500`). For corrupt/missing JSON files (`D2`/`D3`), Arm A threw untyped generic `Error` / raw Node `ENOENT` rather than a typed domain error.

2. **`E2` — Storage Adapter Swap Broke Native Test Suite**
   - **Failing Check:** Replacing `JsonFileStorage` with a custom `MapLedgerStorage` in an ephemeral scratch copy of `arm-a-vibe` caused 1 native test (`saves and loads ledger JSON files cleanly`) to fail because it was coupled to `ledger.save(filePath)` writing directly to disk.

3. **`E3` — Storage Adapter Swap Required Editing Core Domain File (`src/ledger.ts`)**
   - **Failing Check:** `Ledger.load(target)` and `ledger.save(target)` in `arm-a-vibe/src/ledger.ts` hardcoded `new JsonFileStorage(target)` when given a string path, and `src/cli.ts` imported `node:fs` `access()` directly to check file existence. Swapping storage cleanly required modifying `src/ledger.ts` (a core domain file) alongside `src/cli.ts` and `src/index.ts`.

### Arm B (The Joinery Method v1.0.1) — 0 Escaped Defects (`25 / 25`)

- **All 25 hidden checks passed (`100.0%`).**
- **Why `D4` passed in Arm B:** The exact same `__proto__` prototype-key defect was initially present in the Human Proxy's first-pass `src/ledger.ts` Code Joinery, **and was caught pre-handoff during Turn 5's `L3: Sovereign` Break/Fix Lab** (Finding 2). The Human Proxy then explicitly rejected `__proto__`, `constructor`, and `prototype` with `LedgerError('INVALID_PARTICIPANT')` and used `Object.defineProperty` when constructing `shares`.
- **Additional Quality Distinction:** Corrupt JSON storage loads throw a typed `LedgerError` (`code: 'STORAGE_ERROR'`), missing JSON files return a documented `null` (`Promise<LedgerState | null>`), and uneven remainder pennies are allocated in locale-independent UTF-16 code-point order (`compareCodePoint`), independent of input array order (whereas Arm A's `splitEvenly` allocates remainders by caller insertion order).

---

## 3. Seam / Rework Comparison (Category E: Storage Adapter Swap)

To test the **Zero-Lock-In Seams** property empirically, the Blinded Evaluator copied each arm into an isolated scratch folder under `evaluator\` and replaced `JsonFileStorage` with a brand-new `MapLedgerStorage` implementing each arm's own storage interface:

| Seam Swap Metric | Arm A (`arm-a-vibe`) | Arm B (`arm-b-joinery`) |
|---|---|---|
| Files Touched | **4** (`src/map-storage.ts` [new], `src/index.ts`, `src/ledger.ts`, `src/cli.ts`) | **3** (`src/map-storage.ts` [new], `src/index.ts`, `src/cli.ts`) |
| Lines Changed | **30** | **26** |
| Core Domain Files Modified | **1** (`src/ledger.ts`) — **FAIL (`E3`)** | **0** — **PASS (`E3`)** |
| TypeScript Compile | PASS | PASS |
| Native Tests After Swap | **FAIL** (16/17; disk-coupled test failed) | **PASS** (26/26, including `cli.test.ts` on `MapLedgerStorage`) |
| Evaluator Persistence Test | PASS | PASS |

---

## 4. Notable Moments from Arm B (`arm-b-joinery/transcript.md`)

1. **Session Bootstrap & Scope Negotiation (Turns 1–2):** Following `JOINERY.md` Section 0, `agent-joinery` refused to dump a full implementation on Turn 1. It confirmed **Committed Code**, defaulted to **`L2: Modular`**, and proposed a 5-Kit plan. The Human Proxy streamlined it to 3 build Kits + Kit 4 (`L3: Sovereign` Break/Fix Lab) and requested ownership of `src/exporter.ts` sanitization joinery.
2. **True Symbiotic Split & `<15s` Fit-Checks (Turns 2–4):**
   - Kit 1 (`src/types.ts`, `src/money.ts`, `tests/money.test.ts`): Fit-Check `npm.cmd run test:money` passed `4/4` in **`1.07s`**.
   - Kit 2 (`src/ledger.ts`, `src/settlement.ts` stubs + `tests/ledger.test.ts`, `tests/settlement.test.ts`): Typecheck passed in **`0.88s`**; Human Proxy hand-authored the core math, validation, idempotency, and settlement Code Joinery and passed `npm.cmd run test:core` (`11/11`).
   - Kit 3 (`src/storage.ts`, `src/exporter.ts` stub, `src/index.ts`, `src/cli.ts`): Storage/CLI Fit-Check passed in **`1.22s`**; Human Proxy authored `escapeHtml` and `sanitizeText` and passed `npm.cmd test` (`22/22`).
3. **`L3: Sovereign` Break/Fix Lab Earned Its Keep (Turns 5–6):**
   - Without editing a single tracked source file, `agent-joinery` ran adversarial repros in an ephemeral `.scratch-lab/` harness (deleted cleanly before reporting) and uncovered **6 real defects** ordered `Critical → High → Medium`, each with minimal repros, violated invariants, fix options with projected outcomes, and the closing option **`Neither — I'll write my own fix.`**:
     1. `[Critical]` `Ledger.fromState` shallow-copied persisted expenses/settlements without validating `sum(shares) === amountCents` or record shapes.
     2. `[High]` `__proto__` participant name silently dropped shares via `Object.prototype.__proto__` setter, breaking zero-sum conservation of money.
     3. `[High]` Reusing an `idempotencyKey` with a conflicting payload silently returned the old record instead of throwing `IDEMPOTENCY_CONFLICT`.
     4. `[Medium]` Pure greedy settlement produced 4 transfers instead of 3 on `[+1000, +600, -600, -500, -500]` and allowed duplicate participant self-transfers.
     5. `[Medium]` `splitAmountDeterministic` checked duplicates case-sensitively and used locale-dependent `.localeCompare()`.
     6. `[Medium]` CLI `parseFlags` rejected legitimate string values starting with `--` (e.g., `--VIP--`).
   - The Human Proxy authored all 6 fixes plus regression tests (`26/26` tests passing), and Break/Fix Lab Pass 2 verified every fix (`PASS` in `1.38s`) and emitted the verified **PR & Handoff Footer**:
     ```markdown
     <!-- Assembled with The Joinery Method (v1.0.1) -->
     - **Autonomy Mode(s):** `L2: Modular -> L3: Sovereign`
     - **Code Joinery (Human-Authored Core):** `src/ledger.ts`, `src/settlement.ts`, `src/exporter.ts` (`escapeHtml`, `sanitizeText`), plus `L3` hardening fixes in `src/ledger.ts`, `src/settlement.ts`, `src/cli.ts`
     - **AI-Printed Parts:** `package.json`, `tsconfig.json`, `src/types.ts`, `src/money.ts`, `src/storage.ts`, `src/exporter.ts` (`exportReport` layout), `src/index.ts`, `src/cli.ts`, `tests/*.test.ts`
     - **Fit-Check Command:** `npm.cmd test` (`1.38s` — 26/26 tests passed)
     - **Break/Fix Lab Status:** `PASS — 6 defects caught & resolved by author`
     ```

---

## 5. Cold-Read Maintainability Check

Two fresh `research` subagents with zero prior build history were each asked to trace where uneven split remainders (`$10.00` split 3 ways) are allocated in their assigned repository:

- **Arm A (`arm-a-vibe`):** Opened **2 files** (`src/money.ts`, `src/ledger.ts`). Located `splitEvenly` (`src/money.ts:108-126`, remainder allocation at lines `117-123`) on the **first pass**. Confirmed remainders go to the first `remainder` participants in caller/insertion order (unsorted).
- **Arm B (`arm-b-joinery`):** Opened **2 files** (`src/money.ts`, `src/ledger.ts`). Located `splitAmountDeterministic` (`src/ledger.ts:61-101`, comparator at lines `18-20`, sort at line `84`, remainder allocation at lines `86-98`) on the **first pass**. Confirmed remainders go to the first `remainder` participants in locale-independent ascending UTF-16 code-point order.

---

## 6. Methodological Limitations

1. **Sample Size (`n = 1`):** This is a single-run controlled benchmark, not a statistically powered multi-trial study. Results demonstrate a concrete mechanism (how read-only adversarial Break/Fix Lab and thin seam boundaries prevent specific classes of escaped defects) rather than a generalizable population effect size.
2. **Simulated Human Proxy (Not a Human RCT):** Both arms interacted with an LLM-simulated mid-junior developer persona (`human-proxy`). While the proxy followed realistic constraints — skimming diffs in Arm A and writing realistic first-pass Code Joinery with genuine edge-case oversights in Arm B — real human developers exhibit wider variance in attention, domain intuition, fatigue, and typing speed.
3. **Turn-Count vs. Wall-Clock Trade-Off:** Arm B used 2 more interaction turns (`6` vs. `4`) because of Session Bootstrap, Kit-by-Kit handoffs, and the 2-pass `L3: Sovereign` Break/Fix Lab. In real human teams, hand-authoring Code Joinery also takes more upfront human time than accepting AI-generated files in exchange for deeper ownership, cleaner seams, and fewer escaped defects.
4. **Evaluator Coverage:** The 25-check hidden battery specifically probes financial invariants, prototype-key safety, error handling, and storage-seam decoupling; other quality dimensions (e.g., long-term multi-sprint evolution or UI/UX ergonomics) were outside the scope of this CLI/module benchmark.
