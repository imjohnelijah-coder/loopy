# Graph Report - loopy  (2026-12-11)

## Corpus Check
- 46 files · ~48,459 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 4 file(s) not represented in the graph (top: (none) 2, .example 1, .jsonc 1)

## Summary
- 503 nodes · 821 edges · 30 communities (24 shown, 6 thin omitted)
- Extraction: 99% EXTRACTED · 1% INFERRED · 0% AMBIGUOUS · INFERRED: 9 edges (avg confidence: 0.81)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `75966cbd`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- script.js
- check.mjs
- index.test.js
- Loop Library (legacy alias)
- Loopy
- auth-votes.js
- loop-routes.js
- index.js
- loop-routes.test.js
- import-bootstrap.mjs
- render-loops.js
- Loop Library
- scripts
- VoteStore
- SEO/GEO audit — 2026-06-19
- applySort
- beginGithubLogin
- loadVotes
- initializeFormProtection
- normalize
- 2026-07-03
- interface
- interface
- signals-forwardfuture-ai-redirect/package.json
- signals.forwardfuture.ai redirect
- setTurnstilePending
- vercel.json
- formatRetryHint

## God Nodes (most connected - your core abstractions)
1. `handleRequest()` - 24 edges
2. `handleAuthVoteRoute()` - 19 edges
3. `LoopValidationError` - 19 edges
4. `handleAdminRequest()` - 17 edges
5. `handleLoopRoute()` - 15 edges
6. `Loop Library (legacy alias)` - 14 edges
7. `Loopy` - 14 edges
8. `normalizeLoopDocument()` - 13 edges
9. `RequestError` - 12 edges
10. `renderLoopPage()` - 12 edges

## Surprising Connections (you probably didn't know these)
- `githubSession()` --calls--> `handleAuthVoteRoute()`  [EXTRACTED]
  loop-library/worker/test/auth-votes.test.js → loop-library/worker/src/auth-votes.js
- `handleRequest()` --calls--> `handleAuthVoteRoute()`  [EXTRACTED]
  loop-library/worker/src/index.js → loop-library/worker/src/auth-votes.js
- `handleLoopRoute()` --calls--> `catalogObject()`  [EXTRACTED]
  loop-library/worker/src/loop-routes.js → loop-library/worker/src/render-loops.js
- `handleLoopRoute()` --calls--> `injectHomepage()`  [EXTRACTED]
  loop-library/worker/src/loop-routes.js → loop-library/worker/src/render-loops.js
- `handleLoopRoute()` --calls--> `renderHomepageFallback()`  [EXTRACTED]
  loop-library/worker/src/loop-routes.js → loop-library/worker/src/render-loops.js

## Import Cycles
- None detected.

## Communities (30 total, 6 thin omitted)

### Community 0 - "script.js"
Cohesion: 0.04
Nodes (39): authError, categoryFilters, clearFiltersButton, emptyState, form, formApiMeta, formStartedAt, formStatus (+31 more)

### Community 1 - "check.mjs"
Cohesion: 0.05
Nodes (38): concurrency, cancel-in-progress, group, jobs, verify, name, on, pull_request (+30 more)

### Community 2 - "index.test.js"
Cohesion: 0.08
Nodes (12): FormGuard, jsonResponse(), githubSession(), makeEnv(), MemoryCatalogNamespace, MemoryVoteNamespace, makeEnv(), MemoryGuardNamespace (+4 more)

### Community 3 - "Loop Library (legacy alias)"
Cohesion: 0.05
Nodes (32): Inspect the loop, Loop Doctor, Repair the loop, Debrief a Loop Run, Diagnose from evidence, Return the debrief, Convert the best candidate, Inspect the evidence (+24 more)

### Community 4 - "Loopy"
Cohesion: 0.05
Nodes (32): Inspect the loop, Loop Doctor, Repair the loop, Debrief a Loop Run, Diagnose from evidence, Return the debrief, Convert the best candidate, Inspect the evidence (+24 more)

### Community 5 - "auth-votes.js"
Cohesion: 0.15
Nodes (35): absoluteReturnTo(), authBridge(), authErrorUrl(), base64Url(), base64UrlBytes(), callbackUrl(), canonicalOrigin(), escapeHtml() (+27 more)

### Community 6 - "loop-routes.js"
Cohesion: 0.17
Nodes (28): adminError(), assertUniqueCatalogFields(), authorized(), CACHE_HEADERS, catalogFetch(), handleAdminRequest(), jsonResponse(), nonNegativeInteger() (+20 more)

### Community 7 - "index.js"
Cohesion: 0.16
Nodes (29): assertConfigured(), bindIdempotency(), callGuard(), checkIdempotencyBinding(), checkRateLimit(), fetch(), FORM_DEFINITIONS, getCorsHeaders() (+21 more)

### Community 8 - "loop-routes.test.js"
Cohesion: 0.13
Nodes (13): assertActivationCatalog(), assertCatalogIntegrity(), CatalogConflictError, chainRevisionDigest(), jsonResponse(), LoopCatalog, withoutStatus(), catalogSupportLoop() (+5 more)

### Community 9 - "import-bootstrap.mjs"
Cohesion: 0.10
Nodes (15): endpoint, [output], digest, endpoint, [file, ...flags], loops, payload, endpoint (+7 more)

### Community 10 - "render-loops.js"
Cohesion: 0.20
Nodes (24): catalogResponse(), textResponse(), categoryLabel(), catalogObject(), escapeHtml(), escapeXml(), formatDate(), hereNowCredit() (+16 more)

### Community 11 - "Loop Library"
Cohesion: 0.09
Nodes (21): Adding or editing loops, Authenticated voting, Deployment, Loopy Repository Operating Rules, Protected forms, Configure voting, Discover loops from your work, Explore or contribute (+13 more)

### Community 12 - "scripts"
Cohesion: 0.13
Nodes (15): devDependencies, wrangler@4.103.0, name, private, scripts, check, deploy, dev (+7 more)

### Community 13 - "VoteStore"
Cohesion: 0.39
Nodes (3): jsonResponse(), normalizeCounts(), VoteStore

### Community 14 - "SEO/GEO audit — 2026-06-19"
Cohesion: 0.29
Nodes (6): Crawl results, Current stop state, Ranked gaps and actions, Scope and frozen query set, Search and answer-engine baseline, SEO/GEO audit — 2026-06-19

### Community 15 - "applySort"
Cohesion: 0.38
Nodes (7): applyCategory(), applySort(), compareFeatured(), compareNewest(), compareOldest(), comparePopular(), readUrlState()

### Community 16 - "beginGithubLogin"
Cohesion: 0.29
Nodes (7): beginGithubLogin(), createLoginDialog(), oauthNonce(), showCopyFallback(), showLoginDialog(), showToast(), voteLoginUrl()

### Community 17 - "loadVotes"
Cohesion: 0.33
Nodes (7): clearViewerVoteSelection(), clearVoteSessionToken(), loadVotes(), readVoteSessionToken(), renderVoteAccount(), setVotingUiVisible(), updateVoteControls()

### Community 18 - "initializeFormProtection"
Cohesion: 0.33
Nodes (6): initializeFormProtection(), loadTurnstile(), renderTurnstile(), setFormStatus(), setProtectedButtonsDisabled(), setWeeklyStatus()

### Community 19 - "normalize"
Cohesion: 0.33
Nodes (6): normalize(), rowSearchText, rowTitle(), syncPromptToggle(), syncVisiblePromptToggles(), updateLibrary()

### Community 20 - "2026-07-03"
Cohesion: 0.40
Nodes (4): 2026-07-03, Added, Changelog, Security

### Community 21 - "interface"
Cohesion: 0.40
Nodes (4): interface, default_prompt, display_name, short_description

### Community 22 - "interface"
Cohesion: 0.40
Nodes (4): interface, default_prompt, display_name, short_description

### Community 25 - "setTurnstilePending"
Cohesion: 0.67
Nodes (3): resetTurnstile(), setTurnstilePending(), setTurnstileUnavailable()

## Knowledge Gaps
- **6 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `handleAuthVoteRoute()` connect `auth-votes.js` to `index.test.js`, `index.js`?**
  _High betweenness centrality (0.020) - this node is a cross-community bridge._
- **Should `script.js` be split into smaller, more focused modules?**
  _Cohesion score 0.041666666666666664 - nodes in this community are weakly interconnected._
- **Should `check.mjs` be split into smaller, more focused modules?**
  _Cohesion score 0.047619047619047616 - nodes in this community are weakly interconnected._
- **Should `index.test.js` be split into smaller, more focused modules?**
  _Cohesion score 0.07692307692307693 - nodes in this community are weakly interconnected._
- **Should `Loop Library (legacy alias)` be split into smaller, more focused modules?**
  _Cohesion score 0.05263157894736842 - nodes in this community are weakly interconnected._
- **Should `Loopy` be split into smaller, more focused modules?**
  _Cohesion score 0.05263157894736842 - nodes in this community are weakly interconnected._
- **Should `auth-votes.js` be split into smaller, more focused modules?**
  _Cohesion score 0.14603174603174604 - nodes in this community are weakly interconnected._