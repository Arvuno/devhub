# 06_SELECTED_5_PR_PLAN.md — DevHub Top 5 PR Selection

## Selection Rationale

Top 5 PRs selected by: **impact** (crash fix), **confidence** (clear problem), **size** (manageable scope), and **mergeability** (low risk, isolated changes).

---

## PR #1: C-01 — Fix avatar_url nil crash in GitHub user mappers

| Field | Value |
|-------|-------|
| **Candidate ID** | C-01 |
| **Title** | Add defensive nil-checks to GitHub user mappers |
| **Type** | Bug fix |
| **Risk** | Low |
| **Size** | S |
| **Rationale** | Most reported issue in the repo (20+ duplicates). Root cause: GitHub API returns users with null `avatar_url`. Existing mapper has `user.avatar_url || ''` fallback but crashes still occur — meaning the unsafe access is in call sites *before* the mapper is invoked. Comprehensive nil-checks needed across all mappers and helpers. |
| **Target Files** | `packages/core/src/mappers/user.ts`, `packages/core/src/mappers/organization.ts`, `packages/core/src/mappers/installation.ts`, `packages/core/src/helpers/github/shared.ts` |
| **Expected Outcome** | Zero crashes from `avatar_url` undefined in production |

---

## PR #2: C-02 — Fix array index nil crash in GitHub events helpers

| Field | Value |
|-------|-------|
| **Candidate ID** | C-02 |
| **Title** | Add defensive nil-checks to GitHub events helpers (array access) |
| **Type** | Bug fix |
| **Risk** | Low |
| **Size** | S |
| **Rationale** | Issue #348: `q[0].html_url` crash. GitHub search/activity feeds can return empty or null arrays. Fix array indexing to guard against empty arrays before accessing properties like `html_url`. |
| **Target Files** | `packages/core/src/helpers/github/events.ts`, `packages/core/src/helpers/github/notifications.ts` |
| **Expected Outcome** | No crashes from empty array access |

---

## PR #3: C-03 — Add React Error Boundary components

| Field | Value |
|-------|-------|
| **Candidate ID** | C-03 |
| **Title** | Add React ErrorBoundary component to prevent full-app crashes |
| **Type** | Bug fix / resilience |
| **Risk** | Low |
| **Size** | S |
| **Rationale** | All crash issues result in blank white screens. An ErrorBoundary catches render errors globally and shows a graceful fallback with "Something went wrong" message and a retry button. This is a one-time infrastructure addition that prevents all future uncaught component render errors from taking down the whole app. |
| **Target Files** | `packages/components/src/components/ErrorBoundary.tsx` (new), wrap screen components in `packages/components/src/screens/` |
| **Expected Outcome** | Graceful degradation instead of blank screen on render errors |

---

## PR #4: C-05 — Expand CONTRIBUTING.md with PR workflow and coding standards

| Field | Value |
|-------|-------|
| **Candidate ID** | C-05 |
| **Title** | Expand CONTRIBUTING.md with PR guidelines and coding standards |
| **Type** | Documentation |
| **Risk** | Low |
| **Size** | M |
| **Rationale** | CONTRIBUTING.md is only 48 lines with minimal info. Expanding to include: PR template, commit conventions, coding standards (RN-first, StyleSheet usage), how to run tests, issue triage process, and code of conduct reference. Improves contributor onboarding and sets quality bar for external contributions. |
| **Target Files** | `CONTRIBUTING.md` |
| **Expected Outcome** | Better contributor experience and higher-quality external PRs |

---

## PR #5: C-08 — Add unit tests for GitHub API mappers

| Field | Value |
|-------|-------|
| **Candidate ID** | C-08 |
| **Title** | Add Jest unit tests for GitHub API mappers |
| **Type** | Test |
| **Risk** | Medium |
| **Size** | M |
| **Rationale** | The avatar_url crash should have been caught by a simple unit test: `fromGitHubUser({ id: 1 })` returns `{ avatarUrl: '' }`. Adding test infrastructure (Jest + enzyme/react-testing-library) with mapper tests ensures nil-handling is verified. PR doubles as regression test and documentation of expected behavior. |
| **Target Files** | `packages/core/src/mappers/__tests__/` (new), `jest.config.js` (new or add to root) |
| **Expected Outcome** | Catch nil/undefined cases in mappers before they reach production |

---

## Summary

| # | Candidate | Type | Risk | Size | Top Impact |
|---|-----------|------|------|------|------------|
| 1 | C-01: avatar_url nil checks | Bug | Low | S | 20+ issue reports |
| 2 | C-02: array index nil checks | Bug | Low | S | Prevents #348 |
| 3 | C-03: ErrorBoundary | Resilience | Low | S | All future crashes |
| 4 | C-05: CONTRIBUTING expansion | Docs | Low | M | Contributor quality |
| 5 | C-08: Mapper unit tests | Test | Medium | M | Regression coverage |

---

## What These PRs Addresses

- **All top-bug issues** (20+ duplicates of `avatar_url` crash)
- **Documentation deficit** (minimal contributing docs)
- **Test gap** (no tests for core mappers)
- **Resilience** (no error boundaries in React tree)
- **All low-risk**, isolated, high-confidence changes
