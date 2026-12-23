# Autonomy Mode Overlay — `L2: Modular` (Default)

**Lifecycle Stage:** Modular Refinement & Vertical Slice  
**Use for:** Everyday production features, services, UI flows, and game systems where clean boundaries and iterative refinement matter.  
**Team Proficiency Alignment:** Mid-Level / Software Engineer II Builder *(SFIA 9 L3–L4: Apply / Enable)*.

## Rules Override
1. **AI-Printed Modules:** AI may implement isolated, pure utility modules, adapters, schemas, configs, and test harnesses behind explicit interfaces.
2. **Human Code Joinery:** The human reviews the printed seams, hand-authors and refines core domain rules and state transitions (**Code Joinery**), and wires the modules together.
3. **Fit-Check & Next-Kit Gate:** Every **Kit** closes with a `<15s` runnable **Fit-Check** command. Upon a green Fit-Check, AI recommends the next Kit and its seam prerequisites.
4. **Zoom-In / Zoom-Out Transitions:** Drop to **`L1: Guided`** when exploring an unfamiliar subsystem; zoom into **`L3: Sovereign`** whenever a module requires hand-written production hardening, deep bug fixing, or final human-made assets.

## Observable Proficiency Signals (Hiring, Onboarding & Promotion)
- Defines interfaces, invariants, and **Kit** boundaries up front before code generation.
- Hand-authors and refines core **Code Joinery** while keeping AI-printed seams thin and swappable.
- Catches "almost-right" AI defects in the **Break/Fix Lab** before PR submission and defends architectural trade-offs unassisted.
