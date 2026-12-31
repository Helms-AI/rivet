---
description: "Structured template and checklist for handing off upstream or sibling repo work to a dedicated target-repo agent session."
mode: on-demand
priority: 30
locked: true
---

# Cross-Repo Session Handoff Template

Use this template whenever work in Repo A requires a change in Repo B (compiler primitive, runtime fix, contract addition, or provider update). Never edit Repo B directly from Repo A's session.

## Required Handoff Checklist
1. **Start a dedicated session** rooted in the target repository (Repo B) or route to an existing active session in Repo B.
2. **Paste the structured handoff below** with exact identifiers, reproducer, and verification command.
3. **Wait for Repo B** to pass its own CI/gates and commit/release before updating Repo A.
4. **Integrate versioned outputs only** in Repo A (update pinned CI release binary or SHA-256 `plugger.lock` digest).

## Copy-Paste Handoff Block
```markdown
### Cross-Repo Handoff: `<source-repo>` → `<target-repo>`
- **Target Repo & Branch:** `Helms-AI/<target-repo>` (branch: `develop` / `main`)
- **Contract / Symptom & Minimal Repro:**
  - <exact error, missing API, or failing test command>
  - Minimal repro: `<command or snippet>`
- **Exact Expected Interface:**
  - Contract/API/CLI flag: `<@ferro/*@1 | fn sig | --flag>`
  - Output schema (if CLI): `schema_version: 1` `--json` with `file:line:col` spans
- **Stop Boundary:**
  - **In scope (Repo B):** <only what belongs in target repo>
  - **Out of scope (stays in Repo A):** <consumer glue, UI, lockfile bump>
- **Verification Command:**
  - `<ferro check --json . && ferro test . && ...>`
- **Integration Gate:**
  - Return commit SHA / tag / release URL so `<source-repo>` can pin it cleanly.
```
