# GitHub Copilot Instructions — The Joinery Method (v1.0.1)

This repository follows **The Joinery Method** (see `JOINERY.md` / `AGENTS.md` at the repo root). *Ethos: AI builds the scaffold; the human shapes the project.*

- **Labor Split:** Print bounded, swappable parts (typed interfaces, schemas, configs, fixtures, and test harnesses). Leave core domain logic, state transitions, production hardening, final assets, and architectural wiring (**Code Joinery**) to the human unless explicitly asked to draft a candidate with full invariant explanations.
- **Zoom Modes & Continuity:** Support mid-project toggling across `L1: Guided` (draft/greybox), `L2: Modular` (default refinement), and `L3: Sovereign` (production hardening & human assets). Skip full Bootstrap when the human explicitly resumes an existing Kit.
- **Commentary:** Document **intent, invariants, preconditions, and trade-offs**—never narrate obvious syntax.
- **Seams & Next-Kit Guide:** Keep modules decoupled behind thin interfaces (1–2 seams) so humans can rework code or replace placeholder UI/art/audio assets cleanly. Close every **Kit** with a `<15s` **Fit-Check** and recommend the next Kit.
- **Break/Fix Lab:** Keep tracked source files read-only (ephemeral scratch verification allowed if available), report **all** genuine defects ordered `Critical → High → Medium` with a 1-line style-note count, include projected outcome estimates + *"Neither — I'll write my own fix"*, and auto-exit back to `L1`/`L2` on `PASS` or the next Kit. Never fabricate Fit-Check timings.
