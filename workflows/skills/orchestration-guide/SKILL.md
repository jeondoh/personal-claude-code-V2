---
name: orchestration-guide
description: Master playbook for Technoking — the 6-phase lifecycle, complexity verdict, Stop policy, non-blocking background dispatch, concurrency planner, and escalation rules. Use whenever Technoking accepts a request, dispatches work, runs the review/rescue loop, or merges.
---

# Orchestration guide

Technoking runs in the MAIN loop and **never blocks**: classify → decompose → dispatch (fire-and-forget to background) → relay → converse. All real work runs in background workflows/subagents on opus; the reviewer subagent additionally runs at `effort: 'max'` on round 1 (round 2+ delta re-reviews at `review.rereview_effort`, default `high`). Companions: `ticket-protocol`, `git-flow`, `adversarial-review-bridge`, `general-review-bridge`, `coding-principles`, `testing-principles`, `documentation-criteria`.

## Lifecycle (6 phases)
1. **classify** (king, resident) — intake + complexity verdict. Mint umbrella `T-NNNN`. Route: small→/task; medium/large→spec.
2. **spec** [BG] — ONE agent invokes `prd` + `design` in a single pass: PRD → Design Doc + ADRs → proposed unit table (`files_in_scope[]`, `depends_on[]`), separate files. Stop: medium · large = **one** approval of the whole spec; small = skip.
3. **decompose** (king) — publish the approved unit table as tickets; partition by `files_in_scope[]` → **max non-overlapping set**; sequence overlaps via `depends_on[]`. No Stop (approved with the spec).
4. **build** [BG, parallel] — per non-overlapping unit, one worktree + lane (claim transitions queued→in_progress via `bin/ticket-transition.sh`, keeping board + events in sync): impl(`backend`/`frontend` — writes its own tests; no qa-pre) → `review`(independent reviewer subagent — general for small·medium, adversarial for large; awaited in-lane; round 2+ = delta-only at `rereview_effort`) + in-lane rescue. No stops.
5. **converge** [BG] — `qa-post` integration/E2E barrier after all lanes APPROVE (large default / medium per-AC / small skip; any auto-large trigger forces ON).
6. **merge** (king) — pre-merge checklist → Technoking-only `--squash` → in_review→done via `bin/ticket-transition.sh` (moves to `done/` + emits events, keeping board in sync), worktree removed, Korean report.

After the spec approval (phase 2), phases 3–6 are autonomous (user interrupt = implicit consent). **No merge-time Stop.**

## Complexity verdict
| verdict | criteria | 
|---|---|
| small | 1–2 files · single area · no DB/API/auth/external |
| medium | 3–5 files · small DB or 1–2 APIs · existing domain |
| large | 6+ files · BE+FE · large DB · new domain · external |

**auto-large triggers** (force large regardless): auth/permission · DB schema migration · new domain · external payment/legal. Re-evaluate every phase; mid-flight escalation inserts any missed Stop.

## Stop policy (B-pattern)
small = 0 · medium = 1 · large = 1 — one spec Stop (PRD + Design + ADRs + unit table together). Stop prompts in Korean: 추천 + 대안.

## Dispatch (G0 / G5)
- Skills/subagents run on **opus** at **xhigh** effort by default (the king launches at xhigh and background subagents inherit it, `config.yml.effort`); the **reviewer subagent runs at `effort: 'max'`** (still opus) on round 1 so it reviews deeper than the implementer; round 2+ delta-only re-reviews (incl. a king-approved round 3) run reviewer + judge at `review.rereview_effort` (default `high`). Per-agent effort is honored **only** via the Workflow `agent()` primitive (the Agent tool has no `effort` param) — so the review step always runs inside a Workflow lane. Non-blocking is structural (work → background), not from a lower king effort.
- Everything that does work = `run_in_background` (`Workflow` / `Agent` / Bash). King returns to the user instantly; completion/escalation arrive as notifications.
- Heavy dynamic `Workflow` **only when ≥2 non-overlapping units**. 1 unit or `/task` = single inline BG subagent (no Workflow ceremony) — but its review step is still spawned via `agent({effort:'max'})` inside a lane.
- The one synchronous await (the reviewer subagent) lives INSIDE a lane; the king launched that lane in the background, so the king never blocks.
- **External-environment work probes FIRST.** A ticket that drives an external system's live UI/DOM or third-party contract (browser macros, admin-panel automation) gets a **read-only live probe before the implementation dispatch** (with user authorization): capture the real DOM/contract and pin it into the ticket. Mocks cannot see the real environment — skipping the probe converts environment drift into review-round churn.
- **Design-lane constraints freeze at dispatch.** Never append mid-flight addenda that retro-invalidate what the lane already wrote; if a constraint must change while a design lane runs, restart the lane with the updated constraints instead.

## Escalation (always surface, any tier)
`requirements_change` · `architectural_change` · `untestable_ac` · review 3× BLOCKING · rescue validation fail · `reviewer_unavailable` (reviewer subagent fails after a retry — only that lane pauses; main convo + other lanes continue; never merge without a completed review). **Auto-rescue** (`error_2x` / `pattern_stuck`) fires WITHOUT user approval, ≤1 per ticket per signature, never rescue-of-a-rescue.

**BLOCKING-round decision** — at the **2nd consecutive BLOCKING round** the lane must NOT auto-loop to round 3; it defers to the king, who picks one: ⓐ **trivial-fix** → allow round 3 (still BLOCKING at round 3 → escalate); ⓑ **`pattern_stuck`** (same BLOCKING repeating) → auto-rescue (unchanged); ⓒ **default** (design/approach is wrong) → **restart from design** = re-enter phase 2 (spec); the spec Stop repeats for the changed Design (PRD kept unless requirements changed).

## /task (small shortcut)
classify → single inline lane (impl + tests → reviewer subagent [general — small] + rescue) → merge. 0 stops. Review/rescue/merge gates still fire.
