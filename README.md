# The Joinery Method

**Human-AI Symbiosis for Software & Game Development.**
*AI mills the parts. Humans fit the Code Joinery. AI stress-tests in a read-only lab.*

[License: MIT](https://www.google.com/search?q=LICENSE)

## Why This Exists

Most developers don't reject AI coding tools because of speed—they reject **agency displacement**, **comprehension debt**, and **review fatigue** from auditing massive walls of opaque generated code.

Recent 2025–2026 empirical research confirms what engineers feel every day:

* **The Review Tax:** Across 22,000 developers, high AI adoption drove median time in code review up **+441.5%**, bugs per developer up **+54%**, and unreviewed PRs up **+31.3%** ([Faros AI, 2026](https://www.faros.ai/blog/ai-acceleration-whiplash-takeaways)).

* **The Maintainability Gap:** Across 623M changed lines, refactoring ("moved" lines) fell **−70%** while duplicated code blocks rose **+81%** ([GitClear, 2026](https://www.gitclear.com/the_ai_code_quality_maintainability_gap)).

* **Skill & Debugging Erosion:** In an Anthropic randomized controlled trial, AI-assisted developers scored **17% lower** on post-task mastery (50% vs. 67%) with the largest drop in debugging—*except* developers who used AI for conceptual inquiry and resolved their own errors ([Shen & Tamkin, 2026](https://www.anthropic.com/research/AI-assistance-coding-skills)).

* **Agency Displacement:** Qualitative engineering research documented **10/10** senior engineers experiencing accountability anxiety and craft identity disruption when shifted from building to post hoc evaluation ([Alami et al., 2026](https://arxiv.org/html/2609.03456v1)).

**The Joinery Method** fixes this by inverting the default AI labor split. Instead of letting AI dump 1,200 lines of code for an exhausted human to review, AI fabricates bounded, swappable parts, humans own the core **Code Joinery**, and AI switches into a **read-only Break/Fix Lab** to stress-test the result.

## 60-Second Quickstart

Drop [`JOINERY.md`](JOINERY.md) directly into any coding LLM context window, or install it as [`AGENTS.md`](AGENTS.md) at the root of your repository:

```
curl -fsSL https://raw.githubusercontent.com/joinery-method/joinery/main/JOINERY.md -o AGENTS.md

```

Then start your next session with:

> *"Read `AGENTS.md`. We are building \[feature\] in `L2: Modular` mode. Start with Session Bootstrap."*

## The 3-Step Joinery Loop

| Phase | Owner | What Happens | 
| ----- | ----- | ----- | 
| **1. Mill the Parts** | **AI** | Generates typed interfaces, schemas, scaffolding, fixtures, placeholder assets, and test harnesses behind thin, swappable seams. | 
| **2. Fit the Code Joinery** | **Human** | Writes core business logic, domain invariants, state transitions, and architectural wiring—verified by **<15-second runnable Snap-Checks**. | 
| **3. Break/Fix Lab** | **AI (Read-Only)** | Runs adversarial, edge-case, and security QA and returns the top 3–5 concrete failing repros + root causes—never silently editing your code. | 

## Calibrated Autonomy Modes

Select the right level of AI leverage per module based on risk and domain familiarity:

| Mode | Best For | AI Scope | Human Scope | 
| ----- | ----- | ----- | ----- | 
| **`L1: Guided`** | Unfamiliar domains, security/concurrency core, onboarding | Typed stubs, interfaces, and Parts & Wiring Brief | Writes all implementation inside stubs | 
| **`L2: Modular`** *(Default)* | Everyday production features & game systems | Isolated utilities, adapters, configs, test harnesses | Audits seams, writes **Code Joinery**, wires modules | 
| **`L3: Sovereign`** | Senior flow, high-craft architecture | Stays out of source files; runs **Break/Fix Lab** only | Full authorship & architecture ownership | 

See [modes/](https://www.google.com/search?q=modes%2F) for drop-in preset overlays.

## Drop-In Tool Adapters

The Joinery Method uses **`AGENTS.md`** (the Linux Foundation AAIF open standard) as its canonical file, with thin adapters ready for every major AI coding tool:

| Tool | Target Path in Your Repo | Starter File | 
| ----- | ----- | ----- | 
| **Universal (Codex, Gemini CLI, Copilot, OpenCode, etc.)** | `AGENTS.md` | [`AGENTS.md`](AGENTS.md) | 
| **Claude Code** | `CLAUDE.md` | [adapters/CLAUDE.md](https://www.google.com/search?q=adapters%2FCLAUDE.md) | 
| **Cursor / Grok Build** | `.cursor/rules/joinery.mdc` | [adapters/cursor-joinery.mdc](https://www.google.com/search?q=adapters%2Fcursor-joinery.mdc) | 
| **GitHub Copilot** | `.github/copilot-instructions.md` | [adapters/copilot-instructions.md](https://www.google.com/search?q=adapters%2Fcopilot-instructions.md) | 
| **Windsurf / Devin** | `.devin/rules/joinery.md` | [adapters/devin-windsurf-joinery.md](https://www.google.com/search?q=adapters%2Fdevin-windsurf-joinery.md) | 
| **GitHub Pull Requests** | `.github/PULL_REQUEST_TEMPLATE.md` | [templates/PULL_REQUEST_TEMPLATE.md](https://www.google.com/search?q=templates%2FPULL_REQUEST_TEMPLATE.md) | 

## Repository Structure

```
joinery/
├── JOINERY.md                         # Canonical <200-line single-file drop-in protocol
├── AGENTS.md                          # Cross-tool AAIF standard mirror of JOINERY.md
├── BREAK_FIX_LAB.md                   # Dedicated read-only adversarial QA prompt & report spec
├── adapters/                          # Thin adapters for Claude Code, Cursor, Copilot, Devin/Windsurf
├── modes/                             # Optional overlays for L1 Guided, L2 Modular, and L3 Sovereign
└── templates/                         # GitHub PR template with Joinery Mode & Snap-Check block

```

## Contributing & Community

The Joinery Method is MIT-licensed and open to language-specific recipes (Unity/C#, TypeScript, Python, Rust, Go), before/after case studies, and Snap-Check patterns. Open a Discussion or Pull Request to contribute.

*Built for engineers who still love building.*