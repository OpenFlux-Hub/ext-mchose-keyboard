# OpenFlux MCHOSE Keyboard Extension

OpenFlux SDK v1 flagship device extension for MCHOSE GT 75, God 60, Ace 60/68/75, Jet 75, Mix 87, and GLW/QHW keyboards.

## Extension Metadata (OpenFlux SDK v1)

- **Repository**: `OpenFlux-Hub/ext-mchose-keyboard`
- **Extension ID**: `mchose-keyboard`
- **Type**: `device`
- **Version**: `1.0.1`
- **SDK API Version**: `1`
- **Entry**: `./src/index.js`
- **Permissions**: `webhid`, `storage`, `notify`
- **Provides**: `cap:rgb.live-frame@1`, `cap:profile.slot@1`

## Self-Contained Architecture

This repository is a standalone Git repository with zero parent-directory (`../../`) imports.
Shared host dependencies (`react`, `lucide-react`, and `@openflux/ui-kit`) are externalized by
`build-afext.mjs` and resolved at runtime via `globalThis.__ASTRAFLUX_HOST_SHARED__`.

## Build & Verify (Local)

From an OpenFlux-HUB workspace:

```bash
node source/tools/build-afext.mjs ../ext-repos/ext-mchose-keyboard
```

This compiles `src/index.js` into a single-file ESM `entry.mjs`, runs all 6 `verify-ext.mjs`
compliance gates, and packs a signed or unsigned `.afext` archive.
