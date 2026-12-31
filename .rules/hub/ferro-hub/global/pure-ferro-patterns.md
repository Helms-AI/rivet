---
description: "Enforces 100% pure Ferro core code, zero-vtable traits, abstraction-driven naming (no gof/eip names), proven design patterns, and machine-first JSON outputs."
mode: always
priority: 30
locked: true
rationale: "Pattern catalogs (GoF, EIP) supply design patterns; domain responsibilities and concrete abstractions must drive all filenames, symbols, tests, and labels."
---

# Pure-Ferro, Zero-Vtable & Design Pattern Discipline

- **100% pure Ferro core:** Write compiler passes, contracts, core libraries, CLIs, and tests in `.ferro` — zero `.c`, `.h`, `.rs`, `.py`, `.sh`, `.js`, or `.ts` source files outside explicitly isolated OS host wrappers under `templates/`.
- **Strict typing & zero vtables:** Use explicit named structs, enums, zero-vtable `trait`/`impl`, and monomorphized generic functions (`fn f<T: Trait>(...)`). Never use untyped maps/bags as public contracts.
- **Proven patterns, abstraction-driven naming:** Apply proven structural, creational, behavioral, and messaging patterns (`Abstract Factory`, `Builder`, `Bridge`, `Composite`, `Decorator`, `Flyweight`, `Strategy`, `Command`/`Memento`, `Visitor`, `Template Method`, `Chain of Responsibility`, `Envelope`, `Pipes & Filters`, `Content-Based Router`, `Pub-Sub`, `Dead Letter Channel`, `Idempotent Receiver`, `Wire Tap`) over ad-hoc branching. **NEVER name files, directories, modules, types, functions, tests, flags, UI labels, or comments after pattern catalogs (`gof`, `eip`, `gang-of-four`, `enterprise-integration`)** — let the domain responsibility and concrete abstraction drive every name (e.g. `sys_routing.ferro`, `DocumentRouter`, `Envelope`, `DeadLetterSink`, never `sys_eip.ferro` or `gof_builder`).
- **AI-native machine interfaces:** Emit deterministic `schema_version: 1` `--json` output with `file:line:col` diagnostics on CLI verbs.
