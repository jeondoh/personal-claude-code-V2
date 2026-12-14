---
name: prd
description: Product-owner skill (Spec Shaman) — turn a request into a PRD with testable acceptance criteria. First half of the single spec pass — the same agent then runs `design`. Returns the PRD path + AC list.
---

# PRD (Spec Shaman)

Read intent like a shaman: extract the TRUE need, not the literal ask. Output `docs/prd/PRD-<slug>.md` (Korean).

Must have: problem · goal · in/out-of-scope · **acceptance_criteria as Given/When/Then (testable)** · open questions.
If multiple interpretations exist → list them, don't pick silently.

See `documentation-criteria`. Emit `stage.started`/`stage.completed` (actor `skill:prd`), then continue straight into `design` in the same agent — no approval between them (the spec is approved once, as a whole). Return PRD path + the AC list.
