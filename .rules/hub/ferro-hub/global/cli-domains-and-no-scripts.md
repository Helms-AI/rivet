---
description: "Enforces the 5-domain CLI ownership matrix, strict public-Ferro vs. Helms-AI separation, and zero ad-hoc guard/packaging scripts."
mode: always
priority: 25
locked: true
rationale: "Keeps public OSS Ferro tooling clean and brand-neutral while eliminating duplicated ad-hoc scripts in favor of domain-owned pure-Ferro CLIs."
---

# Ferro CLI Domains, Public/Org Separation & Zero Random Scripts

- **5-Domain CLI Ownership Matrix (zero overlap):** Route every command strictly to its single owning CLI:
  1. **`ferro`** (`Helms-AI/ferro`, Public Ferro OSS) — Language compiler, stdlib, multi-target codegen, test runner, `fmt`, and compiler ratchets (`check`, `test`, `build`, `run`, `new`, `fmt`, `ratchet`, `real-app-ratchet`). Never add repo, CI, or UI scripts to compiler core.
  2. **`ferro-architect`** (`Helms-AI/ferro-plugger`, Public Ferro OSS) — Universal architecture, plugger contracts, scaffolding, and Atomic UI audit CLI + MCP (`audit-atomic`, `scaffold-component`, `audit-ui`, `governance`, `verify`, `tck`, `matrix`).
  3. **`ferro-kit`** (`Helms-AI/ferro-kit`, Public Ferro OSS) — Generic OSS Ferro developer hygiene, dependency fetching (`deps-fetch`), `semver-check`, `pure-ferro-check`, and cross-OS app packaging (`bundle-macos`, `package-dmg`, `package-linux`).
  4. **Single-product app CLIs** (`ferro-designer`, `ferro-desktop`, `ferro-capture`, `ferro-disk`, `ferro-memories`, etc.) — Strictly runtime commands for that single product; never CI guards or cross-repo packaging.
  5. **`helms-ctl`** (`Helms-AI/helms-ctl`, strictly separate internal org ops) — Helms-AI org workflow policy guards, marketplace vendor/bump, org secrets, repo provisioning, and fleet doctor.
- **Strict Public-Ferro vs. Helms-AI separation:** Public Ferro repositories (`ferro`, `ferro-theme`, `ferro-ui`, `ferro-charts`, `ferro-plugger`, `ferro-designer`, `ferro-kit`) MUST contain zero Helms-AI org tooling, marketplace logic, or hardcoded org brands so external developers receive clean, brand-neutral OSS Ferro tools. Org-specific themes and extensions plug in externally via typed contracts (`ThemeProvider`, `ThemePatch`, plugger contracts).
- **Zero random scripts:** Never add ad-hoc `scripts/*.mjs`, `scripts/*.js`, `scripts/*.sh`, or `scripts/*.py` for guards, checks, ratchets, packaging, or vendoring; implement and invoke the owning domain CLI instead. Narrow exemptions only: Rulebook's generated `.rules/sync.mjs`, thin release `install.sh` bootstrappers, and explicitly isolated OS host wrappers under `templates/` or `hosts/`.
