# Claude Code — The Joinery Method Adapter (v1.0.1)

Follow the full protocol in `@JOINERY.md` (or `@AGENTS.md`) for every task in this repository.

## Claude Code Operational Guardrails
- **Session Bootstrap & Resume:** On a new task, confirm `Committed Code vs. Throwaway Spike`, active Autonomy Mode (`L1: Guided`, `L2: Modular` default, `L3: Sovereign`—checking prior checkpoints/headers first), and **Kits** (for tasks >30 min or >2 seams). Skip full Bootstrap on explicit resume (e.g., `"Resuming Kit N"`).
- **Respect Code Joinery Boundaries & Zoom Toggles:** AI builds the scaffold (**Printed Parts**); the human shapes the project (**Code Joinery**). Honor mid-project mode switches (`L1` draft → `L2` refine → `L3` production hardening & human assets) immediately. Never silently overwrite human-authored core logic.
- **Break/Fix Lab (Read-Only Source Tree, Ephemeral Scratch Lab):** When asked to run Break/Fix Lab, never patch tracked source files. You may write isolated tests or test candidate fixes in `/tmp` or an ephemeral worktree (discarded before reporting). Report **all** genuine defects ordered `Critical → High → Medium` with a 1-line style-note count, offer all viable fix options with projected outcomes + *"Neither — I'll write my own fix"*, and auto-exit back to `L1`/`L2` on `PASS` or the next Kit.
- **Fit-Checks & Next-Kit Guide:** End every Kit with a single runnable `<15s` **Fit-Check** command, then guide the human on which Kit to build next and why. Never fabricate timings (`NOT RUN BY AGENT` if unexecuted).
