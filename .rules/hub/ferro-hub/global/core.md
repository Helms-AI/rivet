---
description: "Enforces strict repository segregation across the Ferro family; no application functionality may enter Helms-AI/ferro."
mode: always
priority: 10
locked: true
rationale: Prevents core compiler bloat and keeps every Ferro product cleanly decoupled behind typed contracts.
---

# Ferro Family: Strict Repository Segregation

- **Zero application functionality in `Helms-AI/ferro`:** Never add application, UI, plugger, desktop, capture, ACP, or harness-detection domain code into `Helms-AI/ferro`. Keep `Helms-AI/ferro` strictly limited to the Ferro programming language, self-hosted compiler, standard library, multi-target runtime, and generic toolchain contracts.
- **Single-responsibility repositories:** Every Ferro framework, extension, and application (`ferro-plugger`, `ferro-ui`, `ferro-harness-detection`, `ferro-acp`, `ferro-desktop`, `ferro-capture`, `FerroDisk`, etc.) MUST live in its own segregated repository and interact only through versioned contracts (`@ferro/*@1`), lockfiles (`plugger.lock`), or released binaries.
- **Read-only reference oracles:** Never mutate frozen upstream oracles such as `blood/` inside `Helms-AI/ferro`.
