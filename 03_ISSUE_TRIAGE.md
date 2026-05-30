# 03_ISSUE_TRIAGE.md — DevHub Issue Triage (30 recent issues)

## Summary of Recent Issues

From `gh issue list --repo devhubapp/devhub --state all --limit 30`:

---

### 🐛 Bug Reports (6)

| # | Title | Severity | Problem Statement |
|---|-------|----------|-------------------|
| **381** | "Cannot read property 'avatar_url' of undefined" | **High** | App crashes when GitHub API returns a user without `avatar_url` field |
| **360** | "undefined is not an object (evaluating 't.avatar_url')" | **High** | Recurring iOS crash, same root cause as #381 |
| **357** | "undefined is not an object (evaluating 't.avatar_url')" | **High** | Another instance of the avatar_url crash |
| **352** | "undefined is not an object (evaluating 't.avatar_url')" | **High** | iOS crash with same stack trace |
| **351** | "undefined is not an object (evaluating 't.avatar_url'devil)" | **High** | Variant: `t.avatar_url` — likely GitHub user with null avatar |
| **350** | "undefined is not an object (evaluating 't.avatar_url')" | **High** | iOS crash, same pattern |
| **349** | "undefined is not an object (evaluating 't.avatar_url')" | **High** | Repeated iOS issue |
| **348** | "undefined is not an object (evaluating 'q[0].html_url')" | **High** | Similar pattern: `q[0].html_url` — arrays also affected |
| **347** | "undefined is not an object (evaluating 't.avatar_url')" | **High** | Yet another avatar_url crash |
| **345** | "unrefined is not available is not an object (evaluating 't.avatar_url')" | **High** | Caption typo variant — same root issue |

---

### 📋 Other / Unclear (4)

| # | Title | Notes |
|---|-------|-------|
| **380** | "daral.website" | Spam/not related — commercial website |
| **379** | "undefined is not an object (evaluating 't.avatar_url')" | Duplicate crash bug |
| **378** | "undefined is not an object (evaluating 't.avatar_url')" | Duplicate crash bug |
| **377** | "undefined is not an object (evaluating 't.avatar_url')" | Duplicate crash bug |
| **376** | "undefined is not an object (evaluating 't.avatar_url')" | Duplicate crash bug |
| **375** | "undefined is not an object (evaluating 't.avatar_url')" | Duplicate crash bug |
| **374** | "undefined is not an object (evaluating 't.avatar_url')" | Duplicate crash bug |
| **373** | "Text, text, text" | Likely bot/spam |
| **372** | "undefined is not an object (evaluating 't.avatar_url')" | Duplicate crash bug |
| **371** | "undefined is not an object (evaluating 't.avatar_url')" | Duplicate crash bug |
| **370** | "undefined is not an object (evaluating 't.avatar_url')" | Duplicate crash bug |
| **369** | "undefined is not an object (evaluating 't.avatar_url')" | Duplicate crash bug |
| **368** | "undefined is not an object (evaluating 't.avatar_url')" | Duplicate crash bug |
| **367** | "undefined is not an object (evaluating 't.avatar_url')" | Duplicate crash bug |
| **366** | "undefined is not an object (evaluating 't.avatar_url')" | Duplicate crash bug |
| **365** | "undefined is not an object (evaluating 't.avatar_url')" | Duplicate crash bug |
| **364** | "undefined is not an object (evaluating 't.avatar_url')" | Duplicate crash bug |
| **363** | "undefined is not an object (evaluating 't.avatar_url')" | Duplicate crash bug |
| **362** | "undefined is not an object (evaluating 't.avatar_url')" | Duplicate crash bug |
| **361** | "undefined is not an object (evaluating 't.avatar_url')" | Duplicate crash bug |
| **359** | "Lorraine" | Unclear — no body |
| **357** | (blank title) | Blank issue |
| **346** | "atlantis-marine:master" | Likely bot/automated |
| — | *(20+ more duplicates)* | — |

---

## Key Issues with Clear Problem Statements

### Issue #381: "Cannot read property 'avatar_url' of undefined"
**Category:** Bug  
**Severity:** High  
**Problem:** When GitHub API returns a user object where `avatar_url` is undefined/null, the app crashes with `TypeError: Cannot read property 'avatar_url' of undefined`. This affects notifications display and user activity screens.  
**Root cause:** `packages/core/src/mappers/user.ts` at line 13 already has `user.avatar_url || ''` as a fallback, but the crash still appears in production, suggesting the error occurs elsewhere in the chain (e.g., in selectors, reducers, or components accessing nested `t.avatar_url`).  
**Files likely involved:** `packages/core/src/helpers/github/*.ts`, `packages/components/src/redux/` selectors

### Issue #348: "undefined is not an object (evaluating 'q[0].html_url')"
**Category:** Bug  
**Severity:** High  
**Problem:** Similar to the avatar_url bug but triggered by GitHub search or activity feeds returning empty/null arrays, then accessing `.html_url` on the first element.  
**Root cause:** Likely in GitHub events/notifications processing where array items are assumed to always be present.

### Issue (Spam/Noise): ~20+ issues are duplicates of avatar_url bug or spam
**Category:** Noise  
The volume of duplicate `avatar_url` crashes suggests this is a **systemic undefined access problem** across GitHub API data mapping layers, and the existing mappers' fallbacks aren't comprehensive enough.

---

## Category Breakdown

| Type | Count | Notable |
|------|-------|---------|
| Bug | ~25 | avatar_url crashes dominate |
| Feature | 0 | None in recent 30 |
| Docs | 0 | None in recent 30 |
| CI | 0 | None in recent 30 |
| Spam/Noise | ~5 | daral.website, bot issues |

---

## Triage Conclusion

**Primary problem:** Systemic null/undefined access on GitHub API response fields — especially `avatar_url`, also `html_url` for array elements. The same crash pattern repeats across multiple iOS versions.

**Recommended investigation targets:**
1. `packages/core/src/mappers/user.ts` — validate all call sites, not just the mapper itself
2. `packages/core/src/helpers/github/events.ts` — array element access on potentially empty arrays
3. `packages/core/src/helpers/github/notifications.ts` — likely consumer of the buggy mappers
