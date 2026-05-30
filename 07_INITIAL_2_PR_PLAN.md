# 07_INITIAL_2_PR_PLAN.md — First 2 PRs to Open

## PR #1: Fix avatar_url nil crash in GitHub user mappers

**Branch:** `fix/avatar-url-nil-checks`

### Linked Issues
- #381 ("Cannot read property 'avatar_url' of undefined")
- #360, #357, #352, #351, #350, #349, #347, #345 (all duplicates)

### Target Files
```
packages/core/src/mappers/user.ts
packages/core/src/mappers/organization.ts
packages/core/src/mappers/installation.ts
packages/core/src/helpers/github/shared.ts
packages/core/src/helpers/github/events.ts
packages/core/src/helpers/github/notifications.ts
packages/core/src/helpers/github/url.ts
```

### Implementation Notes

1. **Audit all `.avatar_url` accesses** in `packages/core/src/helpers/github/`:
   - Add `&&` checks or optional chaining (`?.`) before accessing `avatar_url` on any GitHub API user object
   - Ensure fallback to `''` (empty string) or a default avatar URL

2. **Audit all array-index accesses** (`.[0].html_url`, `.[0].avatar_url`):
   - Add `Array.isArray(arr) && arr.length > 0` guards before indexing
   - Or use optional chaining: `arr?.[0]?.html_url`

3. **Audit `packages/core/src/helpers/github/shared.ts`**:
   - This appears to be a central helper — check its role in the crash chain

4. **Do NOT change behavior** — only add nil-checks; no new features

5. **Run lint & type-check before committing:**
   ```bash
   yarn lint
   yarn workspace @devhub/core tsc --noEmit
   ```

### Expected Diff
- Safe getter helpers added or inline `|| ''` fallbacks added to all GitHub user field accesses
- Array accesses guarded with length/optional chaining checks

---

## PR #2: Add unit tests for GitHub API mappers

**Branch:** `test/mapper-unit-tests`

### Linked Issues
- #381 (same root cause — tests would have caught it)
- Quality audit: "No test automation"

### Target Files
```
packages/core/src/mappers/__tests__/
packages/core/jest.config.js  (new, or add to root jest config)
```

### Implementation Notes

1. **Set up Jest in `@devhub/core`:**
   ```bash
   cd packages/core
   yarn add --dev jest @types/jest ts-jest
   echo '{ "jest-preset": "ts-jest" }' > jest.config.js
   ```

2. **Write tests for `user.ts` mapper:**
   ```typescript
   import { fromGitHubUser } from '../mappers/user'

   describe('fromGitHubUser', () => {
     it('returns null for undefined user', () => {
       expect(fromGitHubUser(undefined)).toBe(null)
     })

     it('returns null for user with no id', () => {
       expect(fromGitHubUser({ avatar_url: 'http://...' })).toBe(null)
     })

     it('handles missing avatar_url', () => {
       const result = fromGitHubUser({ id: 1, login: 'test' })
       expect(result?.avatarUrl).toBe('')
     })

     it('handles missing optional fields', () => {
       const result = fromGitHubUser({ id: 1, login: 'test' })
       expect(result?.name).toBe('')
       expect(result?.bio).toBe(null)
       expect(result?.plan).toBe(null)
     })
   })
   ```

3. **Write tests for `organization.ts` and `installation.ts`** similarly

4. **Run tests before opening PR:**
   ```bash
   yarn workspace @devhub/core jest
   ```

5. **Keep tests isolated** — no mocks needed, pure unit tests

### Expected Diff
- `jest.config.js` in `packages/core/`
- `__tests__/user.test.ts`, `__tests__/organization.test.ts`, `__tests__/installation.test.ts`

---

## Two-PR Sequence Rationale

| Order | PR | Why First |
|-------|----|----------|
| **1** | `fix/avatar-url-nil-checks` | Highest urgency — 20+ crash reports, clear problem, small scope |
| **2** | `test/mapper-unit-tests` | Tests the fix from PR #1; builds confidence before wider release |

Both PRs touch the same package (`@devhub/core`) but are logically independent — tests can be added before or after the fix with no conflicts.

---

## Pre-PR Checklist

- [ ] `git checkout -b fix/avatar-url-nil-checks`
- [ ] Run `yarn lint` — no errors
- [ ] Run `yarn workspace @devhub/core tsc --noEmit` — no type errors
- [ ] Test fix locally (if dev environment available)
- [ ] Open PR against `upstream/devhubapp/devhub`
- [ ] Link related issues (#381, #360, #357, etc.)

---

## Notes

- PRs should be opened against **upstream** (`devhubapp/devhub`), not the fork origin
- Branch naming: `{type}/{short-description}` convention matching the repo's apparent simplicity
- Keep PRs small and focused — one logical change per PR
- Include "Fixes #381" or "Closes #381" in PR description to auto-close issues
