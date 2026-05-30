# 05_PR_CANDIDATES.md — DevHub PR Candidates

## Candidate List

| ID | Title | Type | Linked Issue | Source | Risk | Size | Mergeability | Selected |
|----|-------|------|-------------|--------|------|------|--------------|----------|
| **C-01** | Add defensive nil-checks to GitHub user mappers | Bug | #381, #360, #357 + 15+ dupes | Issue triage | Low | S | High | ✅ |
| **C-02** | Add defensive nil-checks to GitHub events helpers (array access) | Bug | #348 | Issue triage | Low | S | High | ✅ |
| **C-03** | Add error boundary React component | Bug | All crash issues | Quality audit | Low | S | High | ✅ |
| **C-04** | Add .env.example file to web package | Docs | README gap | Quality audit | Low | XS | High | ❌ |
| **C-05** | Expand CONTRIBUTING.md with PR workflow & coding standards | Docs | Quality audit | Quality audit | Low | M | High | ✅ |
| **C-06** | Add Jest test framework and basic smoke tests | CI/Test | Baseline gap | Quality audit | Medium | L | Medium | ❌ |
| **C-07** | Add loading/error/empty state components to screens | UX | Quality audit | Quality audit | Medium | M | High | ✅ |
| **C-08** | Add basic unit tests for GitHub API mappers | Test | Issue triage | Quality audit | Medium | M | High | ✅ |
| **C-09** | Create troubleshooting section in README.md | Docs | README gap | Quality audit | Low | S | High | ❌ |
| **C-10** | Add try/catch + retry logic to GitHub API calls | Bug | All crash issues | Quality audit | Medium | M | Medium | ❌ |

---

## Candidate Details

### C-01: Add defensive nil-checks to GitHub user mappers
- **Type:** Bug fix
- **Linked Issues:** #381, #360, #357, #352, #351, #350, #349, #347, #345 + 15+ duplicates
- **Source:** Issue triage
- **Risk:** Low (defensive nil-checks only, no behavior change)
- **Size:** S (small, targeted)
- **Mergeability:** High (single package, isolated change)
- **Rationale:** The avatar_url crash is the most reported issue in the repo with 20+ occurrences. Fixing mappers (especially `user.ts`, `organization.ts`, `installation.ts`) with comprehensive nil-checks addresses the root cause.
- **Target files:** `packages/core/src/mappers/*.ts`, `packages/core/src/helpers/github/*.ts`

### C-02: Add defensive nil-checks to GitHub events helpers (array access)
- **Type:** Bug fix
- **Linked Issues:** #348
- **Source:** Issue triage
- **Risk:** Low
- **Size:** S
- **Mergeability:** High
- **Rationale:** Fix `q[0].html_url` crash by adding array emptiness checks before indexing
- **Target files:** `packages/core/src/helpers/github/events.ts`, `packages/core/src/helpers/github/notifications.ts`

### C-03: Add error boundary React component
- **Type:** Bug fix / resilience
- **Linked Issues:** All crash issues (#381, #360, etc.)
- **Source:** Quality audit
- **Risk:** Low
- **Size:** S
- **Mergeability:** High
- **Rationale:** Wrapping screens in ErrorBoundary components prevents full-app crashes; shows graceful fallback UI instead of blank screen
- **Target files:** `packages/components/src/components/ErrorBoundary.tsx` (new), wrap screen exports

### C-04: Add .env.example file to web package
- **Type:** Documentation
- **Linked Issues:** None
- **Source:** Quality audit
- **Risk:** Low
- **Size:** XS
- **Mergeability:** High
- **Rationale:** Would help contributors understand required environment variables
- **Reason not selected:** XS size, low impact vs other candidates

### C-05: Expand CONTRIBUTING.md with PR workflow & coding standards
- **Type:** Documentation
- **Linked Issues:** Quality audit findings
- **Source:** Quality audit
- **Risk:** Low
- **Size:** M
- **Mergeability:** High
- **Rationale:** CONTRIBUTING.md is only 48 lines; expanding with PR template, coding standards, commit conventions, and issue triage process improves contributor experience
- **Target files:** `CONTRIBUTING.md`

### C-06: Add Jest test framework and basic smoke tests
- **Type:** CI/Test
- **Linked Issues:** Quality audit — "No test automation"
- **Source:** Quality audit
- **Risk:** Medium (introduces new test framework, requires CI config)
- **Size:** L
- **Mergeability:** Medium (requires yarn add, jest config, ci changes)
- **Reason not selected:** Large refactor; defer to after small wins

### C-07: Add loading/error/empty state components to screens
- **Type:** UX improvement
- **Linked Issues:** Quality audit
- **Source:** Quality audit
- **Risk:** Medium (affects multiple screens)
- **Size:** M
- **Mergeability:** High
- **Rationale:** Consistent loading/error/empty state handling prevents blank-screen crashes and improves UX
- **Target files:** `packages/components/src/components/` (states), screen components

### C-08: Add basic unit tests for GitHub API mappers
- **Type:** Test
- **Linked Issues:** Issue triage (avatar_url bug)
- **Source:** Quality audit
- **Risk:** Medium (new test files, but isolated)
- **Size:** M
- **Mergeability:** High
- **Rationale:** Unit tests for mappers would have caught the avatar_url nil issue; build first tests before larger test investment
- **Target files:** `packages/core/src/mappers/__tests__/` (new)

### C-09: Create troubleshooting section in README.md
- **Type:** Documentation
- **Linked Issues:** README gap
- **Source:** Quality audit
- **Risk:** Low
- **Size:** S
- **Mergeability:** High
- **Reason not selected:** Low impact vs C-05 (CONTRIBUTING.md expansion more valuable)

### C-10: Add try/catch + retry logic to GitHub API calls
- **Type:** Bug fix / resilience
- **Linked Issues:** All crash issues
- **Source:** Quality audit
- **Risk:** Medium (affects network layer)
- **Size:** M
- **Mergeability:** Medium (network interceptor changes)
- **Reason not selected:** Risk of side effects; lower priority than mappers fix

---

## Summary Stats

| Category | Count |
|----------|-------|
| Bug fixes | 4 (C-01, C-02, C-03, C-10) |
| Documentation | 3 (C-04, C-05, C-09) |
| UX/Components | 1 (C-07) |
| Test/CI | 2 (C-06, C-08) |

**Selected for 5-PR plan:** C-01, C-02, C-03, C-05, C-08 (5 highest-priority, highest-confidence candidates)
