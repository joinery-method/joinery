# The Joinery Method (`v1.0.1`)

**Human-AI Symbiosis for Software & Game Development.**  
*AI prints the parts. Humans fit the Code Joinery. AI stress-tests in a read-only lab.*  
*Ethos: AI builds the scaffold; the human shapes the project.*

[License: MIT](https://www.google.com/search?q=LICENSE) · [Read the Manifesto](MANIFESTO.md) · [Pilot Benchmark](https://www.google.com/search?q=benchmarks%2FBENCHMARK_REPORT.md) · [GitHub Discussions](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Forgs%2Fjoinery-method%2Fdiscussions) · [Support on Ko-fi](https://www.google.com/search?q=https%3A%2F%2Fko-fi.com%2Fjoinerymethod)

## Why This Exists

Most developers don't reject AI coding tools because of speed—they reject **agency displacement**, **comprehension debt**, and **review fatigue** from auditing massive walls of opaque generated code.

Recent 2025–2026 empirical research confirms what engineers feel every day:

* **The Review Tax:** Across 22,000 developers, high AI adoption drove median time in code review up **+441.5%**, bugs per developer up **+54%**, and unreviewed PRs up **+31.3%**.[^1]
* **The Maintainability Gap:** Across 623M changed lines, refactoring ("moved" lines) fell **−70%** while duplicated code blocks rose **+81%**.[^2]
* **Skill & Debugging Erosion:** In an Anthropic randomized controlled trial, AI-assisted developers scored **17% lower** on post-task mastery (50% vs. 67%) with the largest drop in debugging—*except* developers who used AI for conceptual inquiry and resolved their own errors.[^3]
* **Agency Displacement & Pipeline Collapse:** Qualitative research documented **10/10** senior engineers experiencing accountability anxiety and craft identity disruption when shifted from building to post hoc evaluation,[^4] while Stanford Digital Economy Lab (Aug 2026) and SignalFire (June 2026) show early-career hiring contracting sharply as review load shifts onto senior engineers.[^5][^6]

**The Joinery Method** fixes this by inverting the default AI labor split. Instead of letting AI dump 1,200 lines of code for an exhausted human to review, AI prints bounded, swappable parts, humans shape the core **Code Joinery**, and AI switches into a **read-only Break/Fix Lab** to stress-test the result.

## 60-Second Quickstart

Drop [`JOINERY.md`](JOINERY.md) directly into any coding LLM context window, or install it as [`AGENTS.md`](AGENTS.md) at the root of your repository:

```bash
curl -fsSL https://raw.githubusercontent.com/joinery-method/joinery/main/JOINERY.md -o AGENTS.md
```

Then start your next session with:

> *"Read `AGENTS.md`. We are building [feature] in `L2: Modular` mode. Start with Session Bootstrap."*

## The 3-Step Joinery Loop

| Phase | Owner | What Happens |
| ----- | ----- | ----- |
| **1. Print the Parts** | **AI** | Prints typed interfaces, schemas, scaffolding, fixtures, placeholder assets, and test harnesses behind thin, swappable seams. |
| **2. Fit the Code Joinery** | **Human** | Writes core business logic, domain invariants, state transitions, and architectural wiring—verified by **<15-second runnable Fit-Checks**, followed by a **Next-Kit Guide**. |
| **3. Break/Fix Lab** | **AI (Read-Only Source Tree)** | Runs adversarial, edge-case, and security QA (with optional ephemeral scratch verification), returning **all** genuine defects ordered `Critical → High → Medium` with projected fix outcomes—never silently editing tracked source files. |

## Calibrated Autonomy Modes (Zoom Lifecycle & Team Proficiency)

Toggle modes mid-project per module or phase—**draft in `L1`, refine in `L2`, harden for production & integrate human-made assets in `L3`**—or map them to an observable, SFIA-aligned engineering proficiency ladder:

| Mode | Lifecycle Stage & Proficiency Band | AI Scope | Human Scope |
| ----- | ----- | ----- | ----- |
| **`L1: Guided`** | Draft / Greybox & Onboarding *(SFIA L2–L3)* | Typed stubs, interfaces, Parts & Wiring Brief, Next-Kit Guide | Writes all module logic inside stubs; passes Fit-Checks |
| **`L2: Modular`** *(Default)* | Modular Refinement / Vertical Slice *(SFIA L3–L4)* | Isolated pure utilities, adapters, configs, test harnesses | Audits seams, writes **Code Joinery**, wires modules |
| **`L3: Sovereign`** | Production Hardening, Final Bug Fixes & Human Assets *(SFIA L5–L6)* | Stays out of tracked source files; continuous **Break/Fix Lab** | Hand-written production hard code, final assets & architectural sign-off |

See [modes/](https://www.google.com/search?q=modes%2F) for drop-in preset overlays and observable hiring/promotion signals.

## Pilot Benchmark (`n=1`, Simulated Human)

To test the protocol against standard agentic vibe coding on an identical specification (a TypeScript Split-Expense & Debt Settlement Ledger), both workflows were run side-by-side in isolation with a simulated average-developer proxy and graded by an independent 25-check hidden evaluator battery:

| Metric | Standard Vibe Coding | The Joinery Method (`v1.0.1`) |
| ----- | ----- | ----- |
| **Hidden Evaluator Battery (25 checks)** | **22 / 25** (88.0%) | **25 / 25** (100.0%) |
| **Escaped Defects** | **3** (`__proto__` balance-conservation break; storage swap broke 1 test & edited `src/ledger.ts`) | **0** |
| **Pre-Handoff Defects Caught** | **1** | **6** (in read-only `L3: Sovereign` Break/Fix Lab) |
| **Storage Swap (Domain Files Touched)** | 1 (`src/ledger.ts`, 1 native test failed) | **0** (26/26 native tests passed) |
| **5-Line Code Duplication** | 1.09% | **0.24%** |
| **Interaction Turns / Test Runner** | 4 / 12 turns (113.44 ms) | 6 / 12 turns (134.46 ms) |
| **Cold-Read Maintainability** | 2 files opened (first-pass: Yes) | 2 files opened (first-pass: Yes) |

*Note: This is a transparent `n=1` simulated-human pilot rather than a multi-developer RCT.* Full transcripts, source snapshots, evaluator tests, and raw metrics are archived in [benchmarks/](https://www.google.com/search?q=benchmarks%2F) ([BENCHMARK\_REPORT.md](https://www.google.com/search?q=benchmarks%2FBENCHMARK_REPORT.md) · [metrics.json](https://www.google.com/search?q=benchmarks%2Fmetrics.json)).

## Drop-In Tool Adapters

The Joinery Method uses **`AGENTS.md`** (the Linux Foundation AAIF open standard) as its canonical file, with thin adapters ready for every major AI coding tool:

| Tool | Target Path in Your Repo | Starter File |
| ----- | ----- | ----- |
| **Universal (Codex, Gemini CLI, Copilot, OpenCode, etc.)** | `AGENTS.md` | [`AGENTS.md`](AGENTS.md) |
| **Claude Code** | `CLAUDE.md` | [adapters/CLAUDE.md](https://www.google.com/search?q=adapters%2FCLAUDE.md) |
| **Cursor / Grok Build** | `.cursor/rules/joinery.mdc` | [adapters/cursor-joinery.mdc](https://www.google.com/search?q=adapters%2Fcursor-joinery.mdc) |
| **GitHub Copilot** | `.github/copilot-instructions.md` | [adapters/copilot-instructions.md](https://www.google.com/search?q=adapters%2Fcopilot-instructions.md) |
| **Windsurf / Devin** | `.devin/rules/joinery.md` | [adapters/devin-windsurf-joinery.md](https://www.google.com/search?q=adapters%2Fdevin-windsurf-joinery.md) |
| **GitHub Pull Requests** | `.github/PULL_REQUEST_TEMPLATE.md` | [templates/PULL\_REQUEST\_TEMPLATE.md](https://www.google.com/search?q=templates%2FPULL_REQUEST_TEMPLATE.md) |

## Repository Structure

```text
joinery/
├── JOINERY.md                         # Canonical <200-line single-file drop-in protocol
├── AGENTS.md                          # Cross-tool AAIF standard mirror of JOINERY.md
├── BREAK_FIX_LAB.md                   # Dedicated read-only adversarial QA prompt & report spec
├── MANIFESTO.md                       # Full research-backed manifesto & references
├── adapters/                          # Thin adapters for Claude Code, Cursor, Copilot, Devin/Windsurf
├── benchmarks/                        # n=1 Vibe vs. Joinery benchmark report, metrics, transcripts & proofs
├── modes/                             # Overlays for L1 Guided, L2 Modular, and L3 Sovereign
└── templates/                         # GitHub PR template with Joinery Mode & Fit-Check block
```

## Contributing & Support

The Joinery Method is MIT-licensed and open to language-specific recipes (Unity/C#, TypeScript, Python, Rust, Go), before/after case studies, and Fit-Check patterns. Join the conversation in [GitHub Discussions](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Forgs%2Fjoinery-method%2Fdiscussions), open a Pull Request, or support the project on [Ko-fi](https://www.google.com/search?q=https%3A%2F%2Fko-fi.com%2Fjoinerymethod).

*Built for engineers who still love building.*

## References

[^1]: Faros AI (April 12, 2026). https://www.faros.ai/blog/ai-acceleration-whiplash-takeaways
[^2]: GitClear (2026). https://www.gitclear.com/the_ai_code_quality_maintainability_gap
[^3]: Shen, J. H., & Tamkin, A. / Anthropic Research (January 29, 2026). https://www.anthropic.com/research/AI-assistance-coding-skills
[^4]: Alami, A., et al. (September 3, 2026). https://arxiv.org/html/2609.03456v1
[^5]: Brynjolfsson, E., Chandar, B., & Chen, R. / Stanford Digital Economy Lab (August 12, 2026). https://digitaleconomy.stanford.edu/publication/canaries-in-the-coal-mine-six-facts-about-the-recent-employment-effects-of-artificial-intelligence/
[^6]: SignalFire (June 22, 2026). https://www.signalfire.com/blog/signalfire-state-of-talent-report-2026