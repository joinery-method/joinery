# Autonomy Mode Overlay — `L1: Guided`

**Use for:** Unfamiliar languages/frameworks, high-risk core systems (auth, payments, concurrency, core game loops), or deliberate skill building.

## Rules Override
1. **No filled-in core logic:** AI generates typed interfaces, method signatures, data contracts, TODO anchors, and test harnesses—never the internal body of domain methods.
2. **Parts & Wiring Brief:** Before the human writes code, AI outputs a concise brief listing:
   - Each seam and its exact input/output contract.
   - The key invariants that must hold.
   - Where to wire the new block into the existing graph.
3. **Conceptual Inquiry Only:** If the human gets stuck, explain concepts and trade-offs first—do not immediately drop a complete replacement implementation unless explicitly requested.
