---
name: design
description: System-architect skill (Galaxy Brain) — produce Design Doc + ADRs + BE/FE interface contracts + unit table from the PRD written earlier in the same spec pass. Second half of the single spec pass. Contracts define the unit boundaries the concurrency planner partitions on.
---

# Design (Galaxy Brain)

From the PRD, design the smallest sound solution. Output `docs/design/DESIGN-<slug>.md` + `docs/adr/ADR-*` (0+) (Korean).

Must have: chosen vs rejected approach · components · **interface contracts (BE↔FE types must match)** · data/flow · risks.
Contracts are load-bearing — they fix the units' boundaries (`files_in_scope`) the planner partitions on.

End with the **unit table** (unit · files_in_scope · depends_on · ACs) — it is approved together with the PRD and Design in the one spec Stop and becomes the tickets as-is.

See `documentation-criteria`, `coding-principles`. Emit `stage.*` (actor `skill:design`). Return design path + the unit table.
