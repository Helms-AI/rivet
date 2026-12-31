---
description: "Defines Ferro's three repo archetypes, monorepo-first dotted sub-packages, canonical 10-domain vocabulary, 1:1 surface mapping, plane separation, and grandfathered repos."
mode: always
priority: 35
locked: true
rationale: "Prevents repository sprawl and naming drift across packages, SPI contracts, SwiftPM targets, filesystem paths, and Keychain identifiers."
---

# Ferro Package Naming Taxonomy & Monorepo-First Layout

- **Three repository archetypes:**
  1. **Core Platform & Tooling:** `ferro` and `ferro-<tool>` (compiler, developer CLIs, and platform tooling).
  2. **End-User Applications:** `ferro-<product>` (shipped user-facing apps and daemons).
  3. **Domain / Suite Package Monorepos:** `ferro-<domain>` or `ferro-<domain>-<suite>` (reusable library and adapter suites).
- **Monorepo-first dotted sub-packages (zero repo sprawl):** Put protocol variants, capability-split I/O layers, and service adapters inside one domain repo under `pkg/<capability>[.<variant>]/package.ferro` using Blood's native dotted package names (`web.connectors`, `web.connectors.oauth`, `web.connectors.mcp`, `web.connectors.mobbin`), referenced via `.Git { url, tag | rev, path }` with automatic sibling resolution.
- **Canonical 10-domain vocabulary:** Use strictly one of `sys`, `net`, `web`, `data`, `storage`, `ai`, `ui`, `media`, `crypto`, or `dev` for new domain package monorepos and top-level package namespaces.
- **Deterministic 1:1 surface mapping:**
  - **GitHub Repo:** `Helms-AI/ferro-<domain>[-<suite>]`
  - **Sub-package Folder:** `pkg/<capability>[.<variant>]/`
  - **`Package.name` & `namespace`:** `<domain>.<capability>[.<variant>]`
  - **SPI Contract ID:** `@ferro/<domain>-<capability>[-<variant>]@<major>`
  - **SwiftPM Target:** `Ferro<Domain><Capability>[<Variant>]Kit` / `UI`
  - **External Config / Cache Dir:** `~/.config/ferro/<domain>/<capability>/` & `~/.cache/ferro/<domain>/<capability>/`
  - **Keychain Service ID:** `ai.ferro.<domain>.<capability>`
- **Strict separation of planes:** Build-time packages (`package.ferro`, `package.lock`, `ferro pkg`) belong strictly to the compiler/toolchain system plane (0 runtime footprint); runtime service connectors (`web.connectors`, `web.connectors.oauth`) are opt-in application packages.
- **Grandfathered legacy repos:** Existing repos `ferro-theme`, `ferro-ui`, `ferro-charts`, `ferro-plugger`, `ferro-acp`, `ferro-tui`, `ferro-js`, and `ferro-harness-detection` are grandfathered (no forced breaking renames); this taxonomy applies strictly to all new packages.
