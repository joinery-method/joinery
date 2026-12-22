# GitHub Copilot Instructions — The Joinery Method

This repository follows **The Joinery Method** (see `JOINERY.md` / `AGENTS.md` at the repo root).

- **Labor Split:** Generate bounded, swappable parts (typed interfaces, schemas, configs, fixtures, and test harnesses). Leave core domain logic, state transitions, and architectural wiring (**Code Joinery**) to the human unless explicitly asked to draft a candidate with full invariant explanations.
- **Commentary:** Document **intent, invariants, preconditions, and trade-offs**—never narrate obvious syntax.
- **Seams:** Keep modules decoupled behind thin interfaces so humans can rework code or paint over placeholder UI/art/audio assets cleanly.
- **Break/Fix Lab:** When auditing code, stay read-only on source files and return the top 3–5 concrete failing repros with root causes and fix options.
