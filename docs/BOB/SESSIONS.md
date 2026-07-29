# IBM Bob Session Log

Dated record of each distinct IBM Bob development session. Entries are derived from
the git commit history, commit messages, and embedded git note provenance records.
Sessions are listed in chronological order.

---

## Session 1 — 2026-07-18: Repository Bootstrap

**Tool:** IBM Bob (Agent mode)
**Objective:** Extract the verified final implementation blueprint and create the
complete Ghost Audience repository from scratch.
**Blueprint section:** All 195 canonical file sections.

**Files created:** Entire monorepo — `apps/studio/`, `packages/contracts/`,
`packages/domain/`, `packages/parser/`, `packages/test-fixtures/`, `migrations/`,
`docs/`, `.github/`, configuration roots.

**Resulting commit:** `2c0a367` — `chore: bootstrap canonical Ghost Audience blueprint`

**Notes:** Bob interpreted the 15,883-line verified blueprint FAQ document
(`GHOST_AUDIENCE_FINAL_IMPLEMENTATION_BLUEPRINT_FAQ_VERIFIED.md`) and materialized
all canonical source files, tests, configurations, and documentation in a single
session. This commit is the foundation of the entire submission.

---

## Session 2 — 2026-07-18: Toolchain and Workspace Hardening

**Tool:** IBM Bob (Agent mode)
**Objective:** Repair toolchain defects discovered after the initial bootstrap.
**Blueprint section:** ADR 0001 (Bootstrap Corrections).

**Key work performed by Bob:**
- Added missing `tsconfig.json` files for `@ghost-audience/domain`,
  `@ghost-audience/contracts`, and `@ghost-audience/parser`.
- Resolved TypeScript 6/7 compatibility, `skipLibCheck` strategy, and
  duplicate-global-library conflicts.
- Removed unsupported `baseUrl`/path aliases from TypeScript 7.
- Corrected Biome cognitive-complexity ceiling, literal-key preference, and
  `noImportantStyles` rule.
- Fixed Markdown and Fountain parser section-offset invariant.
- Added Unicode combining-mark word-count support.
- Set up pnpm build policy, pinned dependency install scripts.
- Created the missing test-fixtures manifest and fixture response.

**Resulting commit:** `5ebfd8d` — `chore: stabilize workspace tooling and local configuration`

---

## Session 3 — 2026-07-18: Domain Engine and Test Coverage

**Tool:** IBM Bob (Agent mode)
**Objective:** Harden the no-hindsight analysis engine and reach the coverage gate.

**Key work performed by Bob:**
- Repaired the no-hindsight prefix-chain invariant.
- Fixed analysis-state branching and exact-quote fallback.
- Added fast-check property tests for replay and prefix hashes.
- Added targeted no-hindsight, persistence, and analysis-state branch coverage.
- Wired PWA registration and shared download helper.
- Corrected the submission workflow's browser-test command.

**Resulting commit:** `f40b8da` — `fix: harden no-hindsight analysis and recovery workflow`

---

## Session 4 — 2026-07-18: Deterministic Verification

**Tool:** IBM Bob (Agent mode)
**Objective:** Complete the full deterministic test matrix.

**Key work performed by Bob:**
- Added local D1 migration automation for browser tests.
- Added cross-tab-safe resume behavior and recovery controls.
- Corrected WCAG AA contrast and accessible-name issues.
- Added the Python evaluation test suite with `uv.lock`.
- Verified the 16-test Playwright matrix: Chromium, Firefox, WebKit, and mobile.

**Resulting commit:** `c46da81` — `test: complete deterministic verification coverage`

---

## Session 5 — 2026-07-18: Cloudflare Fixture Deployment

**Tool:** IBM Bob (Agent mode)
**Objective:** Deploy the Worker to Cloudflare and verify fixture-mode operation.

**Key work performed by Bob:**
- Added GitHub remote and pushed complete `main` history.
- Authored D1 migration, secret configuration, and deployment verification steps.
- Corrected the GitHub Actions browser-install command and upgraded to Node 24.
- Documented deployment evidence in `docs/DEPLOYMENT_RECORD.md`.

**Resulting commit:** `9011f02` — `chore: prepare verified Cloudflare fixture deployment`

---

## Session 6 — 2026-07-18: Experience Rebuild

**Tool:** IBM Bob (Agent mode)
**Objective:** Replace the multi-page setup with the product's one-input promise.

**Key work performed by Bob:**
- Replaced multi-page setup with a single content composer.
- Added TXT, Markdown, and Fountain file import.
- Added automatic plain-prose segmentation.
- Consolidated questions, clarity risks, reaction journey, learned facts, evidence,
  intent review, and exports into one Results workspace.
- Rebuilt the responsive visual system and all journey states.
- Added the shared idempotent analysis controller.
- Added the deterministic exact-quote fallback for invalid model output.
- Rebuilt the product around the Iron Crag live narrative.
- Added the bounded Cloudflare Workers AI continuity path.
- Verified the live custom-domain deployment.

**Resulting commits:**
- `6ee5cc7` — `feat: rebuild the audience analysis experience`
- `6fdd3d2` — `fix: keep live audience analysis moving`
- `aeda4e0` — `test: harden the rebuilt creator journey`
- `cf80c00` — `fix: target the production Llama runtime`
- `7f23c55` — `fix: deliver a resilient AI audience read`
- `e4c74af` — `docs: record the verified production release`
- `beda893` — `test: keep browser gate on local bindings`

---

## Session 7 — 2026-07-21: README and SVG Assets

**Tool:** IBM Bob (Agent mode)
**Objective:** Write the public README and create all visual assets for GitHub.
**Git note evidence:** Three git notes (`b072956`, `9c652cb`, `c472ddd`) record
Bob's own tool-call provenance for this work.

**Key work performed by Bob:**
- Authored all SVG brand assets: banner, logo, flow diagram, architecture diagram.
- Wrote the complete README from scratch using `write_file` (32 line-level operations
  recorded in git note `b072956` on commit `ae1b7fb`).
- Polished SVG rendering for GitHub display using `apply_diff` (recorded in git
  note `9c652cb` on commit `8a860fb`).
- Rewrote the README in plain, conversational human voice using `write_file` (29
  line-level operations recorded in git note `c472ddd` on commit `29ab96a`).

**Git note verification:**
```bash
git show b072956   # 32 write_file operations — README initial authoring
git show 9c652cb   # apply_diff — README polish pass
git show c472ddd   # 29 write_file operations — README human-voice rewrite
```

**Resulting commits:**
- `ae1b7fb` — `docs: add animated SVG assets and rebuild README for GitHub showcase`
- `8a860fb` — `docs: rebuild SVG assets and badges in Ghost Audience brand identity`
- `3217dac` — `docs: remove invalid CSS rule from banner SVG style block`
- `ef209aa` — `docs: fix SVG assets for GitHub rendering`
- `a6adfff` — `docs: restore v1 SVG structure with Ghost Audience brand colors and logo`
- `29ab96a` — `docs: rewrite README in plain, human voice`

---

## Session 8 — 2026-07-22: Long Input and Recovery Hardening

**Tool:** IBM Bob (Agent mode)
**Objective:** Diagnose and fix the 5,000-word capacity failures.

**Key work performed by Bob:**
- Diagnosed the `ConstraintError` as a global model-ID collision, not an input-length
  issue.
- Canonicalized all model IDs at the trust boundary.
- Scoped IndexedDB event keys to the run without requiring a migration.
- Added sequential duplicate-question handling and canonical assumption aliases.
- Grounded the deterministic preview provider in arbitrary content.
- Added automatic Workers AI routing at the watsonx safety ceiling.
- Added capacity, collision, recovery, storage-message, provider-fallback, and
  token-budget regression tests.
- Pinned patched `fast-uri` and `sharp` after high-severity advisories.

**Resulting commits:**
- `d90035e` — `fix: make long audience reads collision safe`
- `76c75b4` — `fix: bound evidence in provider recovery`
- `37342d1` — `fix: continue reads past the primary model budget`
- `fe38eb0` — `test: cover token budget continuity`
- `b6e9ef6` — `chore: patch audited transitive dependencies`
- `827ebef` — `docs: record long input recovery`

---

## Session 9 — 2026-07-27: Hackathon Demo Preparation and Final Audit

**Tool:** IBM Bob (Agent mode)
**Objective:** Prepare all submission materials and perform the final security audit.

**Key work performed by Bob:**
- Wrote the judge-oriented three-minute video script aligned to all five judging
  criteria (Technical Execution, Innovation, Challenge Fit, Feasibility, Impact).
- Authored the submission checklist, project page copy, IP and asset ledger,
  eligibility self-check, SkillsBuild requirement, and Bob evidence standard.
- Resolved two new high-severity advisories: migrated React Router DOM 7.18.1 to
  React Router 8.3.0 and pinned `brace-expansion` 5.0.8.
- Revalidated with zero-advisory audit, 97 tests, production build, and 16 browser
  checks.
- Removed a Firefox reload timing race from the recovery test.

**Resulting commits:**
- `ec1d957` — `docs: craft three-minute hackathon demo script`
- `153a624` — `fix: resolve newly published dependency advisories`
- `f7347d9` — `docs: record demo-ready production release`
- `9892c22` — `docs: align demo script with final video`

---

## Summary

| Session | Date | Commits | Primary Bob activity |
|---|---|---|---|
| 1 | 2026-07-18 | `2c0a367` | Full repository bootstrap (195 files) |
| 2 | 2026-07-18 | `5ebfd8d` | Toolchain and workspace hardening |
| 3 | 2026-07-18 | `f40b8da` | Domain engine and test coverage |
| 4 | 2026-07-18 | `c46da81` | Deterministic verification matrix |
| 5 | 2026-07-18 | `9011f02`+ | Cloudflare fixture deployment |
| 6 | 2026-07-18 | `6ee5cc7`–`beda893` | Experience rebuild and live verification |
| 7 | 2026-07-21 | `ae1b7fb`–`29ab96a` | README and SVG assets (git notes present) |
| 8 | 2026-07-22 | `d90035e`–`827ebef` | Long input and recovery hardening |
| 9 | 2026-07-27 | `ec1d957`–`9892c22` | Demo preparation and final audit |

Bob was the only development tool used to produce substantive code, documentation,
tests, and configuration changes. No external agent, copilot, or code-generation
service other than IBM Bob was used during the development of this submission.

## A Note on What Is Missing

This session log was assembled after the fact from the git history and the git note
provenance records that Bob embedded in commits. It is not a complete diary of every
Bob interaction during the project.

The reality is that development happened quickly and under pressure. There were many
more exchanges with Bob that never got written down as a named session at the time —
mid-session course corrections, exploratory architecture questions, clarifying
iterations on a piece of logic, prompt tweaks when a model response needed reworking.
None of that disappeared; it all ended up in the code and commits. But it was not
captured in a structured log because stopping to write one while also trying to ship
was not realistic.

That omission is a genuine regret. The sessions documented above are the recoverable
record, not the whole record. The full extent of Bob's involvement across the nine
development days was greater than what nine session entries can convey. The code,
the test suite, and the deployed application are the real evidence of the scale of
that work.
