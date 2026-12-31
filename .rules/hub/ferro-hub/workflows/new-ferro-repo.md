---
description: "Standard day-0 bootstrap checklist for creating a new segregated Ferro family repository."
mode: on-demand
priority: 58
---

# New Ferro Repository Bootstrap Checklist

Follow these steps whenever creating a new segregated repository in the Ferro family.

1. **Create a dedicated repository** under `Helms-AI/<repo>` following `global/package-naming-taxonomy.md` (three archetypes, canonical 10-domain vocabulary, monorepo-first dotted sub-packages, and 1:1 surface mapping; never embed application or framework code inside `Helms-AI/ferro`).
2. **Verify Blood parity first:** Before designing any manifest (`package.ferro` / `workspace.ferro`), lockfile (`package.lock`), capability/grant, CLI, stdlib, or core toolchain surface, inspect the read-only Blood oracle per `global/blood-parity-first.md`.
3. **Initialize GitFlow** (`main` + `develop` protected with required `ci` check, merge commits only, no force-push).
4. **Seed project scaffolding:** Add `VERSION` (`0.1.0`), exported `pub fn ..._version() -> str`, `CHANGELOG.md`, `workspace.ferro`, and a thin `.github/workflows/ci.yml` pinned to the latest released `Helms-AI/ferro` binary and SHA-256 checksum.
5. **Initialize Rulebook:** Run `rules_init` (`claude`, `codex`, `antigravity`, `embed_sync: true`), subscribe `ferro-hub` with `base` plus the matching role pack (`plugger`, `ui`, or `app`), and author a concise repo-specific `.rules/core.md`.
6. **Verify before first PR:** Confirm `node .rules/sync.mjs --check`, `ferro check --json .`, and `ferro test .` all pass cleanly.
