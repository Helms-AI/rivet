---
description: "Core repository invariants, naming taxonomy, build/test commands, and security boundaries for Helms-AI/rivet"
mode: always
priority: 10
---

# Repo Scope: `Helms-AI/rivet`

- **Owns:** Pure-Ferro package manager and build system (`dev.rivet`, `@ferro/dev-rivet@1`) with declarative recipes — clean-room counterpart to `Helms-AI/thorn` (`anomalyco/thorn`).
- **Pure-Ferro `pkg/` & 0 `.blood` files:** Keep every file inside `pkg/` strictly `.ferro` (zero `.blood`, `.md`, `.json`, `.py`, `.sh`, `.js`, `.ts`). Place docs at root/`docs/`.
- **Blood parity & taxonomy:** Match Blood's `Workspace { members: ["pkg/**"] }` and `Package { name, src, version, caps, deps }` manifests; use `namespace dev.rivet;` and zero-vtable typed contracts.
- **Security & supply-chain invariants:** Require SHA-256 verification for fetched artifacts, lockfile integrity (`package.lock` / `rivet.lock`), safe path handling (no traversal/symlink escape), and explicit capabilities (`.Clock`, `.Env`, `.Fs`, `.Net`, `.Stdio`).
- **Stop boundary:** Modify only `Helms-AI/rivet` — never edit `ferro`, `blood`, or `thorn`.
- **Verification commands:** `node .rules/sync.mjs --check`, `ferro check --json .`, and `ferro test .`.
