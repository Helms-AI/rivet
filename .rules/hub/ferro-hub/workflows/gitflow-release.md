---
description: "Step-by-step GitFlow and SemVer release checklist for cutting vX.Y.Z releases across Ferro repositories."
mode: on-demand
priority: 55
---

# GitFlow & SemVer Release Checklist (`vX.Y.Z`)

Follow these steps whenever cutting a release across any Ferro repository.

1. **Cut release branch:** Branch `release/vX.Y.Z` off a clean, up-to-date `develop` (or create canonical worktree `~/.worktrees/<repo>/release-vX.Y.Z`).
2. **Version lockstep:** Update `VERSION`, exported code version function (e.g., `pub fn ..._version() -> str`), plugin manifests (if present), and `CHANGELOG.md` in one commit following SemVer (`feat:` minor, `fix:`/`perf:` patch, `feat!:`/`BREAKING CHANGE:` major).
3. **Run full verification gates:**
   - `node .rules/sync.mjs --check`
   - `ferro check --json .` and `ferro test .`
   - Repo-specific gates (`ferro ratchet --metric == 0` / `real-app-ratchet == 0` / 3-stage `stage2.ll == stage3.ll` for `Helms-AI/ferro`; `ferro-architect governance --json` + `verify --json` for `ferro-plugger`).
4. **Merge to `main` & tag:** Open PR `release/vX.Y.Z` → `main`, wait for required CI green, merge with `--merge` (never squash or force-push), tag `vX.Y.Z` on `main`, and publish the GitHub Release with changelog notes and `SHA256SUMS.txt` artifacts.
5. **Back-merge & clean up:** Merge `main` back into `develop` via PR so `develop` contains the release commit, delete `release/vX.Y.Z`, and remove/prune any release worktree.
