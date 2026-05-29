# 02_SETUP_AND_BASELINE.md — DevHub Setup & Baseline

## Node Version & Environment

```
node: 0.64.2 (from root package.json)
yarn: Required (workspaces-based monorepo)
platform: Linux (custom kernel per system info)
```

---

## Installation

```bash
git clone https://github.com/devhubapp/devhub.git
cd devhub
yarn          # Install all workspaces
```

Yarn workspaces hoists shared dependencies to root `node_modules`.

---

## Available Dev Scripts

| Command | Description |
|---------|-------------|
| `yarn dev` | Full dev: desktop + web + mobile concurrently |
| `yarn dev:web` | Web only (CRA dev server) |
| `yarn dev:desktop` | Desktop (Electron + web) |
| `yarn dev:mobile` | Mobile (React Native) |
| `yarn dev:landing` | Landing page |
| `yarn format` | Prettier format all workspaces |
| `yarn lint` | ESLint all workspaces |
| `yarn clean` | Clean all workspaces |
| `yarn xcode` | Open iOS in Xcode |
| `yarn studio` | Open Android in Studio |
| `yarn patch-package` | Apply patches post-install |

---

## Run Test

No test framework is configured at root level. `packages/mobile/__tests__/` exists but no root-level `test` script. This is a baseline gap.

```bash
# No test command available at root
yarn test        # NOT CONFIGURED

# Verify workspace packages
yarn workspaces info
```

---

## Baseline Behavior

- Monorepo builds with **zero test failures** (no tests run)
- **Lint**: ESLint + Prettier configured via `lint-staged` (husky pre-commit hook)
- **TypeScript**: Strict mode via `@typescript-eslint/recommended-requiring-type-checking`
- Pre-commit hook compiles `@devhub/desktop` and runs `lint-staged`
- Travis CI (`.travis.yml`) present but not analyzed
- Patch-package applied post-install: hot-patches to `node_modules`

---

## Key Dependencies

| Package | Version |
|---------|---------|
| react-native | 0.64.2 |
| eslint | 7.29.0 |
| typescript | 4.3.4 |
| husky | 4.3.4 |
| lint-staged | 10.5.3 |
| patch-package | 6.2.2 |
| typed-redux-saga | (via resolutions) |

---

## Critical Baseline Issues

1. **No test automation** — no `test` script, no test framework visible at root
2. **Pre-commit only** — no CI gate other than husky (local only)
3. **Single-lock** — yarn.lock committed but no shrinkwrap
4. **Node version pinned at 0.64.2** — outdated React Native version (2021), not latest
