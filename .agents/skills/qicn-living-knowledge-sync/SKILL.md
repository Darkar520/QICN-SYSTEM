---
name: qicn-living-knowledge-sync
description: >-
  Workspace synchronization runbook for QICN-SYSTEM's living knowledge vault
  (`knowledge/qicn_living_vault.v1.json`, `src/language/frameworkSummary.generated.js`,
  and `src/language/moduleInventory.generated.js`). Use after consolidating a
  change in the framework's `main` or updating runtime modules or parameters.
---

# QICN-SYSTEM Living Knowledge Vault Sync

Sincroniza la bóveda solo desde `main` consolidado de `../qicn-framework-ordenado`, nunca desde ramas WIP sin consolidar salvo petición explícita del usuario. Usa el SHA completo aprobado y mantén la fuente teórica en solo lectura. La bóveda incorpora también el catálogo de runtime de `QICN-SYSTEM`.

## Commands

```powershell
npm run sync:knowledge-vault -- --ref=refs/heads/main --expected-sha=<sha40> --strict
npm run verify:knowledge-vault -- --ref=refs/heads/main --expected-sha=<sha40> --strict
```

## Verification Checklist

1. La verificación estricta devuelve `"status":"up_to_date"`, `"frameworkPresent":true`, el `frameworkCommit` aprobado y `"external_support_certified":false`. La verificación estándar sigue disponible para despliegues independientes.
2. `node tests/language-symbiotic-three-layers.v1.test.mjs` passes (checks live SHA-256 vault integrity, deep lookups for theorems/macros/Lean/claims/predictions, Runtime Skills, Context Caching, and mixed-sentence adversarial negative controls).
3. `npm run build` copies `knowledge/qicn_living_vault.v1.json` to `dist/knowledge/qicn_living_vault.v1.json` without bloating `dist/bundle.js`.
4. Never edit `../qicn-framework-ordenado` during sync and never relax `external_support_certified = false`.
