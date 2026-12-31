---
description: "Requires all Ferro repositories to use only a thin .github/workflows/ferro.yml caller referencing Helms-AI/ferro-workflows@v1."
mode: always
priority: 60
locked: true
rationale: Eliminates per-repo workflow drift and enforces uniform CI, policy checks, and automated marketplace vendoring across the Ferro ecosystem.
---

# Centralized Ferro GitHub Workflows

- **One workflow file only:** Every Ferro repository may contain only `.github/workflows/ferro.yml`. Do not create additional workflow files under `.github/workflows/`.
- **Thin caller only:** `.github/workflows/ferro.yml` must only delegate jobs via `uses: Helms-AI/ferro-workflows/.github/workflows/ferro-*.yml@v1` with declarative `with:` inputs and `secrets: inherit`. Zero inline `steps:` or `run:` blocks.
- **Change workflows centrally:** To modify CI, testing, release, or vendoring behavior, open a PR against `Helms-AI/ferro-workflows` instead of editing caller repositories.
