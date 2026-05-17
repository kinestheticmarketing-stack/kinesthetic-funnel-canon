# STATE_OF_PROJECT.md

Last updated: Phase 2.6 formal closure, 2026-05-11.

This is the live source-of-truth for what's shipped, what's in flight,
and what's queued. Update it at the close of every kickoff.

---

## Operating Model

The four-role Calibrated Stack is the locked operating model for this
project:

- **Director** (Omar) — owns the project, exercises taste, gates ship
  decisions, adjudicates contested flags.
- **Architect** (chat AI) — brainstorms, drafts kickoffs, makes
  recommendations, writes documentation. Does not execute code.
- **Executor** (Claude Code) — receives kickoffs, executes work, runs
  tests, reports back. Does not architect.
- **Auditor** (separate chat AI) — performs adversarial review of
  kickoffs before they fire and Final Reports after they return.
  Operates in isolation from the Architect's context.

Reference canon docs (in calibrated-design-canon repo):

- `METHODS/AUDITOR_PROTOCOL.md` — Auditor role spec
- `METHODS/AUDITOR_PRIMING_TEMPLATE.md` — Auditor priming procedure
  for fresh chats
- `METHODS/ARCHITECT_DISCIPLINE.md` — Architect-side workflow
  discipline rules (Patterns 1-5 from Phase 2.6 retro)

For high-stakes work (public-facing surfaces, backend infrastructure,
irreversible actions, email sequences, schema work, phase-boundary
closeouts, pre-deploy Final Reports), the Architect routes kickoffs
through the Auditor before firing. For low-stakes work (CSS tweaks,
copy edits within an already-audited surface, internal doc updates,
reversible-in-two-minutes changes), Auditor review is skipped per
the canon's low-stakes rule.

---

## Current State — Post Phase 2.6 Step 2 (Architectural Closeout)

Step 2 finished the consolidation pass that began with Step 1's prose
hygiene. The codebase is now production-ready in the architectural
sense: single sources of truth for shared resources, smoke tests
covering every locked surface, and a deploy checklist that makes
Phase 3 launch unsurprising.

### Step 2 architectural cleanup (landed 2026-05-07)

- **Em-dash fix** in the locked leak card (`backend/ai-visibility.js`
  line 86, mature_high top_results=0 variant). The lowercase
  `${competitor_archetype}` resolution now reads natural mid-sentence
  instead of starting a new sentence with "The lowball bidder..."
- **`REPORT_FROM_EMAIL` / `REPORT_FROM_NAME`** env vars added,
  matching the existing `PLF_FROM_*` pattern. `email-sender.js` now
  reads them with the same fallback discipline as the rest of the
  codebase.
- **`htmlToText` deduplicated** to `backend/lib/html-to-text.js`.
  Both `email-sender.js` and `plf-sender.js` import the shared helper
  instead of carrying near-identical regex strippers.
- **`report-builder.js` routes through `getVariables()`** for agency
  identity values. The previous `process.env.AGENCY_*` reads were
  replaced with `vars.agency_name` / `vars.agency_metro` /
  `vars.agency_url`, giving a single resolution path with the rest
  of the templating system. MD5-verified bit-identical output before
  and after the change against a sample lead fixture.
- **`/playbook` backend handler kept and flagged.** It's reachable in
  dev when `BASE_URL=http://localhost:3002` (the default) — the
  report email's "GET THE PLAYBOOK" link points at the backend port.
  In production, Nginx routes `/playbook` to the SPA, so the backend
  handler becomes dev-only convenience. Logged in
  `PHASE_3_DEPLOY_CHECKLIST.md` §7 for a future cleanup pass.
- **`/api/agency-config` endpoint** is now the single source of truth
  for agency identity across frontend and backend. The SPA's
  `frontend/src/lib/agency.ts` fetches on module load and mutates
  the exported object in place; if the backend is unreachable, the
  fallback constants stay in effect. No more drift between Vite
  build-time `VITE_AGENCY_*` and backend `AGENCY_*`.
- **`capitalize()` helper** added to `backend/lib/variable-resolver.js`
  and exported. Forward infrastructure for future Sabri-voice
  surfaces where a lowercase variable lands at sentence start.
  Em-dash fix in Patch 0 already handles the one current case.

### Test infrastructure (landed 2026-05-07)

- `backend/package.json` now exposes `npm test` via Node's built-in
  `node:test` runner (zero new dependencies). Original
  `node test-flow.js` integration script renamed to `npm run test:flow`.
- `backend/tests/` directory with three smoke-test files plus a
  shared fixture:
  - `_fixtures.js` — sample lead + helpers for unresolved-template
    detection and possessive-bug detection.
  - `email-templates.test.js` — welcome and PLF #1: render with
    sample lead, locked-prose markers present (`somebody's wife
    brought brownies`, `Comic Sans`, `1998`, `By 2028`), zero
    unresolved `${...}` literals, subjects + preheaders correct.
  - `report.test.js` — War Room Report build pipeline: GET PLAYBOOK
    card present, meta-variant Quick Win renders, locked leak-card
    markers present in source (`ghost in the room`, `Three moves,
    in order`, `got picked instead`, `Every week you wait`),
    em-dash fix verified in source, zero unresolved literals, zero
    possessive bugs, zero FIX IT references in non-praise reports.
  - `variable-resolver.test.js` — `getVariables()` returns the full
    expected key set for a sample lead; `extractFirstName()` edge
    cases (single-letter local rejected, generic prefixes rejected,
    `+` suffix stripped, null-safe); city + industry dictionary
    fallbacks; source label resolution for known + unknown sources;
    agency vars resolve from env or fallback; `capitalize()` works.
- 45 backend tests + 18 frontend tests = **63 total**, all passing.
  Run via `npm test` from `backend/` and `frontend/` respectively.
  Tests must pass before any Phase 3 deploy. (Pre Phase 2.6
  remediation: 39 backend tests. Step 1 added 5 backend tests + 1
  frontend smoke test. Step 2 added 1 backend regression test
  (TEST 8A: PLF #1 directional-timeframe) + 17 frontend tests
  (6 prompt-builder unit, 9 Builder component, 2 Tools index).)

### Dev workflow (landed 2026-05-10)

- Use `npm run dev` from `backend/` during development. Auto-reloads
  on file changes (nodemon-managed). `npm start` remains the
  production-style entrypoint (single `node server.js` invocation,
  no reload).
- Motivation: stale-process bug surfaced as a 502 on 2026-05-09 —
  the backend process kept running an old code version after a
  refactor. `npm run dev` prevents recurrence.

### Phase 2.6 retroactive audit (landed 2026-05-10)

Phase 2.6 retroactive audit (2026-05-10): Four customer-facing
surfaces (Welcome, PLF #1, War Room Report locked sections, Idle
Hero) reviewed by Auditor. All returned PASS-WITH-FLAGS.
Remediation kickoff Step 1 (v3 final, Auditor: PASS) addressed all
flagged items via surgical edits + canon updates + stats
re-verification. Step 2 (Meta Description Builder build) pending
separate kickoff after pre-audit of Builder copy.

**Surgical edits landed:**
- Welcome email: removed falsifiable "80% of your competitors"
  claim → "most of your competitors"; updated "out of business
  for two years" → "out of business for years" (avoids
  silent-aging error).
- PLF #1: reduced "elsewhere — and not gradually" em-dash to
  period+capital ("elsewhere. Not gradually."). H1 ("1.2%.")
  pattern + position parity with welcome.js verified (already
  correct; no edit needed).
- Idle Hero: trust ping #1 generalized from named-engine list
  ("ChatGPT, Perplexity, Claude, Gemini") to engine-agnostic
  framing ("the AI engines customers actually use") — survives
  future engine churn without copy edit. Footer empty-source
  rendering already correct via JS ternary; no edit applied.

**Canon updates landed:**
- COPY_VOICE.md §17: added structural note on locked-phrase
  variants + variant-approval constraint. Friction-killer entry
  upgraded to variant-keyed form (full + compressed). Compressed
  form documented as canonical for CTA cards / short callouts.
- COPY_VOICE.md §2: added meta-use exception subsection
  permitting banned phrases ONLY as explicit negative-example
  quotes.
- COPY_VOICE.md §20: SOCi 1.2% and BrightLocal 6%→45% stats
  re-verified against 2026 source publications. Source URLs,
  access state, and last-verified date (2026-05-10) recorded
  per §19 fact-checking discipline. No material change detected;
  methodology unchanged on both. Detail entries added below the
  catalog table.

**Phase 3 readiness note:** All 4 originally-audited customer-facing
surfaces Auditor-remediated. Re-audit required after this Step 1
kickoff lands — modified surfaces go BACK through the Auditor before
Phase 3 deploy.

**Phase boundary note (Meta Description Builder):** Meta Description
Builder originally scheduled for Phase 2.7; forward-pulled into
Phase 2.6 remediation (Step 2) because three customer-facing
surfaces reference /tools/meta-description and removing references
would weaken the surfaces. Decision documented per Director
(Option C: build the tool properly rather than remove references).

**Unresolved Auditor flags — backlog:**
- Frontend test runner: Vitest configured 2026-05-10. Smoke test
  in `frontend/src/__tests__/smoke.test.tsx`. Run via `npm test`
  from `frontend/`.

**Step 1 Director adjudication landed 2026-05-10:**

- §3 em-dash policy clarified (main-body-only scope; signature, P.S.,
  structural H2s have separate budgets).
- §20 enriched with SOCi 2026 LVI multi-engine breakdown
  (ChatGPT 1.2%, Gemini 11%, Perplexity 7.4%, Google 3-pack 35.9%).
- Vitest configured in frontend/ — automated frontend test coverage
  now available.

Phase 2.6 Step 1 closed. Phase 2.6 Step 2 (Meta Description Builder)
up next: Builder copy drafted in chat → pre-audited as standalone
artifact → Step 2 kickoff drafted with frontend test coverage assumed
available → fire.

**Step 2 (Meta Description Builder build) landed 2026-05-10:**

- `/tools/meta-description` live with Auditor-passed copy (v2)
- `/tools` index page rewritten with 1 live tool + 4 coming-soon
  placeholders
- Routing wired with correct match order (specific
  `/tools/meta-description` before the `/tools/*` wildcard catch)
- `sitemap.xml` updated (new `/tools/meta-description` entry,
  `/tools` entry refreshed with `lastmod`)
- Per-route meta robots + title + description wired via expanded
  `useRouteMeta` hook
- Secondary CTAs route to distinct destinations
  (`/scan` vs `/playbook`) with consistent source attribution
  (`source=tools-meta-description`)
- 18 new tests (17 frontend + 1 backend regression)
- PLF #1 6-week CTR claim softened to "the coming weeks"
  (Step 1 deferred Auditor flag now closed)

Phase 2.6 fully closed. All Step 1 + Step 2 deliverables landed and
Auditor-verified. Phase 3 deploy unblocked from the Auditor side;
remaining Phase 3 readiness items are external (VPS provisioning,
DNS, SendGrid domain verification, Improvmx alias).

**Phase 4+ backlog — Lead segmentation by source** (Director-approved):

Differentiated PLF content paths per lead entry source. Current
funnel captures source attribution via URL params (per the
multi-source attribution architecture pattern) but doesn't yet
branch PLF content on segment.

Builder ships with distinct CTA destinations (`/scan` vs `/playbook`)
carrying `source=tools-meta-description`. This preserves source
attribution at the entry point. The downstream branching logic is
the work this backlog item captures.

Director session pending to define:

- Which sources matter as segments (`tools/*` vs QR attribution
  vs paid vs organic vs partner)
- What differentiated content looks like per segment (PLF framing,
  War Room Report greeting, /sprint pitch angle)
- Backend variable resolver changes to expose segment as a
  first-class variable
- PLF template refactor to branch on segment
- Test infrastructure for segment-specific renders

Pre-work: lock segments + define differentiated content. Build work:
2-4 hours Claude Code + copy iteration. NOT pre-Phase-3-deploy
required.

**Phase 3+ backlog — Routing `/tools/*` wildcard refinement:**

Current `/tools/*` fallback renders ToolsIndex for any unmatched
route under `/tools`. Creates duplicate-content risk for SEO (same
index page at multiple URLs).

Two cleaner long-term patterns:

- `/tools/*` → 301 redirect to `/tools` (single canonical URL)
- `/tools/*` → real 404 page (project doesn't have one yet)

Phase 3+ task: implement either pattern + add a project-wide 404
page if pursuing the second option.

**Phase 2.6 formally closed 2026-05-11.** Final Auditor PASS achieved
on closeout re-verification. All Step 1 + Step 2 deliverables landed
and Auditor-verified across nine total audit gates. 66 tests passing
(45 backend + 21 frontend). Retro published at
`calibrated-design-canon/RETROSPECTIVES/phase-2.6-kinesthetic.md`.

### Phase 3 readiness (landed 2026-05-07)

- `PHASE_3_DEPLOY_CHECKLIST.md` created at the project root. Sections:
  local environment audit, VPS environment target, full env-var
  inventory grouped by category, pre-deploy checklist, post-deploy
  validation, rollback plan, follow-up surfaces, and a silent-failure
  audit covering 15 backend surfaces. No genuinely-dangerous findings.
  Two cheap pre-launch hardenings recommended (PLF retry counter,
  process-level unhandled-rejection logger) — neither is a deploy
  blocker.

**Phase 3 deploy-ready from the Auditor side.** Remaining readiness
items are external infrastructure: VPS provisioning, DNS
configuration, SendGrid domain verification, Improvmx alias setup.
Internal coverage-gap test additions and sitemap-generator decisions
are tracked in the existing Phase 3 backlog.

### PLF Email Sequence — COMPLETE (2026-05-12)

All four PLF emails Auditor-passed at copy-lock and 
implementation-shipped:

- PLF #1: "1.2%." (Opportunity — established 1.2% problem)
- PLF #2: "The shortlist." (Transformation — what crossing 
  over looks like)
- PLF #3: "Five steps." (Ownership — adaptive 5-step 
  playbook, three score_band variants)
- PLF #4: "The pitch." (Pitch — adaptive done-for-you 
  offer, three score_band variants, $1,997 / 90-day / 
  same-or-lower refund)

Sequence operational. 70/70 backend tests pass. Header 
separator harmonized across all four PLFs (·). §17 canon 
extended with PLF title sequence, adaptive badge labels, 
score_band thresholds, friction-killer variant, pitch 
P.S. structure, and shortlist-query construction.

Phase 2.6 remaining work: /sprint sales letter (PLF #4 
BOOK destination), Playbook landing page refresh, War 
Room Report greeting + REASSESS card + footer, Quick Win 
and leak card variants, real homepage build.

---

## Current State — Post Phase 2.6 Consolidation

### Locked

- 8 copy surfaces locked at Sabri Suby voice register:
  - Funnel idle hero (`/scan`)
  - Calibration questions (Q1-Q5, including localStorage-aware Q5)
  - Reveal screen (mono labels swapped)
  - Confirmed screen (icosahedron + countdown + Sabri compile copy)
  - Welcome email (T+30s after opt-in)
  - PLF #1 — first content email
  - War Room Report — GET THE PLAYBOOK card body, meta-variant 
    Quick Win, mature_high top_results=0 leak card
  - /tools index stub
- Variable resolver system live (`backend/lib/variable-resolver.js`)
- City culture dictionary populated for Denver + Phoenix; stubbed 
  for Austin + Tampa
- Industry culture dictionary populated for 5 trades; stubbed for 4
- Agency-level config env-driven (white-label hot-swappable)
- localStorage prefill UX shipped (returns user gets Q4 skip + 
  Q5 confirmation pattern + WELCOME BACK label)
- Funnel routing: `/` redirects to `/scan`, `/scan` funnel, `/tools` 
  stub, `/playbook` (noindex, follow). Real homepage at `/` will be 
  designed and built before Phase 3 deploy as its own focused session. 
  Until then, `/` redirects to `/scan`.
- Crawl rules enforced (robots.txt + sitemap.xml + per-route 
  meta robots)
- COPY_VOICE.md canon documented

### Engine state (unchanged from Phase 2.5)

- Diagnostic engine: stable. denvercoloradoinsulation.com baseline 
  ~37/40 technical, ~57/100 total.
- AI scoring: 3 Perplexity sonar queries with adaptive findings 
  by domain age × tech bucket.
- PDF generation: lazy Puppeteer browser, ~226 KB output, valid PDF 1.4.
- Internal alerts: instant + full alerts to INTERNAL_ALERT_EMAILS.
- Inbound webhook handler: built but PARSE_DOMAIN_VERIFIED=false 
  until Phase 3 deploy verifies the SendGrid Inbound Parse hookup.
- Worker: 4 timers (process pending, send waiting, PLF, REASSESS).

---

## Remaining Phase 2.6 Work

These surfaces stay at Phase 2.5 placeholder copy until next sessions
draft them. (PLF #1 prose drift and locked Leak Card variant prose
drift were resolved in the Phase 2.6 prose-drift fix kickoff.)

- **PLF #2 (Transformation)** — "What changes when AI is 
  recommending you" — landed 2026-05-12
- **PLF #3 (Ownership / 5-step playbook)** — with adaptive 
  URGENT/MAINTENANCE/STANDARD framing per §22 — landed 2026-05-12
- **PLF #4 (Pitch)** — links to /sprint — landed 2026-05-12
- **/sprint sales letter copy** — dedicated long session
- **Playbook landing page copy refresh** — current copy is 
  Phase 2.5 placeholder
- **War Room Report greeting + REASSESS card + footer copy**
- **6 other Quick Win variants** — schema, mobile, performance, 
  GBP, citations, competitive
- **15 other leak card variants** — only mature_high top_results=0 
  is locked

Each of the above is its own focused chat session. They render fine
today; they're just not yet sharpened to Sabri voice.

---

## Strategic Frameworks Locked (Phase 2.6 brainstorming)

Five strategic frameworks emerged in post-consolidation brainstorming
and are now canon in `COPY_VOICE.md`:

- **Educate-to-Empower Philosophy** (COPY_VOICE.md §22) — reader 
  conversion mechanism via WHY-not-just-WHAT explanation; supports 
  ongoing-monitoring narrative for recurring relationship
- **Four Simultaneous Sales Mechanisms** (COPY_VOICE.md §23) — 
  EXPLICIT + EDUCATIONAL + CONTINUITY + AESTHETIC running in 
  parallel; the architectural moat
- **Calibrated Design** (COPY_VOICE.md §24) — aesthetic 
  positioning + Two Filmmakers metaphor; three-tier model 
  (hand-craft / calibrated / slop); we claim Tier 2
- **Calibrated AI** (COPY_VOICE.md §25) — behavioral 
  positioning; three tests for any AI feature (person-not-metric, 
  disappears-when-not-needed, compresses-effort); three-pillar 
  brand philosophy (Voice + Design + AI)
- **Funnel-as-Portfolio Principle** (COPY_VOICE.md §26) — every 
  visual decision tacitly demonstrates capability; pre-sells 
  future website-rebuild upsells without pitching them

---

## Stats Re-Verification Calendar

Single source of truth for §20 stats catalog re-verification 
dates. Each §20 entry has its own freshness schedule per the 
6-month rule (§19); this calendar surfaces all of them in 
one place so dates don't pass silently.

When any §20 entry's re-verification comes due:
1. Re-verify primary source URL still resolves
2. Check whether newer competing data has been published
3. If newer data exists and contradicts: revise affected 
   copy + update §20 entry
4. If no newer data: bump "last verified" date in §20 entry, 
   recompute next re-verification date

### Upcoming Re-Verification Schedule

**2026-08-12 (3 months out)**
- None scheduled at this date

**2026-11-10 (6 months out)**
- SOCi Local Visibility Index 2026 entry
  - Last verified: 2026-05-10
  - Stat: 1.2% of local businesses recommended by ChatGPT
- BrightLocal Local Consumer Review Survey 2026 entry
  - Last verified: 2026-05-10
  - Stat: 6% → 45% AI search adoption growth YoY

**2026-11-12 (6 months out)**
- Sagapixel ChatGPT Local Services Study (January 2026)
  - Primary URL: 
    https://sagapixel.com/seo/chatgpt-local-services/
  - Last verified: 2026-05-12
  - Stat: 3.7 businesses examined per ChatGPT session

### Notes

- All three current §20 stats cluster within a 2-day 
  re-verification window (Nov 10 - Nov 12, 2026). 
  Operational signal: schedule a single stats-refresh 
  session in early November 2026 covering all three at once 
  rather than three separate touches.

- Triggers for earlier re-verification (any entry):
  * Funnel deployment to a new vertical that requires scope 
    re-validation of the cited stat
  * Newer competing study published by a reputable 
    researcher (Sagapixel, BrightLocal, SOCi, Yext, 
    Whitespark, Local Falcon, etc.)
  * Customer-facing claim accuracy challenged by a reader, 
    press, or audit

- When re-verifying, capture an archive.org snapshot of the 
  primary-source URL alongside the verification timestamp. 
  This hardens against link rot.

- When a new §20 entry lands, populate this calendar with 
  its last-verified date + 6 months in the same commit as 
  the §20 entry update.

---

## Phase 2.7 Backlog

Build-out work after copy lockdown:

- 5 hub pages (`/playbook/step-1` through `step-5`) — long-form 
  content per playbook step
- 4 tool pages (Meta Description Builder shipped 2026-05-10 as
  Phase 2.6 Step 2; remaining tools below):
  - `/tools/schema-markup` — Schema Markup Builder
  - `/tools/citation-check` — Citation Audit
  - `/tools/gbp-checklist` — GBP Completeness Check
  - `/tools/review-velocity` — Review Velocity Tracker
- Tools index page — proper, not stub
- Open Graph meta tags for tool pages (cards in social shares)
- Share buttons on tool pages
- Loom video embeds (Omar records separately)

---

## Phase 3 Backlog (Deploy)

- VPS deploy: Nginx config, systemd service, certbot SSL
- BASE_URL flip: `http://localhost:3002` → `https://kinestheticmarketing.com`
- PARSE_DOMAIN_VERIFIED flip: `false` → `true` after MX + Inbound 
  Parse hookup verified
- Search Console + Bing Webmaster Tools verification
- Build real homepage at `/` — own focused session, full Sabri-voice 
  treatment. Replaces the MinimalHomepage placeholder (deleted 
  2026-05-10) which currently redirects to `/scan`. Sitemap.xml still 
  lists `/` as priority 1.0 — refresh once real homepage ships.
- LocalBusiness + Organization schema on homepage
- Real-device mobile QA at 375px (especially the orb on Confirmed)
- Lighthouse 95+ desktop / 80+ mobile target
- Improvmx omar@kinestheticmarketing.com alias 
  (when Improvmx checkout works)
- Deploy frontend `dist/` to Nginx static + proxy `/api/*` to 
  backend on `:3002`

---

## Phase 5+ Backlog

### Design Audit Tool (post-Sprint upsell mechanism)

Strategic role: NOT a parallel front-door diagnostic. Runs 
AFTER customer completes the AI Visibility Sprint ($1,997). 
Surfaces design-specific problems on their site. Becomes the 
lead-in to the website rebuild upsell ($4,997-$9,997). Also 
lives in /tools collection as standalone lead magnet.

Customer journey:
  1. Customer takes AI Visibility Diagnostic (free)
  2. Buys 90-Day Sprint ($1,997)
  3. Sprint completes — AI visibility fixed
  4. Run Design Audit on their site (now warm + on list)
  5. Surfaces design quality findings
  6. Lead-in: "Your AI visibility is solid now. The next thing 
     limiting you is your site itself. Here's what we'd do."
  7. Upsell to website rebuild

Engine: Impeccable (Paul Bakaus, Apache 2.0, attribution 
required). https://github.com/pbakaus/impeccable

Build sequence:
  - Phase 3: Deploy current funnel
  - Phase 4: First Sprint client(s), refinement, remaining 
    copy surfaces
  - Phase 5: Build Design Audit tool when first Sprint 
    clients are completing
  - Estimated build: 1-2 weeks (Puppeteer + Impeccable CLI 
    wrapper + frontend + voice-locked report)

Strategic timing:
  - Impeccable launched ~3 weeks ago, getting industry buzz
  - Building this in 6-12 months = early mover in the category
  - Building in 18+ months = commoditized

---

## Productization Roadmap (Future)

The funnel is architected as a portable license / SaaS asset:

- Multi-tenant config: agency-level vars in `.env` swap identity 
  without code changes
- Voice profile roster (Sabri locked; Frank Kern, Dan Kennedy, 
  Gary Halbert future)
- City + industry dictionaries: add a row, no code change
- Variable resolver is single-source-of-truth for template substitution

**Strategic decision:** pursue productization 12-18 months from now,
after the first 20 Sprint clients have been delivered and the engine
has run against real customer cohorts at volume. Premature
productization risks shipping a brittle template that doesn't survive
edge cases we haven't seen yet.

---

## Domain Decision

- Stayed on **kinestheticmarketing.com** (May 2026)
- Phonetic confusion vs "Kinetic" acknowledged as a real concern
- Decision: revisit naming in 6 months once we have real customer 
  data on inbound voice/audio interactions ("did anyone get the 
  domain wrong on a phone call?")
- If repeated misspellings show up in real traffic, rename. 
  Otherwise, ride.

---

## Tech Stack (Locked)

**Backend:**
- Node.js 20+ + Express 4
- PostgreSQL (3 migrations: 001 core, 002 internal notes, 003 
  nurture)
- Cheerio (HTML parsing)
- Puppeteer (PDF generation, lazy-loaded)
- @sendgrid/mail
- whoiser (domain age detection)
- dotenv

**Frontend:**
- Vite + React 18 + TypeScript (strict)
- Tailwind v3 (locked design tokens, dark theme)
- Motion (Framer Motion v11 successor)
- Three.js (lazy-loaded for IcosahedronOrb only)
- @fontsource/manrope + @fontsource-variable/jetbrains-mono
- clsx
- No router (pathname-based switch in App.tsx — two routes only)
- No state lib (useReducer in Funnel.tsx is enough)

**Documentation:**
- COPY_VOICE.md (this directory) — voice canon
- STATE_OF_PROJECT.md (this file) — project state
- CLAUDE.md (this directory) — Porter-side reference 
  (legacy from earlier project — separate from Kinesthetic)
- backend/README.md (per-component notes)

---

## Open Decisions

1. PLF #1-#4 inter-touch min spacing — currently enforced at 24h, 
   collisions resolved by skipping Saturday + windowing. No 
   action needed unless complaints surface.
2. REASSESS card "accelerate" path — currently points to 
   "the playbook below." When Phase 2.6 rewrites the playbook 
   landing page, this reference may need to update.
3. Reduced-motion handling for the IcosahedronOrb — currently no 
   `prefers-reduced-motion` fallback. Phase 3 polish.
4. /tools/ subpaths — wildcard routes to stub for now. Phase 2.7 
   builds the actual tool pages.

## Cross-Project Infra Locks

Decisions locked across kinestheticmarketing.com funnel and /names/
vertical infrastructure. These apply to VPS deployment work when
Phase 3 fires and to /names/ off-domain hosting kickoff that inherits
the pattern after.

1. **Directory naming.** /root/<slug>/ flat, no brand-slug nesting.
   Follows Hermes/Porter VPS convention. Per-project flat directories,
   one systemd unit per project, scp deploy paths consistent across
   the VPS.

2. **Nginx config.** One config file with 18 server blocks for the
   /names/ vertical's 18 parked domains. Pattern applies when domains
   share identical config shape (different server_name, same root,
   same SSL, same handler behavior). When domains diverge materially,
   one-file-per-domain applies instead.

3. **TLS certificates.** Multi-SAN cert for /names/ vertical's 18
   domains. Atomic renewal tradeoff accepted — all 18 succeed or fail
   together on renewal. Acceptable for parked catalog domains given
   Let's Encrypt reliability and standard monitoring coverage.
   Simpler than 18 single-domain certs, avoids rate-limit complexity,
   single renewal automation entry.

4. **Plesk-bypass deploy pattern.** Direct nginx + systemd
   management, Plesk bypassed entirely. Verified-working in Porter's
   Wave 1.27. Plesk regenerates configs and conflicts with manual
   work; Path A (Plesk-bypass) is the locked pattern.

5. **CORS allowlist on /api/lead-capture.** Explicit env-var
   allowlist via CORS_ALLOWED_ORIGINS, comma-separated. 18
   names-vertical origins plus kinestheticmarketing.com. Not
   wildcard. Backend validates incoming Origin header against
   allowlist before responding to OPTIONS preflight; rejected origins
   return 403. Implementation specced precisely in the eventual
   backend kickoff that introduces the env var.

## Visual Identity Status

Funnel-side public pages currently build against a neutral token
scaffold pending formal design philosophy frame.

Rules in effect:

- All funnel-side public surfaces built before design philosophy
  locks must use frontend/public/tokens.css as the canonical CSS
  token source.
- Tokens are declared with neutral placeholder values (system-stack
  fonts, neutral grayscale, plain container layout).
- Decorative choices must not be baked into HTML structure. Visual
  identity lives in tokens.
- When the design philosophy locks, tokens swap and surfaces inherit
  automatically. No rebuild required.

Applies to:

- /names/ catalog pages (kinestheticmarketing.com/names/ plus 4
  cluster sub-pages)
- /sprint sales letter page
- Any other funnel-side public surface built before design philosophy
  locks

Design philosophy framing work (Pattern 6 of Architect Discipline)
happens later in the Senior Architect chat. Token assignments swap
in a single pass when frame locks.

## Visual Identity Status — correction (2026-05-13)

The Visual Identity Status section (added in commit 9a67da5) references
`frontend/public/tokens.css` as the canonical CSS token source. This is
incorrect for the funnel's actual stack. The canonical token source on
the kinestheticmarketing.com funnel is `frontend/tailwind.config.js` —
mood tokens, palette extensions, and visual identity decisions land
there via `theme.extend.colors`.

The token-scaffold rule from the original section still applies:
- All funnel-side public surfaces built before design philosophy locks
  use Tailwind config as the canonical token source.
- Visual identity decisions live in tokens (Tailwind theme.extend).
- Decorative choices must not be baked into HTML structure.
- When the design philosophy locks, tokens swap and surfaces inherit
  automatically.

Tailwind v3 caveat: Theme colors declared in tailwind.config.js do NOT
auto-emit as CSS variables on :root. If dynamic per-row coloring via
`var(--token)` references is required (e.g., per-domain mood accent on
catalog entries), those CSS variables must be declared explicitly in
`frontend/src/index.css` or equivalent base stylesheet. Tailwind utility
classes work without this; CSS variable references do not. This caveat
surfaced during /names/ catalog Step 1 implementation (commit ca8a604).

Full Tailwind v3 conventions for the funnel will land in a dedicated
WEBSITE_ARCHITECTURE.md (does not yet exist on this stack — future
capture kickoff creates it).

## Funnel SSG Strategy (2026-05-13)

Bespoke puppeteer-snapshot script locked as canonical SSG pattern for
the kinestheticmarketing.com funnel. Not a Vite plugin.

Rationale:
- Vite SSG plugin ecosystem evaluated at /names/ thread C Step 0.5
  (rev 6.1): 4 candidates (vite-plugin-prerender, vite-react-ssg,
  vite-plugin-ssg, vite-ssg by antfu). None satisfied all four
  required criteria (additive only, partial pre-render support, no
  routing-model takeover, React 19 compatible) without significant
  concerns (maintenance status, Vite 8 compat unverified, beta status,
  framework-specific dependencies).
- Bespoke ~80-line script gives full in-house control of post-build
  snapshot pipeline. Plays nicely with future Vite versions and React
  versions because the surface is small.
- Pattern script location: `frontend/scripts/prerender.mjs`. Uses
  `vite preview` programmatic API + puppeteer headless browser.
  Runs after `vite build` completes. Captures POST-hydration HTML
  with explicit `waitForFunction` checking for hook-injected JSON-LD
  tag.

Applies to:
- /names/ catalog pages (9 routes — shipped commit ca8a604)
- /sprint sales letter page (future surface — will inherit pattern)
- Any other funnel-side public surface needing AI engine indexing of
  baked JSON-LD

Future SSG-eligible surfaces use the same `frontend/scripts/prerender.mjs`
script, extending the ROUTES array. Single point of maintenance for
funnel-wide SSG behavior.
