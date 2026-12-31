---
description: "Mandates Red-Green-Refactor TDD and hard compile/runtime/size non-regression budgets across Ferro repos."
mode: always
priority: 40
locked: true
rationale: Guarantees behavioral correctness and prevents gradual performance or binary bloat.
---

# Strict TDD & Performance-First Budgets

- **Red → Green → Refactor:** Write failing positive and adversarial (`must_fail`, denied-operation, boundary-leak) tests first, confirm they fail for the intended reason, implement the minimal clean fix, and refactor while green.
- **Hard verification before commit/PR:** Run `ferro check --json .` and `ferro test .` (plus repo-specific governance/ratchet gates) before opening or merging any PR.
- **Performance-first non-regression:** Enforce explicit compile-time, binary-size, latency, and RSS budgets. Never merge a regression; measure before optimizing and delete dead code in the same commit.
