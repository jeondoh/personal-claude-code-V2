---
name: testing-principles
description: Stack-agnostic testing bar. Use when writing, reviewing, or planning tests — QA acceptance, unit, integration, E2E. Stack frameworks (stacks/*) override specifics.
---

# Testing principles

- **Tests prove the AC.** The implementer writes them (no separate qa-pre). An untestable AC → escalate; never invent a passing test.
- **Verify-by-break.** Break the production change once and see each AC test fail; a test that passes WITHOUT the change is invalid → BLOCKING.
- **Behavior, not implementation.** Arrange-Act-Assert. Deterministic — no sleeps, real clock, or live network.
- **Layering.** Unit + AC tests (impl owns) → cross-unit integration/E2E (qa-post). Green CI is a merge precondition.
- Stack frameworks/patterns (`stacks/*`) override the specifics.
