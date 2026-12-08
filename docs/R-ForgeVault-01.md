# R-ForgeVault-01

Core-language plan for ForgeVault. Base: `8faff8a` (2026-09-30). The checklist row stays open. This pull request does not merge itself.

## Takeaway

Keep the TypeScript screens. The app is the human face of the vault. Vault contents do not live in this app, and the Rust gate does not live in this tree.

## Layers

Section H splits powers by language. This repo's power is Human TS. The map's core line is "TS human UI (vault front end) over Rust gate". That is two layers, not one mixed core.

```mermaid
flowchart LR
  UI["Human TypeScript UI\nthis repo, src/"] --> Gate["Èṣù Rust gate\nnot this app"]
  Gate --> Store["Walrus + Seal\nvault contents"]
  UI -.-> Out["no vault contents\nin the app, in git, or on Arweave"]
```

| Layer | Power | Language | Where it lives |
|---|---|---|---|
| Human screens | Human TS | TypeScript and TSX | This repo, `src/` |
| Styling for those screens | Human TS | CSS | `src/global.css`, `src/components/animated-icon.module.css` |
| Tooling | not the core | JavaScript | `scripts/reset-project.js` only |
| Gate | Èṣù Rust | Rust | A separate crate. Not this app. Not `eco-control-center` `agent-layer/ecc-gate/src/integration.rs` or `writes.rs` |
| Vault contents | private store | not a language in this repo | Walrus+Seal. Never Arweave. Never the git tree |

A Rust file under `src/` would put the gate in the Human TS core. Do not add one here. `scripts/` stays tooling, so the one JavaScript file can stay.

## What the tree is now

`8faff8a` is a `create-expo-app` starter: 56 tracked files, no `Cargo.toml`, no Rust. Count from the polyglot map (2026-11-10): TSX 83%, JavaScript 9%, TypeScript 7%, CSS 1%. The UI language is already the right layer. The missing piece is the gate, and the gate is outside this repo.

`package.json` scripts are `expo start`, platform start, `expo lint`, and `node ./scripts/reset-project.js`. There is no test script.

## UI files that stay TypeScript

- `src/app/_layout.tsx`
- `src/app/index.tsx`
- `src/app/explore.tsx`
- `src/components/animated-icon.tsx`
- `src/components/animated-icon.web.tsx`
- `src/components/app-tabs.tsx`
- `src/components/app-tabs.web.tsx`
- `src/components/external-link.tsx`
- `src/components/hint-row.tsx`
- `src/components/themed-text.tsx`
- `src/components/themed-view.tsx`
- `src/components/ui/collapsible.tsx`
- `src/components/web-badge.tsx`
- `src/constants/theme.ts`
- `src/hooks/use-color-scheme.ts`
- `src/hooks/use-color-scheme.web.ts`
- `src/hooks/use-theme.ts`

Still the app, not the gate: `package.json`, `package-lock.json`, `tsconfig.json`, `app.json`, `assets/*` (starter art, not vault material).

## Where vault contents must not live

- Not in `src`, `assets`, `scripts`, `docs`, `.expo`, package files, or git history
- Not in a device store. This tree has no AsyncStorage, SecureStore, MMKV, SQLite, wallet, or chain client. The only env read in the UI is `EXPO_OS`, a platform flag in `src/components/external-link.tsx`
- Not on Arweave
- Not in the eco gate files named above

Private content, when a gate exists, goes to Walrus+Seal. No money, no chain writes, no deploys in this row.

## This change

`8faff8a` replaced the Expo ignore list. The old list (`b7b1ba2`) ignored `.expo/`, `expo-env.d.ts`, `*.key`, `*.pem`, `*.p8`, `*.p12`, and `*.jks`. Those lines are restored here, and the backup rules from `8faff8a` (`.env`, `.env.*`, build and cache dirs) stay.

Restoring ignore lines does not drop files already saved at `8faff8a`. This commit also stops tracking:

- `.expo/` (generated cache, an empty device list, and generated router types)
- `expo-env.d.ts` (generated; its own note says it belongs in the ignore file)

No `.env` file is in `8faff8a` or this branch.

## Later, not this pull request

- Define the gate API in a new Èṣù Rust crate that is not this app and not those two eco-gate files (`CI-144b20000a`).
- The UI sends consent-shaped requests only (`CI-2d9b7ad74c`).
- Storage role: private vault content to Walrus+Seal, never Arweave (`CI-60d4072c22`).
- Language-policy check for this core (`CI-a4b35409d1`). This plan is the rule. It is not a CI job.
- Accept when the UI holds no secrets at rest.
- The tree is still a prototype of about 1k lines (`CI-094b93d0bf`).

## Checklist

Left as-is. Not ticked. A different agent reviews before any tick.

- `CI-68f53806c7` inventory, already self-attested
- Still open: `CI-094b93d0bf`, `CI-144b20000a`, `CI-2d9b7ad74c`, `CI-60d4072c22`, `CI-a4b35409d1`
