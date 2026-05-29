# 01_REPO_MAP.md — DevHub Repository Structure

## Repository Overview

**Full name:** devhubapp/devhub  
**Description:** GitHub Notifications & Activities on your Desktop  
**Monorepo**: Yarn Workspaces (packages + subdomains)  
**Language:** TypeScript (100% Hooks, zero classes)  
**License:** Custom (see LICENSE.md)

---

## Key Files at Root

| File | Purpose |
|------|--------|
| `README.md` | 188-line marketing + tech docs |
| `CONTRIBUTING.md` | 48-line setup guide |
| `package.json` | Root workspace config, Node 0.64.2, yarn |
| `tsconfig.base.json` | Shared TypeScript config |
| `.eslintrc.js` | ESLint + TypeScript rules |
| `.prettierrc.js` | Prettier config |
| `.travis.yml` | CI config |
| `yarn.lock` | Lock file |

---

## Architecture — Packages

### `@devhub/core` (`packages/core/`)
Core business logic, shared across all platforms.

```
src/
├── api/            # API client helpers
├── helpers/        # GitHub API data helpers
│   └── github/     # notifications.ts, events.ts, url.ts, shared.ts
├── mappers/        # GitHub API → internal types (user.ts, organization.ts, installation.ts)
├── styles/
├── types/
│   └── github.ts   # GitHub API raw type definitions
└── utils/
```

### `@devhub/components` (`packages/components/`)
Shared React Native UI components.

```
src/
├── components/     # Reusable UI components
├── containers/
├── hooks/
├── libs/
├── navigation/
├── redux/
├── screens/
├── styles/
└── types.d.ts
```

### `@devhub/web` (`packages/web/`)
Create React App web app.

```
src/
public/
config-overrides.js
```

### `@devhub/desktop` (`packages/desktop/`)
Electron desktop app.

```
src/
scripts/
assets/
build-persist/
@types/
```

### `@devhub/mobile` (`packages/mobile/`)
React Native iOS/Android app.

```
ios/
android/
index.js
__tests__/
```

---

## Architecture — Subdomains

- `subdomains/` — Landing page subdomain

---

## Tech Stack Summary

| Layer | Tech |
|-------|------|
| Language | TypeScript 4.3.4 |
| Framework | React (100% Hooks), React Native 0.64.2 |
| Cross-platform | React Native Web |
| Desktop | Electron |
| State | Redux + Redux Persist + Redux Saga (typed) |
| Selector memoization | Reselect |
| API | GraphQL + REST |
| Build | Create React App (web), React Native CLI (mobile), Electron |

---

## React Native / Electron Structure

- **Mobile-first**: All code targets `react-native`, not `react-dom`; use `StyleSheet` not CSS
- **Electron**: Desktop wrapper around web app via `@devhub/web`
- **Shared core**: Business logic in `@devhub/core` consumed by all platforms
- **Components**: `@devhub/components` provides platform-agnostic React Native components
- **GitHub API mappings**: `@devhub/core/src/mappers/` converts raw GitHub API responses to typed internal models

---

## Key Observations

1. **Monorepo with hoisting**: Root `node_modules` shared, `yarn workspace` manages package references
2. **No test suite visible**: `packages/mobile/__tests__/` exists but root has no `test` script
3. **No CI/test automation noted in README**: Setup docs are minimal
4. **GitHub API data inconsistency**: Users without `avatar_url` have caused crashes (see issues #381, #360, #357, etc.)
5. **Single-author project**: Bruno Lemos (@brunolemos), Patreon-based funding
