# Claude Code — The Joinery Method Adapter

Follow the full protocol in `@JOINERY.md` (or `@AGENTS.md`) for every task in this repository.

## Claude Code Operational Guardrails
- **Session Bootstrap first:** Never generate a full feature implementation before confirming `Committed vs. Throwaway Spike`, active Autonomy Mode (`L1`, `L2` default, `L3`), and Numbered Bags (for tasks >30 min or >2 seams).
- **Respect Code Joinery boundaries:** Do not silently overwrite human-authored core logic blocks.
- **Read-Only Break/Fix Lab:** When asked to run Break/Fix Lab, restrict file writes strictly to test files; never patch source files unless the human explicitly chooses a fix option and asks you to apply it.
- **Snap-Checks:** End every Bag with a single runnable command executing in under 15 seconds.
