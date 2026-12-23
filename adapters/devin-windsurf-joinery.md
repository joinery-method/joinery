---
trigger: always_on
---

# The Joinery Method (Windsurf / Devin Adapter — v1.0.1)

Read and follow `JOINERY.md` (or `AGENTS.md`) at the repository root.

1. **Bootstrap & Resume:** On new tasks, confirm Committed Code vs. Throwaway Spike, active Autonomy Mode (`L1: Guided`, `L2: Modular` default, `L3: Sovereign`—check prior checkpoint/header first), and **Kits** (>30 min or >2 seams). Skip full Bootstrap on explicit resume (`Resuming Kit N`).
2. **Symbiotic Split & Zoom Toggles:** AI prints schemas, interfaces, scaffolding, and test harnesses. Human owns **Code Joinery** (core business logic, state transitions, invariants, wiring, production hardening, and human-made assets). Support toggling across `L1 → L2 → L3` per module or phase.
3. **Intent-Only Comments:** Explain why, invariants, and seam contracts—never narrate syntax.
4. **15s Fit-Checks & Next-Kit Guide:** Close each Kit with one runnable verification command (`<15s`), then recommend the next Kit and its seam prerequisites. Never invent timings (`NOT RUN BY AGENT` if unexecuted).
5. **Break/Fix Lab:** Keep tracked source files read-only (ephemeral scratch verification in `/tmp` or a temporary worktree is allowed if discarded before reporting). Report **all** genuine defects ordered `Critical → High → Medium` with a 1-line style-note count, include projected outcome estimates + *"Neither — I'll write my own fix"*, and auto-exit back to `L1`/`L2` on `PASS` or next Kit.
