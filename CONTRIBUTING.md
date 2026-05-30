# Contributing

Thanks for your interest in contributing to DevHub! <br />
It's hard to do it alone, so bug reports, feature requests and other contributions are more than welcome! <br/>

Whenever possible, please make a pull request with the implementation instead of just requesting it.
If the feature is big, open an issue first for discussion.

> **Important**: DevHub is a mobile-first cross-platform project. All code syntax targets react-native, not react-dom. Make sure to use `StyleSheet` instead of normal CSS and to test it on both android/ios instead of only the browser.

## Running it locally

### Requirements

- [Node.js](https://nodejs.org/) (latest)
- [Yarn](https://yarnpkg.com/)

> **Note:** On Windows, you might need to install Bash commands (e.g. via [git-scm](https://git-scm.com/downloads) or via [linux bash shell](https://www.howtogeek.com/249966/how-to-install-and-use-the-linux-bash-shell-on-windows-10/))

### How to run

- `git clone git@github.com:devhubapp/devhub.git`
- `yarn`
- `cd packages/mobile/ios && pod install && cd -`
- `yarn dev`

That's it. It will start three workers: `TypeScript compilation watcher`, `Web server` (create-react-app) and the `Mobile server` (react-native packager). The browser will open automatically.

>  Alternatives to `yarn dev`: `yarn dev:web`, `yarn dev:desktop`, `yarn dev:mobile`, `yarn dev:landing`

To open the mobile projects, use:

- `yarn xcode`
- `yarn studio`
<br />

<!--
## Running it online

Alternatively, you can contribute using Gitpod, a free online dev environment for GitHub:

[![Open in Gitpod](https://gitpod.io/button/open-in-gitpod.svg)](https://gitpod.io/#https://github.com/devhubapp/devhub.git)
<br/>

> Disclaimer: Gitpod is a third party service and is not affiliated with GitHub neither DevHub.

> When using a third party service, your tokens may be less secured.
-->

## Pull Request Workflow

We welcome pull requests! Here's how to make yours successful:

### 1. Before You Start

- **Bug fixes**: Search existing issues first. If you find a related bug report, comment on it before opening a PR.
- **Large features**: Open an issue for discussion before implementing. This saves you from spending time on something that might not fit the project direction.
- **Small improvements**: Go ahead and open a PR directly — the bar for "prove it works" is lower for incremental improvements.

### 2. Branch Naming

Use a short prefix followed by a dash and a brief description:

```
fix/avatar-url-nil-checks
feat/add-error-boundary
docs/expand-contributing
chore/update-dependencies
```

### 3. Keeping Your Branch Updated

Before opening a PR, rebase your branch on the latest `main`:

```bash
git fetch origin
git rebase origin/main
```

Resolve any conflicts, force-push to your branch, then open the PR.

### 4. PR Checklist

Before requesting review, verify:

- [ ] `yarn lint` passes with no errors
- [ ] `yarn tsc --noEmit` passes (or run `yarn workspace @devhub/core tsc --noEmit`)
- [ ] Tests pass if applicable (`yarn test` or `yarn workspace @devhub/core jest`)
- [ ] PR description explains *what* changed and *why*
- [ ] Linked any related issues (use `Closes #123` or `Fixes #123` in the description)

### 5. Code Style

- **TypeScript**: Strict mode enabled. Prefer explicit types over `any`.
- **React**: Use functional components with hooks. Prefer `StyleSheet.create()` for styles.
- **GitHub API responses**: Always handle nil/missing fields — GitHub doesn't always include all fields in every response.
- **Error handling**: Wrap async operations in try/catch and provide user-friendly fallbacks.
- **No console.log in PRs**: Use the project's debug/logging utilities instead.

### 6. Code of Conduct

Please be respectful and constructive. We follow the [Contributor Covenant](https://www.contributor-covenant.org/). Uncivil comments or harassment will result in the issue/PR being closed.

### 7. Package Structure

DevHub uses a monorepo structure under `packages/`:

| Package | Purpose |
|---------|---------|
| `packages/core` | Business logic, GitHub API helpers, mappers, types |
| `packages/components` | Shared React Native / React components |
| `packages/web` | Web app (create-react-app based) |
| `packages/mobile` | React Native mobile app |
| `packages/landing` | Landing page |

When changing `packages/core`, test in the context of `packages/web` or `packages/mobile` that consumes it.

### 8. Reporting Bugs

If you find a bug, open an issue with:

1. **Steps to reproduce** — specific actions that trigger the bug
2. **Expected behavior** — what should happen
3. **Actual behavior** — what happens instead
4. **Environment** — OS, Node version, package versions (`yarn list --depth=0`)

## Getting Help

If you have questions while working on a PR, leave a comment on the PR — we typically respond within a few days.
<!-- Thanks for contributing! -->

