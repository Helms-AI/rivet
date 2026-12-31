---
description: "Requires inspecting the read-only Blood oracle before designing Ferro core features and following Blood's proven design verbatim unless explicitly justified."
mode: always
priority: 15
locked: true
rationale: "Prevents divergent parallel designs across Ferro's language, compiler, package manager, and toolchain while protecting clean-room pure-Ferro and oracle invariants."
---

# Blood Parity First (Read-Only Oracle)

- **Check Blood before designing any Ferro core feature:** Before designing, specifying, or implementing any language syntax, compiler pass, stdlib API, manifest (`package.ferro` / `workspace.ferro`), lockfile (`package.lock`), package/dependency workflow (`ferro pkg`), capability/grant model, CLI verb, diagnostic, or toolchain feature in `Helms-AI/ferro` or core libraries, agents MUST inspect the read-only Blood oracle (`../blood`, `FERRO_BLOOD_REPO`, or `Helms-AI/blood`: `docs/guide/`, `skills/blood/`, `std/`, `compiler/`, `pkg/`).
- **Follow Blood's proven design verbatim:** Never invent a parallel syntax, manifest schema, lockfile format, CLI verb, or package model when Blood already has one (e.g., `Package { name, deps, test_deps, grants, caps }`, `Workspace { members }`, `.Git { url, tag | branch | rev, path? }`, dotted package names like `sql.sqlite` / `web.connectors.oauth`, `package.lock`, `flock`-guarded bare blobless mirrors, monorepo sibling resolution, and root `Grant` capability checks).
- **Clean-room pure-Ferro & read-only oracle:** Implement clean-room in pure Ferro (0 `.blood` files in Ferro repos) and never mutate the Blood oracle. Preserve Ferro's Mach-O binary-size and 0-byte 3-stage self-hosting invariants; any intentional divergence from Blood (such as split-binary fetchers for compiler size or zero-vtable SPI contracts) MUST be justified explicitly in the PR/ADR.
