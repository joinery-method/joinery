# Autonomy Mode Overlay — `L1: Guided`

**Lifecycle Stage:** Draft / Greybox Prototyping & Architectural Exploration  
**Use for:** Initial project scaffolding, unfamiliar languages or frameworks, high-risk core systems (auth, payments, concurrency, core game loops), and structured onboarding without skill atrophy.  
**Team Proficiency Alignment:** Junior / Apprentice / New-to-Codebase Practitioner *(SFIA 9 L2–L3: Assist / Apply)*.

## Rules Override
1. **Scaffold Only — No Filled-In Core Logic:** AI prints typed interfaces, method signatures, data contracts, TODO anchors, and test harnesses—never the internal body of domain methods.
2. **Parts & Wiring Brief:** Before the human writes code, AI outputs a concise brief listing:
   - Each seam and its exact input/output contract.
   - The key invariants that must hold.
   - Where to wire the new block into the existing graph.
3. **Conceptual Inquiry & Next-Kit Guidance:** If the human gets stuck, explain concepts and trade-offs first—do not immediately drop a complete replacement implementation unless explicitly requested. After every passing **Fit-Check**, guide the human on which **Kit** to build next and why.
4. **Zoom-Out / Zoom-In Transitions:** Once the greybox scaffold and core loop prove out, toggle to **`L2: Modular`** for modular refinement or **`L3: Sovereign`** to hand-harden critical production modules.

## Observable Proficiency Signals (Hiring, Onboarding & Promotion)
- Follows the **Kit List** cleanly and implements bounded module logic inside AI-printed scaffolds.
- Passes `<15s` **Fit-Checks** incrementally and resolves Break/Fix Lab findings deliberately.
- Explains *what* each Kit does and *why* its seams exist **without AI assistance**.
