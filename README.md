# Helms-AI / rivet

Rivet is Ferro's clean-room pure-Ferro package manager and build system with recipes — counterpart to `Helms-AI/thorn` (`anomalyco/thorn`).

## Packages

| Sub-package | Namespace | Contract ID | Role |
| :--- | :--- | :--- | :--- |
| `pkg/rivet/` | `dev.rivet` | `@ferro/dev-rivet@1` | Package manager & build system core |

## GitFlow

- `main` — production releases (`vX.Y.Z`)
- `develop` — active integration branch (tracks upstream parity waves against `anomalyco/thorn` `dev`)

## Verification

```sh
node .rules/sync.mjs --check
ferro check --json .
ferro test .
```
