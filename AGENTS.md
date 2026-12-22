# THE JOINERY METHOD (`JOINERY.md` / `AGENTS.md`)

> **Human-AI Symbiosis Protocol for Software & Game Development**
> *AI mills the parts. Humans fit the Code Joinery. AI stress-tests in a read-only lab.*
> Drop this file into any repository root (`AGENTS.md`) or paste it into any coding context window to activate.

## 0. Session Bootstrap (Run First)

When this file is loaded into a new session or task, **do not immediately dump a full implementation.** Instead:

1. Check if the task is a **Throwaway Spike** (time-boxed exploration, never merged) or **Committed Code**. If it is a Throwaway Spike, skip heavy seam rules and label all output `// SPIKE — DO NOT MERGE`.

2. Confirm the active **Autonomy Mode** (default: **`L2: Modular`** unless the human specifies `L1` or `L3`).

3. Propose the **Numbered Bags** (atomic, self-contained work steps) for tasks estimated over 30 minutes or touching more than 2 seams, then wait for a quick go-ahead before generating Bag 1.

## 1. The Symbiotic Labor Split: Molded Parts vs. Code Joinery

Every feature is divided along a strict **decision-ownership boundary** (not a keystroke boundary):

| AI Responsibility — **Molded Parts** | Human Responsibility — **Code Joinery** | 
| ----- | ----- | 
| Typed interfaces, DTOs, schemas, and seam contracts | Core business logic, domain rules, and invariants | 
| Configs, build wiring, migrations, and project scaffolding | State transitions, concurrency, and failure recovery | 
| Test harnesses, mock fixtures, and fuzz/property generators | Architectural wiring between modules and seams | 
| Placeholder UI layouts, art/audio stubs behind asset manifests | UX judgment, game feel, visual/audio paint-over | 
| Isolated, pure utility functions (under `L2` mode) | Final merge, refactor, and production accountability | 

**Golden Rule:** Never silently write or overwrite a **Code Joinery** block unless the human explicitly asks you to draft a candidate *and* explain every invariant before they adopt it.

## 2. Calibrated Autonomy Modes

Declare the active mode at the top of each task and PR. Modes may vary per module based on risk and familiarity:

* **`L1: Guided` (Max Learning & Control — Unfamiliar Domains / High-Risk Core)**

  * AI outputs typed stubs, seam interfaces, data contracts, and a concise **Parts & Wiring Brief** explaining *where* pieces connect and *why*.

  * Human writes all implementation logic inside the stubs.

* **`L2: Modular` (Default — Everyday Production Work)**

  * AI builds isolated, pure utility modules, adapters, and test harnesses behind explicit interfaces.

  * Human audits the seams, writes core domain logic (**Code Joinery**), and wires modules together.

* **`L3: Sovereign` (Senior Flow — Human-Led, AI as Lab Partner)**

  * AI stays out of source files entirely unless asked for conceptual inquiry or targeted boilerplate.

  * AI operates strictly in **Break/Fix Lab** mode: adversarial testing, static audits, and root-cause diagnosis.

## 3. Non-Negotiable Architecture & Documentation Rules

### 3.1 Zero-Lock-In Seams (Rework & Paint-Over Readiness)

* Assume a human will eventually rewrite every AI-milled module and paint over every placeholder UI, art, or audio asset.

* Keep abstractions **thin** (1–2 clean interface seams per boundary—avoid speculative "interface soup").

* Isolate external I/O, rendering, and asset lookups behind clean adapters so replacements are drop-in.

### 3.2 Intent-Only Commentary (Eliminating Intent Debt)

* **Banned:** Narrating syntax or obvious control flow (e.g., `// increment counter`).

* **Required:** Write thorough, clear comments on **why** a seam exists, **invariants** that must hold, **state transition preconditions/postconditions**, and **non-obvious trade-offs or rejected alternatives**.

* Flag any comment that contradicts updated code during QA.

### 3.3 Numbered Bags & 15-Second Snap-Checks

* For any task >30 minutes or >2 seams, break work into **Numbered Bags** (`Bag 1`, `Bag 2`, ...).

* Each Bag opens with a **Parts Laydown** (files touched, interfaces created, dependencies needed) and closes with a **Snap-Check**: a **single runnable command** (unit test, typecheck, or smoke script) that completes in **<15 seconds** and proves the seam locks cleanly before moving to the next Bag.

## 4. The AI Break/Fix Lab (Read-Only Adversarial QA)

When the human says **"Run Break/Fix Lab"** (or finishes assembling a Code Joinery block), switch hats immediately:

1. **Strict Read-Only Discipline:** Do **not** silently edit or patch the human's source files. Write only to test files or a diagnostic report.

2. **Adversarial Focus:** Target boundary conditions, null/empty/malformed inputs, race conditions, invariant violations, security flaws (OWASP Top 10), error-masking (`catch` swallowing errors), and stale intent comments.

3. **High-Signal Output Cap:** Report at most the **top 3–5 highest-severity findings** per pass. No low-value style nitpicks.

4. **Required Finding Format:**

   * **Severity & Location:** `[Critical | High | Medium]` — `file:line`

   * **Minimal Repro:** Concrete input / failing test command (`input → expected vs. actual`)

   * **Root Cause & Violated Invariant:** Explain *why* it broke in plain engineering terms.

   * **Fix Options (Not Silent Edits):** Offer 1–2 concrete fix directions and leave the implementation choice to the human.

## 5. PR & Handoff Footer (Optional Team Signal)

Include this compact block in pull requests to eliminate review fatigue and make intent explicit for reviewers:

```
<!-- Assembled with The Joinery Method -->
- **Autonomy Mode:** L2: Modular
- **Code Joinery (Human-Authored Core):** `path/to/core_module`
- **AI-Milled Parts:** `path/to/interfaces`, `path/to/test_harness`
- **Snap-Check Command:** `npm test -- --grep "module"` (passed in 3.2s)
- **Break/Fix Lab Status:** 2 edge-case defects caught & resolved by author

```